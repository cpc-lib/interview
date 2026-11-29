# RabbitMQ 架构原理、面试与生产治理（P7 版）

> 适用：Java 中高级工程师、技术专家、架构师；RabbitMQ 4.x 为主要参考（截至 2026-11-02，4.4 分支已发布），兼顾 3.x 差异。  
> 更新日期：2026-11-21。  
> 阅读方式：先看总览建立端到端模型，再按题库深入机制，最后通过死信处置、故障排查和架构评审形成生产闭环。所有架构图、时序图均采用 Mermaid。

## 目录

- [总览：一张图理解可靠消息链路](#overview)
- [死信与人工处置闭环（重点实战）](#dead-letter-handbook)
- [DLX 拓扑与人工安全重放时序](#dead-letter-replay)
1. [核心架构及路由原理（1—12）](#core)
2. [Exchange、Queue、Binding（13—23）](#routing)
3. [消息发布与可靠性（24—37）](#publishing)
4. [消费者 ACK、重试与幂等（38—52）](#consuming)
5. [消息顺序、延时、死信（53—67）](#ordering)
6. [队列类型与持久化（68—78）](#queue-types)
7. [集群、Quorum Queue、Raft（79—93）](#quorum)
8. [性能优化与背压（94—107）](#performance)
9. [MySQL 事务与最终一致性（108—121）](#outbox)
10. [Spring Boot / Spring AMQP（122—137）](#spring)
11. [监控、运维和安全（138—152）](#operations)
12. [架构设计和技术选型（153—165）](#architecture)
13. [可复用的 Spring Boot 配置与 Java 实现](#code)
14. [真实生产故障排查手册](#runbook)
15. [Mermaid 架构与时序图合集](#diagrams)
16. [速记提纲、面试追问与官方资料](#review)

---

<a id="overview"></a>

## 总览：一张图理解可靠消息链路

### 三遍阅读法

- **第一遍理解架构**：读本节、Q001—Q012、Q024—Q048、Q059—Q065、Q108—Q121。目标是能独立讲清「一条订单事件如何从数据库走到最终业务结果」。
- **第二遍准备面试**：按 Q 编号查漏补缺，重点回答每个机制的**设计动机、失败窗口、适用边界和代价**，不要只背定义。
- **第三遍生产实战**：精读[死信与人工处置闭环](#dead-letter-handbook)、可靠性检查矩阵和故障手册；用故障注入证明设计有效。

### 图 1｜从业务事实到人工处置的完整架构

```mermaid
flowchart LR
    subgraph S["业务服务：业务事实与事件记录原子提交"]
        A["Order API"] --> B[("MySQL 业务事务")]
        B --> C[("Outbox：待发布事件")]
    end
    C --> D["发布器：Confirm + Return"]
    D --> E{"Exchange：路由"}
    E --> F[("Quorum Queue：排队与复制")]
    D -.->|不可路由时保留事件并修复拓扑| C
    F --> G["Consumer"]
    G --> H{"处理结果"}
    H -->|成功| I[("MySQL：幂等标记 + 业务更新")]
    I --> J["Consumer ACK"]
    H -->|临时失败且未超限| K[("有界延迟重试")]
    K --> F
    H -->|永久失败或重试耗尽| L{"DLX"}
    L --> M[("DLQ：保存异常消息")]
    M --> N["告警 + 人工诊断"]
    N --> O{"审批后的处置决策"}
    O -->|修复原因后受控重放| F
    O -->|业务补偿或批准关闭| P[("处置记录 + 业务对账")]
```

这张图表达了三个重要事实：

1. **RabbitMQ 只负责传输和暂存，业务系统仍要对最终结果负责。**队列空了不等于订单、库存、积分已经一致，必须做业务对账。
2. **可靠性是一组衔接的机制，不是某个开关。**Outbox 防业务提交后漏发，Confirm/Return 发现发布问题，消费幂等吸收重复，DLQ 隔离无法自动恢复的消息，人工处置解决代码和数据无法自动判断的问题。
3. **重试与人工重放不是一回事。**自动重试针对可恢复故障且有次数、间隔和速率限制；人工重放是在根因已修复、业务状态已核对后进行的受控生产变更。

### 图 2｜为什么 Confirm、Return、Consumer ACK 不能互相替代

```mermaid
flowchart LR
    A[("MySQL：业务数据 + Outbox 同事务提交")] --> B["Publisher"]
    B -->|发布稳定 messageId| C["RabbitMQ Broker"]
    C -.->|Confirm 表示 Broker 发布处理结果| B
    C -.->|Return 表示消息不可路由| B
    C --> D["Consumer"]
    D --> E[("MySQL：幂等校验 + 业务事务")]
    E -->|事务提交成功| F["Consumer basicAck"]
    F --> C
    G["Confirm ACK 不等于业务成功；Return 与 Confirm ACK 可能同时出现"] -.-> B
```

可以把它理解为三个不同问题：

| 信号 | 回答的问题 | 没有回答的问题 | 失败后的动作 |
|---|---|---|---|
| Publisher Confirm | Broker 是否给出该次发布的处理结果 | 是否路由到预期队列、消费者业务是否成功 | 结果未知时按原 `messageId` 重试，接受重复可能 |
| Publisher Return | 已发布到 Exchange 的消息是否不可路由 | Broker 是否持久化、消费者是否成功 | 修拓扑或路由配置，保留 Outbox，不盲目高频重发 |
| Consumer ACK | Broker 能否结束这次投递 | 外部系统是否都已一致、业务是否满足全局不变量 | 业务提交后再 ACK；ACK 丢失会重投，由幂等吸收 |

### 为什么需要这些机制：从故障反推设计

| 机制 | 为什么需要它 | 不能解决什么 | 主要代价 |
|---|---|---|---|
| Exchange + Queue | 把路由决策与排队消费分开，让多个订阅方独立消费 | 不自动保证消息持久化或业务成功 | 拓扑治理、容量与路由排查成本 |
| Transactional Outbox | 避免「DB 已提交但进程尚未发 MQ 就崩溃」 | 不能让消费只发生一次 | 额外表、投递 Worker、延迟与清理 |
| Confirm + Return | 分别感知 Broker 发布结果与不可路由 | 不证明消费业务成功 | 异步状态管理、在途限制、超时处理 |
| 手动 ACK + 幂等 | 防止未处理就确认，并吸收 ACK 丢失造成的重复 | 不能天然实现跨外部系统 Exactly Once | 唯一约束、状态机、额外存储与冲突处理 |
| 延迟重试 + DLQ | 给临时故障恢复机会，并隔离持续失败的消息 | DLQ 本身不会修代码、修数据或完成补偿 | 额外流量、延迟、死信容量与处置人力 |
| Quorum Queue | 用多数派复制降低单节点故障造成的数据风险 | 不防误删、逻辑错误和所有灾难 | 复制网络、磁盘 I/O、共识延迟与可用性约束 |
| 监控 + 对账 + 人工 SOP | 发现机制未覆盖的异常，并把业务恢复到可证明的终态 | 不能代替前置可靠性设计 | 值班、审批、审计、演练和复盘成本 |

**P7 的核心表达**：不是「用了 RabbitMQ，所以不丢消息」，而是「明确哪些故障会造成丢失、重复或延迟；为每个窗口选择机制；用监控、对账和故障演练验证业务不变量，并为无法自动恢复的情况提供人工闭环」。

---

## 版本提醒：必须纠正的旧知识

- RabbitMQ **4.0 移除了 Classic Queue Mirroring（传统经典镜像队列）**。经典队列仍受支持，但在 4.x 中是非复制队列；需要多数派复制保障时优先评估 Quorum Queue。
- Quorum Queue 采用 Raft 风格的复制/共识；**不是**「只要集群有三台机器，所有队列就自动三副本」。
- 从 RabbitMQ **4.0 起，Quorum Queue 默认 delivery limit 为 20**；未设置 DLX 时，达到上限的消息可能被丢弃。
- 在 **4.3**，Quorum Queue 的重复投递计数语义调整；不要把 `x-delivery-count` 一律解释为「消费者收到的全部次数」。
- RabbitMQ **4.3 起 Quorum Queue 支持严格消息优先级（0—31）**。网上「Quorum Queue 完全不支持优先级」属于过时表述。
- 对 Quorum Queue 配置 `at-least-once` 死信转发，需要满足相应条件（例如 `overflow=reject-publish`）；默认死信转发不能被误认为绝对可靠。
- `Publisher Confirm` 与 `Consumer ACK` 是独立协议范围，不能互相替代。

参考： [官方 4.0 变更](https://www.rabbitmq.com/docs/4.0/whats-new) · [Quorum Queue](https://www.rabbitmq.com/docs/quorum-queues) · [Confirm / ACK](https://www.rabbitmq.com/docs/confirms) · [优先级](https://www.rabbitmq.com/docs/priority)。

---

<a id="core"></a>

## 一、核心架构及路由原理（1—12）

> **本章先懂**：组件图回答「消息怎么走」，架构设计还要回答「每步失败怎么办」。Exchange 负责路由、Queue 负责排队、Channel 复用连接、Consumer 执行业务；把它们串起来后，还要补上确认、重试、幂等、死信和对账。

### Q001. RabbitMQ 是什么？适合解决什么问题？
RabbitMQ 是消息代理（Message Broker），支持 AMQP 0-9-1、AMQP 1.0 等协议，通过交换机路由消息至队列，再由消费者异步处理。常用于**异步解耦、削峰填谷、工作任务分发、事件通知、跨服务通信**。它不等同于数据库或分布式事务协调器；消息送达和业务提交仍需端到端设计。

### Q002. 为什么引入消息队列，而不直接 HTTP 同步调用？
同步调用链路受下游响应时间、可用性和并发能力牵制。MQ 可缩短前台请求路径、缓冲瞬时洪峰、隔离故障。但代价是引入**最终一致性、消息重复、堆积、追踪复杂度和运维成本**，因此低复杂度场景不应滥用。

### Q003. 消息队列与线程池有什么本质区别？
线程池主要在**进程内部**排队执行任务，进程退出后的任务状态通常需要自己持久化；MQ 负责跨进程传递，支持持久化、重投递和多消费者独立部署。线程池可用于消费者内部的受控并行，但不能替代跨服务可靠传输。

### Q004. RabbitMQ 的主要组件有哪些？
`Producer`（生产者）、`Exchange`（交换机）、`Queue`（队列）、`Binding`（绑定）、`Routing Key`（路由键）、`Consumer`（消费者）、`Connection`（TCP 连接）、`Channel`（复用连接的逻辑通道）、`Virtual Host`（隔离命名空间）。

```mermaid
flowchart LR
    P[Producer] --> C[Connection / Channel]
    C --> X{Exchange}
    X -->|Binding + Routing Key| Q1[(Queue A)]
    X -->|Binding + Routing Key| Q2[(Queue B)]
    Q1 --> U1[Consumer 1]
    Q2 --> U2[Consumer 2]
```

### Q005. 消息是否由 Exchange 保存？
**通常不是。**Exchange 依据绑定规则路由消息，实际排队由 Queue 完成。消息无法路由时，如果 `mandatory=false`，可能直接丢弃；`mandatory=true` 配合 Returns 可发现不可路由消息。发布到不存在的 Exchange 则属于另一类协议错误，通常会关闭 Channel。

### Q006. 什么是 AMQP？AMQP 0-9-1 和 AMQP 1.0 有何区别？
AMQP 是消息传输协议家族。AMQP 0-9-1 以 Exchange、Queue、Binding 等为典型模型；AMQP 1.0 在协议模型、Link/Settlement 等方面不同。RabbitMQ 4.0 起 AMQP 1.0 是核心协议；Java `RabbitTemplate` 常讨论的是 AMQP 0-9-1 语义，不能把两个协议的 ACK/路由细节直接等同。

### Q007. Connection 和 Channel 区别？为什么需要 Channel？
Connection 对应网络连接及握手，建立成本较高；Channel 是连接内复用的逻辑通信通道，便于并发发布/消费、隔离协议状态。Java 原生客户端通常不建议多个业务线程并发共享同一个 Channel，尤其不应无同步地交叉发布；Spring 通过通道缓存管理生命周期。

### Q008. Virtual Host（vhost）有什么作用？
vhost 是逻辑资源与权限的隔离边界：Exchange、Queue、Binding、策略、权限可按 vhost 管理。**vhost 不是资源完全隔离**，仍共享集群 CPU、磁盘和网络，不等于强多租户资源配额。

### Q009. 一条消息从发送到消费经过哪些步骤？
生产者建立连接/通道 → 发布到 Exchange → 根据 Routing Key/Binding 路由到 Queue → Broker 接受和存储 → 投递给 Consumer → Consumer 执行业务 → 根据确认模式 ACK/NACK。为了保证可靠性，还需考虑生产者确认、不可路由返回、队列复制和数据库事务。

### Q010. RabbitMQ 为什么使用 Erlang/BEAM？
Erlang/BEAM 擅长大量轻量并发进程、消息传递和容错运行；RabbitMQ 队列、连接等实现从中受益。但这不代表无限并发或不会内存溢出，瓶颈仍可能在磁盘 fsync、网络、队列 Leader、复制与消费者。

### Q011. Push 和 Pull 消费有何区别？
AMQP 0-9-1 中通常用 `basic.consume` **持续推送订阅**，或用 `basic.get` **逐次拉取**。生产系统通常更推荐长生命周期 Consumer；`basic.get` 频繁请求带来额外往返开销，且 Prefetch 不约束 `basic.get`。

### Q012. RabbitMQ 如何进行业务解耦？
发布者仅依赖事件契约（如 `OrderPaid`），下游通知、积分、发票服务各自订阅。要定义版本化 Schema、消息 ID、重试与失败处理、可观测性，避免把「降低代码直接依赖」误判成「系统没有任何耦合」。

---

<a id="routing"></a>

## 二、Exchange、Queue、Binding（13—23）

> **本章先懂**：路由与队列分离，是为了让同一事件按不同规则进入独立消费链路，而不是让 Exchange 充当数据库。灵活拓扑的代价是配置可能成为隐性耦合，因此 Binding、Routing Key 和事件 Schema 都应作为可评审、可审计的契约管理。

### Q013. Direct、Topic、Fanout、Headers 的差异？
| Exchange | 匹配规则 | 典型用途 |
|---|---|---|
| Direct | Routing Key 精确匹配 | 固定业务路由 |
| Topic | 点号分词，`*` 一段、`#` 零到多段 | 事件分类、灵活订阅 |
| Fanout | 忽略 Routing Key，广播至所有绑定队列 | 广播通知 |
| Headers | 匹配消息头属性 | 特殊头部规则路由 |

### Q014. Topic 通配符 `*` 和 `#` 区别？
以 `order.created.us` 为例，`order.*.us` 匹配，`order.#` 也匹配。`*` 只匹配一个词段，`#` 匹配零或多个词段，词段由 `.` 分隔；它们不是常规表达式或文件路径通配符。

### Q015. Default Exchange 是什么？
默认交换机名字是空串 `""`，类型为 Direct；队列声明时默认绑定自己的队列名作为 Routing Key。向默认交换机发布消息、Routing Key 设置为目标队列名称，是常见的直接入队方式。

### Q016. Exchange、Queue、Binding 应该由谁创建？
可以由服务启动时声明，也可以由 IaC/运维预创建。跨多个团队的大型系统倾向把拓扑作为受版本控制的基础设施契约，避免启动时不同服务声明参数冲突导致 `PRECONDITION_FAILED`。

### Q017. durable、exclusive、autoDelete 分别是什么？
`durable` 指声明的队列/交换机在重启后保留；`exclusive` 队列绑定声明连接的独占使用/生命周期；`autoDelete` 通常在最后一个消费者取消订阅后按规则删除。三者与**消息是否持久化**是不同维度。

### Q018. durable 队列是否保证消息不丢失？
不保证。经典场景需要至少综合考虑 **durable 队列 + persistent 消息 + publisher confirms**；并根据故障模型选择复制队列和备份。durable 只说明拓扑持久化，不等于消息一定安全落盘。

### Q019. Exchange 绑定多个队列，一条消息会发到几个消费者？
同一消息可路由到**多个队列**，每个队列得到自己的投递副本（逻辑上独立）；队列内部有多个竞争消费者时，通常一条待处理消息交由其中一个消费者处理（失败后可能重投递）。区分「发布订阅广播」与「竞争消费者」。

### Q020. Exchange 如何绑定另一个 Exchange？
RabbitMQ 支持 Exchange-to-Exchange Binding；消息先路由到中间 Exchange 再按后续规则转发。可做复杂拓扑，但会增加排查复杂度，涉及循环与重复路由时应验证具体语义和拓扑。

### Q021. mandatory 是干什么的？
设置 `mandatory=true` 时，消息如果不能路由到任何队列，Broker 使用 `basic.return` 返回发布者。它**不保证消息已被持久化、被消费**，因此仍需配合 Publisher Confirm 和业务回查。

### Q022. Alternate Exchange（AE）是什么？
备用交换机接收主交换机无法路由的消息，可用于异常消息兜底。AE 与 Return 的使用存在交互：若主交换机成功将消息交给备用交换机，不能简单假设客户端一定收到 unroutable Return。

### Q023. 如何设计业务 Topic 路由命名？
建议 `<领域>.<事件>.<版本或细分维度>`，例如 `order.paid.v1`、`document.indexed.v1`。不要把用户隐私、随机大 ID 直接塞入 Routing Key；为不同消费群体使用独立队列并对事件 Schema 做向后兼容管理。

---

<a id="publishing"></a>

## 三、消息发布与可靠性（24—37）

> **本章先懂**：网络超时后的发布结果天然可能未知，重试又可能制造重复，所以可靠发布的目标不是假装故障不存在，而是让事件可恢复、重复可识别。Confirm、Return、持久化和 Outbox 各自覆盖不同窗口，任何一个都不能单独承诺端到端不丢。

### Q024. RabbitMQ 消息丢失有哪几段路径？
1）业务事务成功但生产者未发消息；2）发到 Broker 途中网络断开；3）Broker 已收到但尚未满足持久化/复制要求时故障；4）Exchange 无路由；5）消费者自动 ACK 后业务处理失败；6）重试/死信配置错误；7）超出队列容量或超时被清理。**每段故障必须采用不同机制治理。**

### Q025. Publisher Confirm 的作用是什么？
Broker 对发布者报告接收处理结果的确认机制。对持久消息路由至持久队列，其确认取决于相应队列的接受/持久化条件；对 Quorum Queue 则涉及多数成员接受确认。**Confirm ACK 不是消费者业务提交成功。**

### Q026. Confirm 有同步和异步两种使用方法，如何取舍？
逐条同步等待确认实现简单但吞吐低；批量同步减少往返但失败定位不便；异步相关性确认（Correlation ID + 回调或 Future）适合高吞吐可靠发布。异步方式需限制在途数量、设置超时、保留重试状态。

### Q027. Publisher Return 和 Confirm 有什么区别？
Return 表示「消息发布到已有交换机但不可路由」（配合 `mandatory`）；Confirm 反映发布的 Broker 层处理结果。**可能先 Return 再 Confirm ACK**：因为 Exchange 确认了「无法路由」。所以不能把 Confirm ACK 当成「业务消息已经入预期队列」。

### Q028. 发布到不存在的 Exchange 会怎样？
通常触发 Channel 级异常并关闭通道，**不是**普通的 NO_ROUTE Return。应监控通道关闭异常、确保拓扑存在，并把对应事件留在 Outbox 或重发任务表中。

### Q029. 生产者设置 deliveryMode=PERSISTENT 就绝对安全了吗？
不是。消息属性为 persistent 只是一环；若没有 Publisher Confirm、对应队列不具备可靠存储或出现硬件/多节点故障，仍有风险。高可靠业务应定义可接受的故障模型和恢复目标。

### Q030. Broker Confirm ACK 丢失如何处理？
生产者无法知道是「Broker 未成功」还是「Broker 已成功但 ACK 丢失」。应按**结果未知**处理并在允许的重试策略下重发；这会产生重复，必须用 `messageId` 和消费者幂等吸收。

### Q031. 消息唯一 ID 应如何生成？
使用稳定的业务事件 ID，例如 `orderId + eventType + version` 或雪花 ID/UUID；**重发同一逻辑事件必须使用相同 ID**，否则消费端无法识别重试导致的重复。不要只靠 RabbitMQ `deliveryTag`（仅 Channel 内有效）。

### Q032. 是否可以使用 RabbitMQ 事务实现可靠发布？
可以在 AMQP Channel 使用 `tx.select/commit/rollback`，但事务开销大且不能直接实现 MySQL 与 MQ 的全局 ACID。Publisher Confirm 通常更适合发布可靠性；Broker 事务与 Confirm 模式在同一 Channel 上互斥。

### Q033. Confirm 能否保证所有目标队列已被处理？
不能。消息路由到多个队列时，Broker 对发布的确认不等于每个消费者处理完成。若业务需要下游完成证明，应设计独立的业务回执、状态机或任务完成事件。

### Q034. 为什么「先更新数据库，再发送 MQ」会丢消息？
DB 事务成功后，如果应用在发消息前崩溃，会出现「业务状态已变，事件缺失」。如果先发消息再提交数据库，则可能出现「已消费事件，但 DB 最终回滚」。这两个时序窗口都不是简单 try/catch 能解决。

### Q035. 为什么推荐 Transactional Outbox？
把业务变更与待发送消息写入**同一个 MySQL 本地事务**，提交后由后台投递器/CDC 将 Outbox 事件可靠发布。这样业务提交和事件记录要么一起成功要么一起失败；发布仍采用至少一次语义，消费端必须幂等。

### Q036. 发送失败应该立即无限重试吗？
不应。需有限次数、指数退避、随机抖动、容量上限和告警；失败原因分**临时故障**（网络瞬断）与**永久性故障**（非法 Routing Key、拓扑缺失）。永久性故障进入人工处置/补偿队列，避免无限冲击 Broker。

### Q037. 如果一条消息同时投递多个队列，其中一个队列不可用怎么办？
不能简单回答「成功或失败」。需看具体队列类型、容量限制、是否可路由、接受及确认语义；对要求所有下游完成的业务，用持久 Outbox + 每下游处理状态/回执 + 可重试分发，不用单个 Confirm 替代端到端一致性协议。

---

<a id="consuming"></a>

## 四、消费者 ACK、重试与幂等（38—52）

> **本章先懂**：手动 ACK 只是把「何时算处理完成」的决定权交给业务，并不自动带来可靠性。由于「业务已提交、ACK 未到达」无法被 Broker 与消费者共同消除，工程上通常选择至少一次投递，再用幂等、状态机和版本约束保证业务副作用安全。

### Q038. 自动 ACK 与手动 ACK 区别？
Auto ACK（协议层的 no-ack）在 Broker 投递后就认为已处理，消费者崩溃可能丢失未处理任务；手动 ACK 要求处理完明确确认，可在连接中断后重新投递。Spring AMQP 的 `acknowledge-mode: auto` **不是**协议 no-ack，而是容器按处理结果代为 ACK，切勿混淆。

### Q039. basicAck、basicNack、basicReject 区别？
- `basicAck(tag, multiple)`：肯定确认，释放对应未确认投递。
- `basicNack(tag, multiple, requeue)`：否定确认，支持批量，决定是否重新入队。
- `basicReject(tag, requeue)`：否定确认单条消息。

### Q040. multiple=true 的危险是什么？
对该 **Channel** 上 `deliveryTag <= tag` 且尚未确认的投递进行批量确认；若消费并发或线程分发管理不当，可能误 ACK 尚未处理成功的消息。一般使用 `multiple=false`，除非能严格控制处理顺序和 Channel 所有权。

### Q041. requeue=true 和 false 各自代表什么？
`requeue=true` 请求重新入队，可能很快被再次消费并形成死循环；`requeue=false` 若配置了 DLX 通常进入死信交换机，否则可能被丢弃。对业务异常，推荐**有界重试、退避和 DLQ**。

### Q042. 消费者尚未 ACK 就宕机，消息是否一定重新投递？
在手动确认模式且消息未被 Broker 标记完成时，Channel/Connection 断开通常触发重新投递，但仍受队列存储、TTL、队列删除、Quorum 投递上限等条件影响；因此不能脱离配置断言「绝不丢」。

### Q043. 消费者业务已成功，但 ACK 发送失败怎么办？
Broker 可能重新投递，导致**至少一次**消费。必须先设计业务幂等，再 ACK；例如消费事件 ID 插入有唯一约束的处理记录，并在同一数据库事务中更新业务数据。

### Q044. RabbitMQ 是否能天然保证 Exactly Once？
常规 AMQP 队列不能自动保证「DB 业务副作用恰好一次」。网络分区和确认丢失使得重复不可避免；实际落地通常是 **At-Least-Once Delivery + Idempotent Processing → 业务效果近似 Exactly Once**，但要说明边界（跨外部支付/邮件等非事务系统更复杂）。

### Q045. 如何实现消费端幂等？
首选数据库唯一索引/条件更新，配合业务事务；例如 `processed_message(consumer, message_id)` 唯一键。也可使用业务状态机、版本号或 Outbox/InBox。Redis `SETNX` 仅作辅助去重时，需考虑 TTL 到期、Redis 丢失和处理失败后状态回滚。

### Q046. 为什么「Redis 去重成功就立即 ACK」可能有风险？
Redis 键写入成功并不代表数据库业务已成功；若紧接着 DB 失败且已经 ACK，消息无法重试。去重标记与业务更新最好在一个可靠事务中完成，或者提供可恢复的执行状态机。

### Q047. 幂等是否意味着可以直接忽略所有重复？
不是。应核对事件 ID、业务类型、版本和请求内容。如果相同 ID 却携带不同业务内容，需要记录冲突并报警，而不是静默吞掉。对于业务顺序要求，还须比较版本，避免旧事件覆盖新状态。

### Q048. 如何避免消息在异常时无限循环？
分层重试：短暂异常有限本地重试 → 经过延迟队列或调度重试 → 次数上限 → DLQ → 告警/人工补偿。不得对永久性格式错误或权限问题无限 `nack(requeue=true)`。

### Q049. 为什么预取 Prefetch 影响消费可靠性？
Prefetch 限制未 ACK 的在途投递数，过大造成消费者内存累积、进程故障时大量重投递，还可能产生负载不均；过小降低吞吐。应结合平均耗时、并发数和内存预算设定。

### Q050. 消费业务耗时超过 ACK 超时会怎样？
RabbitMQ 对受支持的队列类型可检测超时，关闭相应 Channel，未确认消息可能重入队。注意**RabbitMQ 4.3 起文档指出消费者 ACK 超时只对 Quorum Queue 生效**；不同版本/队列类型以官方文档和实测为准。长任务可拆解为短阶段或使用持久任务状态，避免长期占用未 ACK。

### Q051. Consumer Tag 和 Delivery Tag 是什么？
Consumer Tag 标识消费者订阅；Delivery Tag 标识该 Channel 上的一次投递。Delivery Tag 只在本 Channel 范围内单调递增，不是跨服务全局消息 ID，不能用来做长期业务去重键。

### Q052. 如何安全关闭消费者？
先停止新投递/暂停消费，再等待在途业务完成并 ACK，最后关闭 Channel/Connection。配合应用 Shutdown Hook、Kubernetes `terminationGracePeriodSeconds` 和健康探针；若进程强退，依赖持久化、重投递和幂等恢复。

---

<a id="ordering"></a>

## 五、消息顺序、延时、死信（53—67）

> **本章先懂**：TTL 是生命周期清理机制，不是精确调度器；DLQ 是异常消息的隔离区，也不是自动修复器。设计时要先区分「稍后可能恢复」与「继续重试也没有意义」，再决定延迟重试、死信隔离和人工介入，避免用无限 requeue 掩盖根因。

### Q053. RabbitMQ 是否严格保证 FIFO？
队列通常按入队次序维护消息，但多生产者并发、多个消费者、优先级、重入队、批量 ACK 与失败重试都可能使**业务完成顺序**不同于入队顺序。面试要明确「队列入队顺序」「投递顺序」「业务处理完成顺序」是三回事。

### Q054. 如何保证同一订单的消息有序处理？
以 `orderId` 进行稳定哈希路由至固定分区/队列；每个分区使用单活消费者（或有序流水线）；消费者按业务版本串行状态迁移。分区数和路由规则变更可能造成迁移期乱序，需要设计迁移屏障或版本控制。

### Q055. 单队列单消费者能否保证业务严格顺序？
能显著降低乱序可能，但若消息失败重新入队、消费者切换或本地异步提交仍可乱序。关键状态用版本号、数据库锁或条件更新做最终校验。

### Q056. 什么是 Single Active Consumer（SAC）？
允许一个队列绑定多个候选消费者，但任一时刻只有一个活跃消费者处理投递，其他消费者待命；适合顺序敏感业务和消费者故障切换。它不是跨多个队列的全局顺序机制。

### Q057. TTL 有哪些种类？
消息 TTL（队列级 `x-message-ttl` 或策略、单消息 `expiration`）和队列 TTL（`x-expires`）是两类不同生命周期。消息 TTL 超时可触发死信；**整个队列过期删除不意味着其中消息逐条死信**。

### Q058. 为什么用 TTL + DLX 做延时队列并不精确？
单消息 TTL 在许多条件下要等到消息到达队头才执行清理和死信转发，可能存在**队头阻塞**；Broker TTL 是过期清理语义，不是严格实时调度系统。不同延时时间可分多个桶队列，或者使用专门延时机制。

### Q059. 什么是死信（Dead Letter）？
消息因消费者拒绝且不重入队、TTL 超时、队列长度限制、Quorum 投递上限等条件，从原队列转发给 DLX。DLX 是普通交换机，需再绑定目标 DLQ；**只声明 DLX、不绑定 DLQ，消息仍可能无法路由**。

### Q060. DLX 与 DLQ 的区别？
DLX = Dead Letter Exchange，是路由死信的交换机；DLQ = Dead Letter Queue，是保存异常消息的队列。它们不自动保证「至少一次死信传输」；对于 Quorum Queue 可评估特定的 at-least-once dead lettering 配置。

### Q061. 生产系统死信队列需要哪些字段？
`messageId`、业务主键、事件类型/版本、原 Exchange/Queue/Routing Key、失败类别、异常摘要、首次/最近失败时间、重试次数、Trace ID；敏感内容要脱敏。RabbitMQ 提供的 `x-death` 等头信息可辅助排查，但不要完全替代业务审计。

### Q062. 延时消息的三种主要方案怎么选？
1）TTL + DLX：简单、兼容性好，但精度和队头阻塞有限；2）`x-delayed-message` 插件：按版本验证兼容性、运维及故障语义；3）数据库任务表/调度器：适合长周期、必须可查询和撤销的任务。高精度大规模定时调度通常需要独立系统。

### Q063. 为什么死信转发还可能丢消息？
如果死信目标队列不可用、发布路由失败或源队列采用 at-most-once 死信转发，则源端删除与目标端持久化不一定有可靠确认闭环。Quorum Queue 可按文档启用 `dead-letter-strategy=at-least-once` 与必要的 `overflow=reject-publish`，仍需幂等防重复。

### Q064. 消息重试应该保留原始 messageId 吗？
必须保留同一逻辑事件的稳定 ID，同时增加 `attempt` / 重试元数据；若每次重试都生成新的业务事件 ID，就会削弱消费去重。若确实是新业务命令，应分配新的事件 ID，而不是复用旧 ID。

### Q065. 如何设计三档重试？
例如失败后 5 秒、30 秒、5 分钟（仅为设计示例）；每档使用独立队列 TTL 或可兼容的延时机制，超过阈值进入 DLQ。对下游服务限流或不可用时加入退避、熔断及最大在途量，防止重试风暴。

### Q066. 高优先级消息为什么可能被普通消息阻塞？
优先级队列无法抢占已经预取到消费者进程的消息，也无法取消正在执行的任务；Prefetch 太大时，优先级效果变差。高级需求优先考虑分离高低优先级队列、配额与消费者资源池。RabbitMQ 4.3 的 Quorum Queue 支持严格优先级，但仍受上述在途限制。

### Q067. TTL 到期后，管理页面为什么消息数没马上下降？
过期消息的物理移除不一定即时，特别是单消息 TTL 的队头处理规则；还可能受死信路由、未确认投递和统计刷新影响。排查 `messages_ready`、`messages_unacknowledged`、TTL 配置和 `x-death`，不要把 TTL 当精准到毫秒的删除计时器。

<a id="dead-letter-handbook"></a>

### 专题：死信与人工处置闭环（P7 必会）

**先纠正一个常见误解**：DLQ 不是「更慢的重试队列」，也不是「异常消息垃圾桶」。它承担三个职责：**隔离持续失败的消息、保留诊断证据、触发可追踪的处置流程**。消息进入 DLQ 只代表自动处理暂时失败，不代表业务已经结束，更不代表可以丢弃。

#### 图 3｜DLX 拓扑：消息怎样真正进入 DLQ

```mermaid
flowchart LR
    A["Consumer 拒绝且不 requeue"] --> X{"源 Queue 的死信条件"}
    B["消息 TTL 到期"] --> X
    C["Quorum delivery limit 达到上限"] --> X
    D["Queue 长度限制触发"] --> X
    X -->|x-dead-letter-exchange = app.dlx| E{"app.dlx Direct Exchange"}
    X -.->|x-dead-letter-routing-key = order.paid.dead| E
    E -->|Binding = order.paid.dead| Q[("app.order.paid.dlq")]
    Q --> O["Ops Consumer / Replay Tool"]
    O --> DB[("dead_letter_case 处置台账")]
    E -->|没有匹配 Binding| L["不可路由，消息可能丢失"]
    L --> R["告警 + Outbox / 业务对账"]
```

源队列上的 DLX 参数只是在死信发生时指定一次新的发布目标；**DLX、DLQ 和 Binding 三者必须同时存在且路由匹配**。`x-death` 能辅助还原死信原因和路径，但不是业务处置状态。完整的 Spring AMQP 声明可对照第 13.3 节。

#### 图 4｜从消费失败到处置完成的闭环

```mermaid
flowchart TB
    A["业务消费失败"] --> B{"异常是否可恢复"}
    B -->|是且未超限| C["有限本地重试或有界延迟重试"]
    C -.-> A
    B -->|否或达到上限| D["NACK 且不 requeue，或 TTL / 投递上限等死信条件"]
    D --> E{"DLX 路由"}
    E -->|成功| F[("DLQ：保存原始消息")]
    E -->|未绑定或目标不可用| G["可能丢失：修复拓扑并从 Outbox / 业务事实对账恢复"]
    F --> H["告警 + 创建处置单"]
    G --> H
    H --> I["分类、影响评估、根因修复"]
    I --> J{"人工审批选择"}
    J -->|重放同一逻辑事件| K["稳定 messageId，限量限速，先灰度"]
    J -->|补偿新业务命令| L["新 commandId，关联原事件"]
    J -->|确认无需处理| M["审批后关闭，不静默丢弃"]
    K --> N["观察业务结果，不只看 ACK"]
    L --> N
    N --> O{"业务对账通过？"}
    O -->|否| I
    O -->|是| P["关闭处置单并保留审计"]
    M --> P
    P --> Q["复盘：消除根因，更新监控与 Runbook"]
```

**为什么需要人工**：格式错误可以靠规则识别，但「外部支付是否已经成功」「这条旧事件是否还应生效」「应该重放还是退款补偿」涉及业务状态与风险判断。让程序无限重试，或让值班人员直接全部重发，都可能把一次技术故障扩大为资损。

#### 1. 先分类，再决定是否重试

| 失败类型 | 为什么不能一律重试 | 推荐处置 |
|---|---|---|
| 网络瞬断、下游超时、HTTP 5xx | 可能恢复，但结果可能未知 | 有界退避重试；外部写操作先按幂等键查询结果 |
| 参数非法、缺字段、反序列化失败 | 不修代码或契约，重试一万次仍失败 | 修消费者兼容性或按审批修数据；验证后受控重放 |
| 权限不足、Routing Key / Binding 错误 | 属于配置故障，重试只会放大流量 | 先修权限或拓扑并验证，再恢复原事件 |
| 唯一键冲突、重复投递 | 可能是已经成功后的重复，也可能同 ID 不同内容 | 对比事件 ID、内容哈希和业务记录；确认已完成后才跳过 |
| 旧版本事件、状态机冲突 | 重放可能覆盖新状态或重复推进流程 | 查询当前版本；按状态机幂等忽略、补拉快照或补偿 |
| 外部 API 已调用但本地结果未知 | 直接重放可能重复扣款、退款或发权益 | 先用业务幂等键查询外部结果，再决定补记、重放或补偿 |
| DLQ 无绑定、目标不可用或容量溢出 | 死信转发自身可能失败，原消息未必还在 | 立即修拓扑与容量，从 Outbox、业务表和上下游对账恢复 |

#### 2. 人工处置 SOP：每一步都要有输出

| 步骤 | 要做什么 | 必须留下的输出 |
|---|---|---|
| 1. 发现与止血 | 关键 DLQ 增长或最老消息超龄即告警；暂停无控制的自动重放，必要时限制重试流量 | 告警时间、负责人、严重级别、临时控制措施 |
| 2. 建单与留证 | 关联原始消息，记录 `messageId`、业务键、事件类型/版本、原队列、路由键、`x-death`、异常摘要、Trace ID、内容哈希 | 处置单 ID、证据位置；敏感字段脱敏，日志不写完整隐私内容 |
| 3. 分类与评估 | 按共同根因聚合，不逐条盲目处理；核对影响数量、用户/租户、资金库存、当前业务状态和最迟恢复时间 | 根因假设、影响范围、业务优先级、处置期限 |
| 4. 先修根因 | 修复代码、Schema、权限、拓扑或下游故障；在测试环境用原事件样本验证消费者已兼容且幂等 | 变更单、验证记录、可回滚方案；未修根因不得批量重放 |
| 5. 选择动作 | 在「重放、补偿、仅修数据后关闭、确认无需处理」中选择，不得默认全部重发 | 每条或每批消息的动作及理由，关联当前业务快照 |
| 6. 审批与执行 | 先单条灰度，再小批量；限速、限量、限制时间窗并观察错误率。资金、库存、批量和丢弃操作至少双人复核 | 操作人、审批人、时间、批次、速率、工具版本、执行结果 |
| 7. 验证与对账 | 同时检查重放 Confirm、消费 ACK、业务终态和上下游不变量；ACK 只说明投递结束 | 成功/失败清单、重试失败原因、业务对账结果 |
| 8. 关闭与复盘 | 只有影响范围内消息都有明确终态且对账通过才关闭；沉淀自动化与预防措施 | 关闭人、关闭时间、根因、改进项、Runbook / 告警更新 |

#### 3. 重放、补偿和丢弃的边界

| 动作 | 适用条件 | 关键约束 |
|---|---|---|
| 重放同一逻辑事件 | 原事件仍然有效，根因已修复，目标消费者幂等且能处理当前 Schema | 保持原业务 `eventId/messageId` 稳定，新增 `replayId`、`replayAttempt` 和新 Trace 关联；不得每次生成新业务 ID 绕过去重 |
| 执行业务补偿 | 原动作不应再执行、部分步骤已成功，或需要逆向处理 | 创建新的业务命令 ID，关联原事件；例如用退款命令纠正已入账支付，而不是重放旧扣款事件 |
| 仅修数据后关闭 | 已通过受控数据变更把业务修到正确终态，无需再次触发副作用 | 数据修复与消息处置分别审批和审计，记录修复前后值及对账证据 |
| 确认无需处理并关闭 | 已证明重复且业务完成、事件被新版本取代，或业务已明确失效 | 不是技术人员的静默删除；高风险或批量场景必须业务负责人复核，保留原因与证据 |

重放工具应执行「**读取原 DLQ 消息 → 发布副本并等待目标可靠确认 → 验证后确认原 DLQ 投递**」。如果发布结果未知，仍按可能成功处理，用稳定事件 ID 防重复。不要先 ACK 原消息再发布副本，否则会在两步之间留下丢失窗口。`deliveryTag` 不能跨 Channel 保存复用，重放后由 Broker 生成新的投递标签是正常现象。

#### 4. DLQ 本身也要做生产设计

- **按业务域或消费者拆分**：订单、支付、通知的失败影响与负责人不同，不建议所有服务共用一个无人负责的 `global.dlq`。
- **保证拓扑完整**：源队列 DLX 参数、DLX 类型、DLQ 声明、Binding 和 Routing Key 必须作为同一套 IaC 变更验收；只创建 DLX 不等于死信有去处。
- **防止二次丢失**：关键 DLQ 根据故障模型选择持久化与 Quorum；评估 Q063 所述死信转发语义。容量策略不得让 DLQ 静默溢出，保留期不能短于处置与审计要求。
- **防止死信循环**：不要把 DLQ 的失败再次路由回同一个源队列形成无界环；跨队列共享 DLX 时检查路由键重写与循环路径。
- **控制访问与留痕**：DLQ 可能含订单和用户信息，读取、导出、重放、删除分别授权；原消息是证据，不应直接在线改内容后掩盖原失败。
- **分开保存消息与处置状态**：RabbitMQ 头信息不是工单系统。处置单至少记录 `NEW → TRIAGED → ROOT_CAUSE_FIXED → REPLAYING / COMPENSATING → VERIFIED → CLOSED`，并记录每次失败，避免服务重启后重复批量操作。

#### 5. 监控什么，告警给谁

| 指标 | 反映的问题 | 告警与治理重点 |
|---|---|---|
| DLQ 新增速率与按根因聚合数 | 是否突然出现版本、拓扑或下游故障 | 关键业务出现持续增长立即通知服务 Owner；不能只看队列总数 |
| 最老未处置消息年龄 | 业务异常已经持续多久 | 按业务容忍时延设置 SLO，并升级给值班负责人 |
| `NEW / TRIAGED / REPLAYING` 数量与停留时间 | 是否有人处理、是否卡在审批或执行 | 告警必须关联处置单和 Owner，避免只有指标没有行动 |
| 重放失败率、重复冲突数 | 根因是否真修复、幂等是否有效 | 超阈值自动暂停批次，保留失败清单，禁止继续全量重放 |
| 对账差异数与恢复时长 | 业务是否真正恢复 | 以业务不变量归零作为关闭条件，而非 DLQ 清空 |
| 相同根因复发次数 | 是否只做了消息清理，没有消除问题 | 纳入复盘和可靠性改进，跟踪到代码、配置或流程变更 |

#### 6. 一个 P7 级处置示例

**场景**：消费者新版本把 `OrderPaid.schemaVersion` 强制设为必填，但仍有旧生产者发布未带该字段的事件，导致新消费者反序列化失败，500 条支付事件进入 DLQ。

1. **止血**：暂停自动重放，按异常签名聚合为同一事件，评估是否存在未发积分或权益，而不是看到 500 条就全部重发。
2. **修根因**：发布兼容旧版本的消费者，用脱敏原样本验证；确认权益表以 `paymentId + benefitType` 有唯一约束。
3. **选动作**：这些支付事实仍有效，选择原事件重放，不改生成新 `eventId`；若某订单已人工发权益，则由幂等约束识别，不重复发放。
4. **灰度**：审批后先重放 1 条，核对业务终态；再按小批次和限速执行，失败率异常立即暂停。
5. **验收**：对账「支付成功流水」与「权益入账流水」，500 条均有明确结果；不能只凭 DLQ=0 关闭。
6. **复盘**：补充 Schema 兼容测试、消费者灰度和 DLQ 增长率告警，把同类故障从人工批量处置尽量前移为自动兼容。

<a id="dead-letter-replay"></a>

#### 7. 人工重放的可靠时序：为什么必须保存每次尝试

**图 5｜安全重放、原消息 ACK 与业务验收**

```mermaid
sequenceDiagram
    autonumber
    participant U as Operator
    participant DB as Case DB
    participant T as Replay Tool
    participant D as DLQ
    participant M as Target Broker
    participant C as Consumer
    U->>DB: 审批 caseId + expectedVersion
    T->>DB: CAS ROOT_CAUSE_FIXED 到 REPLAYING
    T->>D: basic.get 手动 ACK 模式
    D-->>T: 原消息 + 原 Channel deliveryTag
    T->>DB: 保存证据和 replay attempt = PUBLISHING
    T->>M: 发布副本并保持 messageId 不变
    alt NO_ROUTE
        M-->>T: basic.return
        Note over T,M: 同一发布仍可能收到 Confirm ACK
        T->>DB: ROUTE_FAILED + 原因
        Note over T,D: 不 ACK 原 DLQ 消息
    else 已路由且 Confirm ACK
        M-->>T: Confirm ACK
        T->>DB: 记录 PUBLISHED + replayId
        T->>D: basicAck 原 deliveryTag
        Note over M,C: 目标投递可与原 DLQ ACK 并行
        M->>C: 投递相同 messageId
        C->>C: 幂等校验 + 业务事务提交
        C-->>M: Consumer ACK
        T->>DB: 业务对账通过后标记 VERIFIED
    else Confirm NACK
        M-->>T: Confirm NACK
        T->>DB: FAILED + 原因
        Note over T,D: 不 ACK 原消息
    else Confirm 超时
        T->>DB: UNKNOWN
        Note over T,D: 不 ACK 原消息，按相同事件 ID 恢复
    end
    U->>DB: 对账完成后 CLOSED
```

**为什么不能只写一个 `republish()` 方法**：发布、Confirm/Return、台账更新、原消息 ACK 和目标消费是多个独立步骤，任意两步之间都可能宕机。工具必须能从台账恢复，而不是依赖内存中的 Future、异常栈或 `deliveryTag`。

| 故障窗口 | 正确恢复方式 |
| --- | --- |
| `basic.get` 后、发布前宕机 | 关闭 Channel 让原 DLQ 投递恢复；重放工具重启后按 attempt 状态继续，不重复创建整批任务 |
| 已发布但 Confirm 未知 | 记录 `UNKNOWN`，按相同 `messageId/replayId` 决策重试；不 ACK 原消息，接受目标端可能重复 |
| 已记录 `PUBLISHED`，原 DLQ ACK 前宕机 | 恢复时不得再次发布该 attempt；补做原 DLQ ACK 和业务对账，重复由稳定事件 ID 吸收 |
| Confirm ACK 同时也收到 Return | 按不可路由处理，不能因为 ACK 就把 attempt 标记为 `PUBLISHED` |
| 目标业务已提交但台账未更新 | 通过对账补记 `VERIFIED`，不要因为页面仍显示 `PUBLISHED` 就再次重放 |

处置台账至少分两层：

- `dead_letter_case`：一条逻辑异常事件的生命周期，保存 `consumer + messageId` 唯一键、业务键、事件版本、原队列/路由、证据位置、错误分类、Owner、当前状态、业务对账结果和乐观锁 `version`。
- `dead_letter_replay`：每次人工执行尝试，保存 `caseId + replayAttempt` 唯一键、`replayId`、Confirm Correlation ID、目标 Exchange/Key、操作人/审批人、`PUBLISHING/PUBLISHED/ROUTE_FAILED/UNKNOWN/VERIFIED` 状态和失败原因。

状态必须表达业务语义：`PUBLISHED` 只表示重放副本已被目标 Broker 接受，`VERIFIED` 才表示业务对账通过。领取处置单使用条件更新，例如 `WHERE state='ROOT_CAUSE_FIXED' AND version=?`，防止两个操作员同时执行同一批消息。原 DLQ 消息被 ACK 前，证据及必要的原始内容必须已保存到受控存储；否则清空 DLQ 后可能无法审计或再次恢复。

**面试总结**：死信机制的价值是把「自动处理无法解决的消息」从正常流量中隔离出来；生产闭环则要靠 **告警建单 → 分类定责 → 修复根因 → 审批选择重放/补偿 → 限量灰度 → 业务对账 → 审计复盘**。只回答 DLX、DLQ 和 `x-death`，还没有回答系统如何恢复。

---
<a id="queue-types"></a>

## 六、队列类型与持久化（68—78）

> **本章先懂**：选队列类型是在「单节点成本、复制容错、ACK 后清理、历史重放」之间取舍，而不是选绝对最快的类型。普通任务、关键业务事件和需要重复读取的事件流具有不同故障模型，应分别评估 Classic、Quorum 与 Stream。

### Q068. Classic Queue、Quorum Queue、Stream 三者怎么选？
| 维度 | Classic Queue（4.x） | Quorum Queue | Stream |
|---|---|---|---|
| 存储语义 | 传统工作队列 | 多副本可靠工作队列 | 追加日志、保留与重复读取 |
| 副本复制 | 4.x 不提供传统镜像复制 | 基于多数派复制 | 复制、可重放 |
| 消费后数据 | ACK 后按队列规则清理 | ACK 后按队列规则清理 | 保留至 retention 条件触发 |
| 典型场景 | 可容忍单节点队列故障的普通任务 | 订单、支付事件、可靠工作流 | 高吞吐事件流、回放、审计 |

### Q069. Quorum Queue 的主要成本是什么？
需要多个成员写入和确认，相比非复制 Classic Queue 有额外磁盘、网络和共识开销；队列数量过多会增加 Raft 进程、元数据、文件与调度负担。不是所有临时任务都应该用 Quorum Queue。

### Q070. Stream 与传统 Queue 的消费语义差异？
传统 Queue 重点是一个投递被 ACK 后完成工作；Stream 是追加不可变日志，记录按时间/大小保留，各消费者按 Offset 阅读，可重放历史。Stream 更接近日志式事件传输，但不同于 Kafka 的全部生态与行为。

### Q071. Quorum Queue 默认复制成员数是多少？
常见默认组大小为 3，但取决于集群可用节点与声明/配置条件；三个成员应位于不同节点。**三节点集群不代表每个队列都存在三份副本**，应查看每个队列的实际成员配置。

### Q072. Quorum Queue 与 Classic Queue 能直接互相修改类型吗？
不能假定能原地把现有 Queue 的 `x-queue-type` 改掉；通常需要迁移：新建目标队列、双写或暂停与搬迁、确认在途与积压、消费者切换并验收。声明同名但类型参数不同通常触发 `PRECONDITION_FAILED`。

### Q073. Quorum Queue 是否要求 `durable=true`？
Quorum Queue 属于持久复制队列，声明时应使用持久配置，不能把它当独占临时队列使用。确保相关消息与 Confirm 满足数据安全要求。不要把所有 Classic Queue 可接受的参数照搬给 Quorum Queue。

### Q074. 内存队列和磁盘队列的简单区分可靠吗？
不可靠。现代 Classic Queue 也会使用磁盘存储并控制消息驻留内存；Quorum Queue 和 Stream 亦有独立缓存、日志及存储行为。面试应解释具体队列类型、数据结构、磁盘 I/O 和确认语义，而不是简单二分「持久化存磁盘，不持久化只存 RAM」。

### Q075. 为什么不建议把大文件直接放入 RabbitMQ 消息体？
会增加复制网络流量、内存/磁盘压力、GC/BEAM 资源占用与消费重试成本。推荐上传对象存储，MQ 只传文件 ID、URI、版本、校验和与业务元信息，并给对象存储设置生命周期和访问授权。

### Q076. Stream 的 Offset 有什么用？
标识消费者读取位置。消费者可保留/管理 Offset 以从上次位置继续，或在保留期内重放历史；但读取位置与业务数据库提交可能仍需协调，防止重放或跳过产生业务副作用。

### Q077. RabbitMQ 是否能当长期审计数据库？
不宜把普通工作队列当审计数据库；ACK 后记录会被清理。Stream 有重放与 retention 能力，但如果需要长期合规审计、复杂查询和不可篡改留存，应使用专门数据存储与备份策略。

### Q078. 消息持久化与备份快照能互相替代吗？
不能。持久化/复制解决部分运行时崩溃故障；备份解决误删、灾难恢复等不同故障。需要演练恢复流程、RPO/RTO，并认识到 RabbitMQ 数据目录不能在任意运行状态下直接复制当作一致性备份。

---

<a id="quorum"></a>

## 七、集群、Quorum Queue、Raft（79—93）

> **本章先懂**：集群解决节点互联与元数据协作，不自动复制所有消息；Quorum 通过多数派避免冲突的权威写入，代价是失去多数派时宁可暂停也不冒险继续。面试必须同时说明容错收益、可用性边界和跨机房延迟成本。

### Q079. RabbitMQ 的「集群」与「高可用队列」是同一件事吗？
不是。RabbitMQ 集群共享元数据与路由视图，但 **Classic Queue（4.x）的消息没有因为集群建立就自动复制**。要保证队列数据容错，需要为关键队列部署 Quorum Queue 或其他支持复制的类型。

### Q080. Quorum Queue 为什么使用多数派？
通过多数成员决定可提交日志，避免同一时期不同分区各自确认冲突写入，降低脑裂情况下的数据不一致风险。代价是失去多数派时写入/Leader 服务不可用。**宁可暂时不可用，也不能随意允许两个分区各自接受权威写入。**

### Q081. 三副本最多允许损失几个成员？五副本呢？
在符合复制和故障模型、剩余成员具备有效日志等条件下，3 副本需要 2 个成员形成多数派，通常容忍 1 个故障；5 副本需要 3 个成员形成多数派，通常容忍 2 个故障。若网络同时隔离多个节点或承载 Leader 的节点受影响，需要等待重新选主和客户端重试。

### Q082. 多数派复制是否等于任何情况下不会丢消息？
不是。必须区分**尚未 Confirm 的不确定发布**、已 Confirm 的提交语义、客户端重试、磁盘硬件故障、运维误删以及灾难级故障。多副本共识显著改善容灾，但不是对所有故障的无条件承诺。

### Q083. Quorum Queue Leader 故障会发生什么？
剩余满足条件的成员进行 Leader 选举，发布和消费可能短暂中断；发布者可能得到超时/NACK，必须重连、重试并结合稳定 ID 去重。消费者未完成的消息可能重新投递，业务需幂等。

### Q084. 为什么双节点高可用设计有局限？
两成员多数派仍需两个成员，失去任一成员通常不能继续维持多数派写入。要求一节点故障后仍提供服务，一般至少采用跨故障域的三成员部署，但具体生产高可用还要考虑机房、电源、网络与磁盘。

### Q085. 三节点集群都必须跑业务消费者吗？
不必。RabbitMQ 节点承载消息代理和副本，业务消费者是客户端，可部署在其他主机或容器，连接到集群入口。消费者所在机器是否部署 RabbitMQ 节点是独立问题。

### Q086. Publisher 连接在非 Leader 节点会怎样？
对常规队列，RabbitMQ 会在集群内部路由到相关 Leader/队列节点，客户端不必强制直连 Leader；但额外的跨节点转发可能影响延迟与吞吐。Stream 原生协议有其连接到承载副本节点的特殊要求。

### Q087. 网络分区对 Quorum Queue 的影响？
拥有多数派的一侧可根据选举和日志状态继续提供权威服务；少数派侧无法独立提交复制写入。客户端可能遇到请求阻塞、超时、重连或 Leader 切换，需要把未知结果当可重复提交处理。

### Q088. RabbitMQ 的「脑裂」应该怎么回答？
区分旧版节点元数据分区策略、Classic Queue Mirroring 历史问题与现代 Quorum Queue 的多数派共识；**不能把 3.x 的镜像队列脑裂经验原样套用到 4.x Quorum Queue**。发生分区时应先分析存活多数派和实际队列类型，避免盲目重置节点造成数据损坏。

### Q089. Raft 的 Leader、Follower、Log、Commit Index 是什么？
Leader 接受新日志，Follower 复制；日志通过多数派确认后才可认为提交。`term` 与日志位置用于识别权威任期和日志次序，选举限制旧 Leader 的写入有效性。RabbitMQ 具体实现细节以其 Quorum 文档为准，面试重点是理解多数派写入及失去多数派后的可用性边界。

### Q090. 如何设计客户端自动重连？
使用官方 Java 客户端或 Spring 的恢复/连接缓存能力，提供多个节点地址、连接心跳和超时；发布者需等待 Confirm 或用 Outbox 补偿，消费者需幂等；**自动重连只恢复连接，不自动保证业务操作未重复或未遗漏**。

### Q091. 跨数据中心部署一个 RabbitMQ 集群可行吗？
技术上可能，但跨广域网延迟和网络不稳定会显著影响元数据、复制与 Leader 选举；通常不建议把高延迟的地理远端当作单个 Quorum Queue 的常规多数派成员。跨站点事件转发可评估 Federation、Shovel 或应用层复制。

### Q092. Federation 和 Shovel 有什么区别？
两者都可用于消息跨 Broker 传输。Federation 更偏向透明、按策略连接的异地事件分发；Shovel 是显式的消息转发管道，用于桥接交换机/队列、迁移或跨环境复制。需分别设计重试、路由循环、ACK 和重复处理。

### Q093. 为什么需要分布队列 Leader？
单个队列的 Leader 节点承担协调与复制压力，热点可能集中。将不同队列的 Leader 分布到不同机器，能更好利用 CPU、网络和磁盘；但**单个队列的热点不会因增加集群节点就线性消失**，通常还需按业务键拆分成多个队列/分区。

```mermaid
flowchart TB
    PUB[Producers] --> LB[Client addresses / LB]
    LB --> A[RabbitMQ Node A]
    LB --> B[RabbitMQ Node B]
    LB --> C[RabbitMQ Node C]
    subgraph QQ[Quorum Queue order.events]
       L[(Leader on A)] <--> F1[(Follower on B)]
       L <--> F2[(Follower on C)]
    end
    A --- L
    B --- F1
    C --- F2
    L --> CON[Consumers]
    NOTE["多数派可提交：3 个成员至少 2 个有效成员"] -.-> QQ
```

---

<a id="performance"></a>

## 八、性能优化与背压（94—107）

> **本章先懂**：性能优化不是无限加线程，而是找到发布、复制、存储、投递、业务执行中的最慢环节，并让上游速度不超过系统可承受范围。持久化、复制和严格顺序都会消耗吞吐；背压的意义是牺牲部分即时接收能力，避免整个系统因无限积压而失效。

### Q094. RabbitMQ 吞吐量主要受哪些因素影响？
消息大小、队列类型、复制成员数、磁盘时延、网络 RTT、Confirm 策略、消费者 CPU/外部 I/O、Prefetch、队列分片数、连接/Channel 数、消息体序列化开销和 Broker 资源告警；**不要用脱离环境的固定 TPS 当系统能力**。

### Q095. Prefetch 的底层目的是什么？
限制发给消费者但尚未 ACK 的投递数，形成消费者侧在途窗口。RabbitMQ 通常将 `basic.qos(prefetch)` 应用于**每个消费者**；`global=true` 的含义/支持情况与协议规范和 RabbitMQ 版本有关，应避免依赖已弃用的全局 QoS 特性。

### Q096. Prefetch 越大越好吗？
不是。Prefetch 大可能提高网络利用率、减少等待，但也会增加未 ACK 积压、消费者内存、延迟尾部和故障重投递规模。粗略从 `消费吞吐目标 × 单条处理时间` 估算在途需求，再根据并发、P95、内存和公平性压测调整。

### Q097. 怎样分析生产者吞吐瓶颈？
观察发布速率、Confirm P95/P99、NACK、Return、网络流量、Broker 的 memory/disk alarm、集群内复制和磁盘写入。若逐条同步 Confirm 导致吞吐差，考虑有限在途的异步 Confirm；若 Broker 资源不足，不能靠无上限并发解决。

### Q098. 单队列吞吐为什么可能卡住？
单队列 Leader/处理路径存在串行化协调和资源热点；并行消费者增加到一定程度后，生产端或 Leader 的磁盘/CPU/网络成为瓶颈。适合通过一致性哈希业务 Key **拆分多个队列**，而不是无限增加同一队列 Consumer。

### Q099. 如何评估消费者的最佳并发数？
区分 CPU 密集型与 I/O 密集型；从下游数据库连接池、HTTP 限流、单机 CPU/内存与业务幂等开销倒推。以 `ready/unacked`、消费 P95、错误率和业务终态延迟为指标压测，避免仅用 CPU 使用率决定扩容。

### Q100. messages_ready 和 messages_unacknowledged 各说明什么？
`ready` 表示待投递的队列消息；`unacknowledged` 表示已经投递但尚未确认的消息。`ready` 大通常表示消费跟不上或无消费者；`unacked` 大可能是消费者阻塞、Prefetch 太大或 ACK 迟迟未发生。

### Q101. Broker 出现 memory alarm 会怎样？
到达内存水位时会限制/阻塞发布操作，导致发布延迟和积压反向传导；RabbitMQ 资源告警可影响集群发布连接。应排查过高队列数、消息量、连接/Channel、消息体以及消费速度，不能简单只把阈值调大。

### Q102. 磁盘水位告警如何处理？
确认磁盘剩余量、写入速率、队列堆积、日志空间与持久化压力，扩容或清理非关键历史数据（遵循业务审批）；排查死信或失败重试循环，避免误删生产关键队列。Quorum Queue 及 Stream 对磁盘容量和低时延尤为敏感。

### Q103. 何为 RabbitMQ 背压？
当消费者跟不上时，Broker 需要减缓生产者速度，或在应用入口做限流/拒绝/异步排队。合理使用有界队列、最大队列长度策略、发布窗口、消费并发与上游 Rate Limit，才能避免内存/磁盘无限增长。

### Q104. 为什么「增加线程、连接、Channel」可能更慢？
每条连接与 Channel 都有握手、状态、心跳、文件描述符、调度和锁/竞争成本；数量过高导致上下文切换、回收和 Broker 资源开销。优先复用 Connection、缓存 Channel，按压测逐步扩容。

### Q105. 大量小消息如何优化？
减少重复头部与冗余 JSON、使用合适二进制编码；在业务允许时做批处理与异步 Confirm；消费者可批量提交业务数据库，但要严守 ACK 与事务边界。不能用「压缩」掩盖严重排队或跨节点复制瓶颈。

### Q106. 为什么不建议所有场景启用高消息优先级？
经典优先级队列需要维护额外优先级结构，有资源开销；优先级会扰乱普通 FIFO，导致低优先级饥饿。若 SLA 差异明显，可采用高/低优先级独立队列并给消费者设置保留配额。

### Q107. 怎么做一次可靠的 MQ 性能压测？
锁定 RabbitMQ 版本/队列类型、消息大小、复制副本数、磁盘、网络、发布 Confirm、Consumer ACK、Prefetch、消费者业务耗时；模拟稳定流量与突发洪峰，记录 P50/P95/P99、队列深度、资源告警、失败率、恢复时间与消息最终对账。**仅测发送 TPS 不算完整压测。**

---

<a id="outbox"></a>

## 九、MySQL 事务与最终一致性（108—121）

> **本章先懂**：MySQL 提交与 MQ 发布属于两个资源，默认不存在共同原子提交。Outbox 的价值是把「还有事件没发完」变成数据库中可恢复、可扫描的事实，而不是消灭重复；真正的业务一致性还要靠消费幂等、状态机、补偿和对账完成。

### Q108. MySQL + RabbitMQ 为什么存在双写一致性问题？
MySQL 事务提交与 MQ 消息发布是两个独立资源操作，默认没有原子性。无论先执行哪一个，都存在应用崩溃、网络超时或其中一个成功而另一方失败的窗口。

### Q109. 为什么常见方案是 Outbox，而不是 XA？
Outbox 利用数据库本地 ACID 将业务与事件共同提交，不需要 DB/MQ 统一协调器；配合异步投递器可容忍暂时的 MQ 故障。代价是延迟增加、Outbox 清理与投递监控、重复发送，因此需要消费幂等。

### Q110. Transactional Outbox 的标准流程？
事务内更新业务表、插入 Outbox（状态 PENDING）→ 事务提交 → 发布 Worker 取出 → RabbitMQ 发布并获得 Confirm → 标记 SENT。Confirm 不确定时应在重试后通过事件 ID 去重；Outbox 标记成功与 Broker 确认之间依然可能出现重复发送。

```mermaid
sequenceDiagram
    participant API as Order API
    participant DB as MySQL
    participant W as Outbox Worker
    participant MQ as RabbitMQ
    participant C as Consumer
    API->>DB: BEGIN
    API->>DB: UPDATE orders
    API->>DB: INSERT outbox(event_id, payload, PENDING)
    API->>DB: COMMIT
    W->>DB: 领取待投递事件
    W->>MQ: publish(event_id)
    MQ-->>W: Publisher Confirm
    W->>DB: 标记 SENT
    MQ->>C: deliver(event_id)
    C->>DB: 幂等标记 + 业务更新（同一事务）
    C-->>MQ: basicAck
```

### Q111. Outbox Worker 如何防止多个实例领取同一任务？
使用数据库行锁与受限批量领取，例如 MySQL 8.0 的 `SELECT ... FOR UPDATE SKIP LOCKED`，或租约（lease_until、owner）、状态机与合理的超时重试。**仅把行设置为 SENDING 但不处理 Worker 崩溃续租，会造成永久卡死。**

### Q112. Outbox 消息已 Confirm，但数据库更新 SENT 失败怎么办？
下次重新发送原事件，消费者通过稳定事件 ID 实现幂等。不要期望把「Broker Confirm + MySQL 更新」拼成原子事务；补偿设计就是为这个故障窗口服务。

### Q113. 能否只用本地事务提交后 `@TransactionalEventListener` 发 MQ？
`AFTER_COMMIT` 能避免未提交就发布，但**无法解决数据库已提交、进程随即崩溃导致事件丢失**。只对允许少量丢事件或具备额外扫描补偿的场景适用；强可靠业务应使用事务内 Outbox。

### Q114. CDC + Debezium 比轮询 Outbox 好在哪里？
CDC 从数据库变更日志捕获 Outbox 记录，减少高频轮询与热点表扫描，并提供接近实时的数据流。但需运维 Binlog 订阅、位点、Schema 演进、重放与下游投递链路；**CDC 仍不能自动解决消费者幂等**。

### Q115. 使用 RabbitMQ 能解决分布式事务吗？
它能支撑 Saga、异步状态机和补偿工作流，但 MQ 仅提供事件传输，**不自动让多个数据库更新成为原子提交**。业务应明确最终一致性、补偿时机、不可逆操作和重放策略。

### Q116. 订单创建 + 库存扣减，怎么用 MQ 保证一致性？
订单状态先为 PENDING；通过 Outbox 发布库存预留命令；库存消费者对 `orderId` 幂等预留并反馈成功/失败事件；订单状态机最终 CONFIRMED/CANCELLED，超时协调器发补偿。库存扣减本身应使用数据库原子条件更新（例如 `stock >= qty`），防止超卖。

### Q117. 幂等表与业务表要放同一个事务吗？
通常应该。对同一个数据库中的可事务性副作用，把 `INSERT processed_message` 与业务更新放进同一事务；事务失败同时回滚，避免记录「处理成功」但业务实际未完成。跨数据库/外部 API 时需要更复杂的幂等键与恢复状态。

### Q118. 只用分布式锁可以防止重复消费吗？
不够。锁可能失效、超时、跨网络故障；锁释放后消息重放还会再次执行。最终必须让业务动作本身可检测重复，例如唯一约束、版本 CAS、状态机和业务幂等请求 ID；锁仅解决并发竞争的一部分。

### Q119. MQ 延迟导致旧事件覆盖新状态，怎么处理？
事件附带业务实体版本和事件时间，但数据库主要按**业务版本**而非墙上时钟比较；通过 `UPDATE ... WHERE version = expected` 或「仅允许版本递增」阻止旧消息覆盖新状态。缺失事件需要补拉最新快照或触发修复。

### Q120. 如何证明消息最终一致？
定义不变量，如「已支付订单最终具有唯一积分入账记录」。定期按业务 ID 对账数据库与消息状态，统计异常个数/最长滞后时间，提供自动补偿、人工审批与审计轨迹。**仅观察队列空了，不等于所有业务状态正确。**

### Q121. 如何处理毒消息（Poison Message）？
分类识别永远失败的消息（格式错误、缺字段、违反状态机）、设置有界重试和 DLQ、记录事件及根因、隔离不影响正常流量；修复代码/数据后以原业务 ID 可控重放，监控重放成功率，并保障重放工具权限与审计。

---
<a id="spring"></a>

## 十、Spring Boot / Spring AMQP（122—137）

> **本章先懂**：框架负责连接、容器和回调生命周期，但不会替业务判断异常能否重试、事务何时完成、消息能否安全丢弃。Spring 的 `AUTO`、重试拦截器和 `defaultRequeueRejected` 必须结合实际语义配置，不能把默认行为当成生产可靠性方案。

### Q122. Spring Boot 集成 RabbitMQ 的主要组件？
`spring-boot-starter-amqp` 提供自动配置；`RabbitTemplate` 发送消息，`@RabbitListener` 消费，`RabbitAdmin` 管理声明，`CachingConnectionFactory` 缓存连接/Channel，`SimpleRabbitListenerContainerFactory` / `DirectRabbitListenerContainerFactory` 管理消费容器。

### Q123. RabbitTemplate 的 ConfirmCallback 和 ReturnsCallback 分别何时触发？
`ConfirmCallback` 处理 Broker 发布确认 ACK/NACK；`ReturnsCallback` 配合 `mandatory=true` 处理路由到零队列的消息。两种机制必须都配置并关联消息 ID；Return 与 ACK 同时出现并不矛盾。

### Q124. Spring 中 AUTO、MANUAL、NONE 确认模式分别表示什么？
`AUTO`：Spring Listener 容器在处理方法正常完成后确认，异常时根据容器与错误处理策略拒绝/重投递；`MANUAL`：业务显式调用 Channel ACK/NACK；`NONE`：不等待消费者 ACK。**Spring AUTO ≠ AMQP no-ack。**

### Q125. @RabbitListener 中异常后会怎样？
由容器 ACK 模式、异常处理器、重试拦截器及 `defaultRequeueRejected` 决定。若没有显式策略，可能反复重入队造成热循环。生产中应配置错误分类、有限重试、DLQ，并结合幂等防止多次业务副作用。

### Q126. 如何在 Spring 中配置消费者并发和 Prefetch？
可以在 `spring.rabbitmq.listener.simple.concurrency`、`max-concurrency`、`prefetch` 设置 Simple 容器参数，或者通过自定义容器工厂配置。并发数不是越高越好，要看下游数据库连接池、接口 QPS、CPU 与业务是否要求顺序。

### Q127. SimpleRabbitListenerContainerFactory 与 DirectRabbitListenerContainerFactory 区别？
Simple 容器通常以工作线程和队列消费者管理来封装消费；Direct 容器让客户端投递回调更直接地在容器逻辑中执行，调度模型与并发配置有差异。选型不能仅看名字，需关注长耗时业务、线程利用、恢复与动态伸缩，做实测。

### Q128. 为什么不能在多个线程无保护共享 RabbitMQ Channel？
AMQP Channel 有确认序号、传输帧和协议状态，原生 Java 客户端不建议跨线程并发共享发布 Channel；交错帧可能导致协议异常。生产端优先使用 Spring `RabbitTemplate` + 连接工厂缓存，或为每线程分配独立 Channel。

### Q129. 业务代码异常时，应该直接在 catch 中 basicAck 吗？
原则是只在业务事务确实完成或明确判定「重复已完成」后 ACK；临时失败要经过受控重试，永久失败应 NACK 且转 DLQ。**吞异常再 ACK** 会制造静默数据丢失。

### Q130. 如何启用 JSON 消息序列化？
用 Jackson 消息转换器或明确序列化为 JSON，并约定 `contentType`、事件类型和 Schema 版本。不同语言之间要避免 Java 对象特定序列化格式；处理反序列化失败时可将原消息隔离至 DLQ。

### Q131. 监听器是否可以加 `@Transactional`？
可以将消费者内部的数据库操作纳入 MySQL 本地事务，但 RabbitMQ ACK 与 MySQL 提交并非天然一个原子事务。业务应保证**事务提交后 ACK**；若 ACK 失败重投递，由幂等保护。

### Q132. `@RabbitListener` 中启用异步 `CompletableFuture` 有什么风险？
处理还没完成就 ACK 会丢任务。Spring AMQP 支持异步返回类型的 ACK 管理，但应使用适合的容器配置并验证异常传播、关闭与重试；使用自定义异步线程时特别小心 ACK 所属 Channel 及线程生命周期。

### Q133. RPC 模式（Request/Reply）是否推荐？
RabbitMQ 支持 `replyTo`、`correlationId`、Direct Reply-to 等请求/响应模式，但同步等待响应会部分丧失异步解耦的优势。适合某些集成协议场景；低延时强同步调用通常先评估 HTTP/gRPC。

### Q134. Spring Rabbit RetryTemplate 的重试范围有哪些？
发送端模板重试、消费者本地重试拦截器、Broker 重投递和延时重试队列是**不同层次**。消费者本地重试占用处理线程，次数过多会放大热点；应为每层指定重试上限与可观测指标。

### Q135. 生产者如何处理 NACK 与 Return？
按 Correlation ID 查到 Outbox 消息，NACK 标记重试；Return 通常提示配置或路由异常，先检查拓扑并暂停盲目重试。不要在回调里执行长时间阻塞 DB 操作，建议派发给受控线程/事件处理器完成状态更新。

### Q136. 应用重启后消费者能否自动恢复？
Spring 监听器容器通常具备连接恢复、队列声明与重新消费能力，但具体配置要验证 Broker 节点切换、认证错误、声明参数冲突等情况。恢复成功后的第一批重投递可能重复，业务仍需幂等。

### Q137. Spring AMQP 和 Spring Cloud Stream 怎么选？
Spring AMQP 更贴近 RabbitMQ 的 Exchange、Queue、Confirm、ACK 机制，适合对拓扑和可靠性有精细控制的系统。Spring Cloud Stream 提供更高层事件编程模型与 binder 抽象，方便多中间件平台化，但可能限制使用 RabbitMQ 专有特性；选择应基于运维和工程复杂度。

---

<a id="operations"></a>

## 十一、监控、运维和安全（138—152）

> **本章先懂**：Broker 指标解释系统是否健康，业务指标解释用户是否受影响，两者缺一不可。告警必须连接到负责人、处置时限和 Runbook；恢复后还要对账，否则「队列恢复」可能只是把异常快速转移到了 DLQ。

### Q138. RabbitMQ 最重要的监控指标有哪些？
生产端 publish rate / confirms / returns / NACK；队列端 ready / unacked / ingress / deliver / ack / redelivery / DLQ；Broker 端 CPU、内存、磁盘剩余量、磁盘写延迟、文件句柄、连接/Channel、资源告警；集群端节点存活、网络分区、Quorum 成员与 Leader。

### Q139. 消息堆积时如何第一时间定位？
先比较 publish/s 与 ack/s，再查看 ready 与 unacked：
- ready 持续上升：吞吐缺口、没有消费者、订阅绑定问题或限流；
- unacked 很高：消费者耗时、异常、ACK 缺失或 Prefetch 过高；
- publish 卡住：Broker 资源水位、Confirm 延迟或网络故障。

### Q140. 为什么只盯队列消息总数不够？
一千条消息可能都是轻量任务，也可能是大体积且 P99 要求严格的任务；队列长度不等于排队时间。应结合 `消息年龄（oldest age）`、消费者业务处理耗时、产消速率和 SLA 偏差。

### Q141. 如何监控消费者处理失败率？
应用侧显式上报 `message_processed_total{result=success/failure}`、业务事件类型、消费 P95/P99、重试次数、DLQ 事件数和超时；避免在 Prometheus Label 中直接写用户 ID/订单 ID 导致高基数。Trace ID 用于日志和追踪。

### Q142. 常见管理入口和监控端口是什么？
AMQP 非 TLS 通常 5672，TLS 5671；Management HTTP 默认 15672（需启用插件）；Prometheus 端点常为 15692（需插件）；集群间常见 25672、epmd 4369。**生产不要把管理与集群互联端口暴露公网。**

### Q143. rabbitmqctl 与 rabbitmq-diagnostics 区别？
`rabbitmqctl` 偏向管理节点、用户、权限、策略、队列状态；`rabbitmq-diagnostics` 偏向健康检查、监听端口、连接问题和资源诊断。不同版本参数可能变化，以 `--help` 和具体版本官方文档为准。

### Q144. 集群节点启动失败，如何排查？
检查 Erlang/RabbitMQ 版本兼容性、节点名与 DNS、Erlang Cookie（集群身份凭据）、数据目录权限、磁盘空间、端口占用、启动日志以及元数据存储状态。不要看到节点起不来就执行 `reset` 或删除数据目录。

### Q145. RabbitMQ 是否只需要增加 JVM 堆内存？
不是。RabbitMQ Broker 运行于 **BEAM（Erlang VM）**，不是 Java JVM；客户端 Spring Boot 才运行于 JVM。Broker 的内存、Erlang 进程、二进制堆和操作系统资源监控，与 Java 应用的 GC 调优是不同问题。

### Q146. 什么是 Resource Alarm？
RabbitMQ 的内存/磁盘等资源保护机制。当超过告警条件时可能阻止或限制发布操作，防止节点进一步耗尽资源。应通过产消限流、扩容磁盘、修复积压等缓解，而不是长期关闭保护机制。

### Q147. 如何做好 RabbitMQ 身份鉴权？
创建独立业务用户，按 vhost 设置最小读写/配置权限；生产禁止使用默认弱凭据；启用 TLS、限制管理 API 与集群端口、轮换密钥，并审计权限修改与拓扑删除。

### Q148. 如何进行零停机滚动升级？
先确认当前到目标版本的支持升级路径与特性标记（Feature Flags），检查集群健康和副本成员状态，再逐个节点升级并验证 Quorum 多数派、Leader、生产消费 Confirm/ACK。绝不能只按「一次停一台」就断定安全，还需考虑同一故障域、网络抖动和特殊版本迁移约束。

### Q149. rabbitmqctl list_queues 应重点看哪些字段？
队列名称、消息总数、`messages_ready`、`messages_unacknowledged`、消费者数，以及队列类型和状态（部分字段依版本支持情况而异）。还要结合 Management API/Prometheus 观察发布、确认、重投递和 DLQ 的变化。

### Q150. 如何防止误删队列造成重大事故？
限制权限与变更审批，IaC 管理生产拓扑，对关键队列设置审计与告警；建立从消息业务源重新生成事件的能力和演练恢复流程。复制队列无法防止所有副本共同接受的合法删除命令。

### Q151. 为什么测试环境可用、生产高峰时却卡住？
测试常忽略消息大小分布、突发比、下游调用时延、磁盘 fsync、真实复制成员数和重试流量。需要生产相近流量回放与故障注入，不只是单机吞吐基准。

### Q152. RabbitMQ 告警体系如何分级？
P0：关键业务事件持续丢失、确认异常、Quorum 无多数派；P1：消息年龄超过 SLA、大量 DLQ、资源告警持续；P2：吞吐低于基线、重试率上升、容量接近阈值。告警要有负责人、Runbook、证据采集和恢复后对账。

---

<a id="architecture"></a>

## 十二、架构设计和技术选型（153—165）

> **本章先懂**：先定义业务不变量、故障模型、SLO 与团队运维能力，再讨论 RabbitMQ、Kafka 或 RocketMQ。P7 级方案必须能解释放弃其他方案的原因、最坏故障下的行为、恢复步骤，以及如何用压测、故障注入和对账证明承诺成立。

### Q153. RabbitMQ、Kafka、RocketMQ 的定位差异？
RabbitMQ 强在灵活路由、任务队列和成熟 AMQP 语义；Kafka 强在分区持久日志、流处理生态和高吞吐可重放；RocketMQ 偏业务消息、顺序、定时与事务消息等综合场景。不能只凭 TPS 排名，必须比较消息保存模型、消费语义、运营成本、部署成熟度和团队能力。

### Q154. RabbitMQ 与 Redis Streams 怎么选？
Redis Streams 提供 Redis 生态内的追加日志与 Consumer Group，适合已经深度依赖 Redis 的适中任务场景；RabbitMQ 的路由、确认、死信和 Quorum/Stream 类型更面向独立消息中间件需求。两者仍需为数据可靠性、积压恢复与消费者幂等设计。

### Q155. Kafka 的 Consumer Group 和 RabbitMQ 竞争消费者相同吗？
都有负载分摊意图，但 Kafka 主要按**分区归属**分配消费，Offset 推进与消息保留独立；RabbitMQ 工作队列在消费者 ACK 后完成任务、消息删除/清理。处理重放、顺序和扩容策略完全不同。

### Q156. 如何设计一个 10 万 TPS 的 MQ 系统？
先澄清单消息大小、负载峰谷、业务 SLA、消息持久化/复制要求和下游能力；然后用**多队列分区、多 Leader、批量和异步 Confirm、合理的 Prefetch、水平消费、磁盘/网络容量规划**压测验证。不能声称「单个 Quorum Queue 默认即可稳定 10 万 TPS」。

### Q157. 电商订单超时关闭，如何设计？
创建订单时写 MySQL 状态 + Outbox 超时任务；延迟到期时消费者**再次校验订单是否仍未支付**，按版本条件更新关闭，取消占用库存并发补偿事件。延迟消息可能早到、晚到、重到，因此必须状态校验，而不是到时无条件关单。

### Q158. 支付成功通知如何防止重复发放权益？
以支付流水号/订单号建立唯一入账约束；消费者事务内写入处理记录和权益流水，再 ACK；外部第三方接口需要业务幂等键和查询补偿。重复消息应返回业务「已完成」，不能重复增加积分/权益。

### Q159. 文件解析/向量化任务如何使用 RabbitMQ？
API 将任务元数据存库和文件存对象存储，写 Outbox 发布 `document.parse.requested`；解析 Worker 按任务 ID 与租约执行解析，产出片段；后续 Embedding Worker 消费分阶段事件。避免大文件经过 MQ，并维护可恢复的任务状态与 Checkpoint。

### Q160. 多租户 SaaS 如何隔离 RabbitMQ 流量？
可按隔离等级使用独立 vhost、用户权限、队列命名、业务配额和不同 Consumer Pool；注意**单靠 vhost 不隔离 CPU/磁盘**。对高负载租户可使用独立队列池/集群，并避免 tenantId 在监控标签中产生高基数。

### Q161. 如何处理动态扩容时的严格顺序？
先固定业务分区键映射，明确分区数变更的迁移期；等待旧分区任务完成或建立版本屏障，再切换新映射。消费端以业务版本保证幂等和单调更新，避免重新哈希后旧新消息被不同 Worker 并行处理。

### Q162. 什么是 Saga？RabbitMQ 在 Saga 中承担什么角色？
Saga 将跨服务业务分为多个可提交步骤，失败时按补偿规则逆向处理；RabbitMQ 用于传递命令/事件、驱动 Saga 状态机。补偿不是数据库真正回滚，外部支付、物流等不可逆操作应设计人工介入与业务逆转逻辑。

### Q163. 如何处理跨服务消息版本升级？
事件采用 `eventType`、`schemaVersion`，遵循向后兼容原则（优先增量字段），生产端和消费者灰度发布；旧消费者无法识别的新版本进入异常隔离。禁止未经兼容评估就直接重命名业务字段导致大量 DLQ。

### Q164. 如果 MQ 完全不可用，订单还能接单吗？
取决于业务容错要求：若订单核心事务只依赖本地 DB+Outbox，可在 Outbox 有容量且可恢复的前提下继续接单，并对非核心通知延迟降级；若消息依赖决定库存可用性或必须同步确认，就需要拒绝/排队或切换降级策略。应定义 RTO、积压上限和拒绝策略。

### Q165. 架构师如何证明消息系统真正可靠？
提出 **业务不变量 + 故障模型 + 可测量 SLO**；演练网络断开、Broker 主节点故障、Confirm 丢失、重复投递、消费者崩溃、死信不可路由、DB 回滚及大量堆积；然后对账确认既不缺业务结果也没有重复副作用。可靠性由端到端证据证明，不由一句「MQ 已持久化」证明。

### P7 架构评审清单：方案必须回答的 8 个问题

| 评审维度 | 合格方案应给出的产出 | 不合格信号 |
|---|---|---|
| 业务目标 | 明确业务不变量、核心/非核心事件、可接受延迟和错误预算 | 只说「高可用、不丢消息」，没有业务验收条件 |
| 故障模型 | 列出进程崩溃、ACK 丢失、节点故障、网络分区、误删、DLX 不可路由等窗口 | 用持久化或三副本覆盖所有故障想象 |
| 一致性边界 | 给出 Outbox、幂等键、版本/状态机、外部结果查询和补偿策略 | 把 Confirm 当作分布式事务或 Exactly Once |
| 失败处置 | 有界重试、DLQ 拓扑、告警 Owner、人工 SOP、审批审计、重放限速 | 无限 requeue；DLQ 无人负责；出事全部重发 |
| 容量与性能 | 消息大小、峰谷流量、积压预算、Prefetch、下游容量、背压和扩容方式 | 只报发送 TPS；单队列无限加消费者 |
| 高可用与灾备 | 队列类型、成员与故障域、多数派行为、RPO/RTO、备份和恢复演练 | 认为有三节点集群就自动有三副本和灾备 |
| 演进与安全 | Schema 兼容、拓扑 IaC、灰度迁移、最小权限、敏感数据与多租户隔离 | 启动时随意改参数；把管理端暴露公网；消息体放大文件 |
| 验证与运营 | 压测、故障注入、端到端追踪、消息年龄、DLQ 超龄、业务对账和复盘 | 只看队列深度；以消费 ACK 或 DLQ 清空作为恢复证明 |

---
<a id="code"></a>

## 十三、可复用的 Spring Boot 配置与 Java 实现

> **示例边界**：Spring Boot 3.x、Spring AMQP，MySQL 8.0，Java 21。演示「Publisher Confirm + Return + Quorum Queue + 手动 ACK + MySQL 消费幂等」；需要根据实际依赖版本调整 import、监控与异常处理。代码不负责自动创建完整业务数据库。生产系统还需 Outbox 扫描器、超时对账和运维告警。

### 13.1 Maven 依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jdbc</artifactId>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### 13.2 application.yml

```yaml
spring:
  rabbitmq:
    addresses: ${RABBITMQ_ADDRESSES:127.0.0.1:5672}
    username: ${RABBITMQ_USERNAME:app}
    password: ${RABBITMQ_PASSWORD}
    virtual-host: ${RABBITMQ_VHOST:/app}
    requested-heartbeat: 30s
    connection-timeout: 5s
    publisher-confirm-type: correlated
    publisher-returns: true
    template:
      mandatory: true
    listener:
      simple:
        acknowledge-mode: manual
        prefetch: 20
        concurrency: 3
        max-concurrency: 8
        default-requeue-rejected: false
  datasource:
    url: ${JDBC_URL}
    username: ${JDBC_USER}
    password: ${JDBC_PASSWORD}
```

说明：以上地址格式、超时值和并发仅为演示，生产需按 Spring Boot 小版本及集群接入方式验证。多个节点可用逗号分隔地址；负载均衡器和客户端重连策略应结合故障注入验收。`publisher-returns` 和 `mandatory` 需要共同启用，才可发现不可路由消息。

### 13.3 Exchange、Quorum Queue、DLX、Binding 声明

```java
@Configuration
public class RabbitTopology {
    public static final String EVENT_EXCHANGE = "app.events";
    public static final String DLX = "app.dlx";
    public static final String ORDER_QUEUE = "app.order.paid.qq";
    public static final String ORDER_DLQ = "app.order.paid.dlq";
    public static final String ROUTING_KEY = "order.paid.v1";

    @Bean
    public TopicExchange eventExchange() {
        return new TopicExchange(EVENT_EXCHANGE, true, false);
    }

    @Bean
    public DirectExchange deadLetterExchange() {
        return new DirectExchange(DLX, true, false);
    }

    @Bean
    public Queue paidQueue() {
        return QueueBuilder.durable(ORDER_QUEUE)
                .withArgument("x-queue-type", "quorum")
                .deadLetterExchange(DLX)
                .deadLetterRoutingKey("order.paid.dead")
                .build();
    }

    @Bean
    public Queue paidDlq() {
        return QueueBuilder.durable(ORDER_DLQ)
                .withArgument("x-queue-type", "quorum")
                .build();
    }

    @Bean
    public Binding orderBinding() {
        return BindingBuilder.bind(paidQueue())
                .to(eventExchange()).with(ROUTING_KEY);
    }

    @Bean
    public Binding deadLetterBinding() {
        return BindingBuilder.bind(paidDlq())
                .to(deadLetterExchange()).with("order.paid.dead");
    }
}
```

**注意**：示例默认 DLX 转发策略，不代表 Quorum 的 `at-least-once` 死信转发已启用。如业务要求 DLQ 转发更强的保证，应按 RabbitMQ 官方文档配置 Policy（含 `dead-letter-strategy=at-least-once`、`overflow=reject-publish` 等要求），并通过故障注入测试。

### 13.4 消息模型与生产者

```java
public record OrderPaidEvent(
        String eventId,
        long orderId,
        long version,
        Instant occurredAt) {}
```

```java
@Service
public class OrderEventPublisher {
    private final RabbitTemplate rabbitTemplate;

    public OrderEventPublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
        this.rabbitTemplate.setConfirmCallback((data, ack, cause) -> {
            String eventId = data == null ? "unknown" : data.getId();
            if (!ack) {
                // 仅示意：实际应异步记录并安排 Outbox 重试
                System.err.println("MQ NACK event=" + eventId + ", cause=" + cause);
            }
        });
        this.rabbitTemplate.setReturnsCallback(returned -> {
            // NO_ROUTE：核对 Exchange / RoutingKey / Binding，不应盲目无限重发
            System.err.println("MQ RETURN code=" + returned.getReplyCode()
                    + ", key=" + returned.getRoutingKey());
        });
    }

    public void publish(OrderPaidEvent event) {
        CorrelationData correlationData = new CorrelationData(event.eventId());
        rabbitTemplate.convertAndSend(
                RabbitTopology.EVENT_EXCHANGE,
                RabbitTopology.ROUTING_KEY,
                event,
                message -> {
                    message.getMessageProperties().setMessageId(event.eventId());
                    message.getMessageProperties()
                            .setDeliveryMode(MessageDeliveryMode.PERSISTENT);
                    return message;
                },
                correlationData);
        // 注意：方法返回不代表 Broker Confirm 成功
    }
}
```

**生产改进点**：在独立配置 Bean 中注册 Confirm/Returns 回调，避免多个业务组件争用同一个 `RabbitTemplate` 的单个回调入口。真正的生产系统必须使用持久 Outbox 存储未完成发布状态、按 `eventId` 关联 Confirm 及重试，并记录消息结果未知的情况。JSON 消息转换器需另外配置，不应依赖默认 Java 对象序列化格式。

```java
@Configuration
public class JsonMessageConfig {
    @Bean
    public MessageConverter rabbitJsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

> `Jackson2JsonMessageConverter` 在不同 Spring AMQP 大版本可能存在弃用或替代类；使用项目实际版本对应的 Jackson JSON Converter 即可。

### 13.5 MySQL 消费幂等 DDL

```sql
CREATE TABLE consumed_message (
  consumer_name VARCHAR(80) NOT NULL,
  message_id VARCHAR(100) NOT NULL,
  processed_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (consumer_name, message_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE order_projection (
  order_id BIGINT NOT NULL PRIMARY KEY,
  payment_status VARCHAR(32) NOT NULL,
  version BIGINT NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 13.6 事务内「去重 + 业务更新」，提交后 ACK

```java
@Service
public class OrderProjectionService {
    private final JdbcTemplate jdbc;

    public OrderProjectionService(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Transactional
    public void applyOnce(OrderPaidEvent event) {
        // MySQL 专用 INSERT IGNORE：唯一键冲突返回 0。
        // 真实工程应区分其它告警/错误，避免忽略非预期的数据异常。
        int inserted = jdbc.update("""
            INSERT IGNORE INTO consumed_message(consumer_name, message_id)
            VALUES (?, ?)
            """, "order-projection", event.eventId());
        if (inserted == 0) {
            return; // 已完成的同一逻辑事件
        }

        // 仅作为投影示例：具体业务须验证状态机和版本约束。
        jdbc.update("""
            INSERT INTO order_projection(order_id, payment_status, version)
            VALUES (?, 'PAID', ?)
            ON DUPLICATE KEY UPDATE
              payment_status = IF(version < VALUES(version), 'PAID', payment_status),
              version = GREATEST(version, VALUES(version))
            """, event.orderId(), event.version());
    }
}
```

**事务边界**：`applyOnce` 必须通过其他 Spring Bean 调用，使 `@Transactional` 生效；方法正常返回时本地事务已经提交，然后才发送 Broker ACK。此代码只用于解释核心机制，不包括业务权限校验、状态变更审计、Outbox 和财务级别对账。

```java
@Component
public class OrderPaidListener {
    private final OrderProjectionService service;

    public OrderPaidListener(OrderProjectionService service) {
        this.service = service;
    }

    @RabbitListener(queues = RabbitTopology.ORDER_QUEUE)
    public void receive(OrderPaidEvent event, Channel channel,
                        @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
        try {
            service.applyOnce(event); // MySQL 提交完成后才返回
            channel.basicAck(tag, false);
        } catch (Exception ex) {
            // 示例采取直接进入 DLQ，避免无界 requeue 热循环。
            // 生产环境应将瞬时错误与永久错误分开，设置延迟、有界重试。
            channel.basicNack(tag, false, false);
        }
    }
}
```

需要额外考虑：`basicAck`/`basicNack` 本身也可能因 Channel 故障而异常；此时让 Broker 根据连接状态恢复，后续重复消息由幂等表处理。若反序列化失败发生在 Listener 方法执行之前，需要配置容器级 Error Handler/Reject 策略。

### 13.7 生产者 Outbox DDL（示例）

```sql
CREATE TABLE outbox_event (
  id BIGINT NOT NULL PRIMARY KEY,
  event_id VARCHAR(100) NOT NULL,
  aggregate_id VARCHAR(100) NOT NULL,
  event_type VARCHAR(100) NOT NULL,
  payload JSON NOT NULL,
  state VARCHAR(20) NOT NULL DEFAULT 'PENDING',
  attempts INT NOT NULL DEFAULT 0,
  next_attempt_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  lease_owner VARCHAR(100) DEFAULT NULL,
  lease_until DATETIME(3) DEFAULT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
    ON UPDATE CURRENT_TIMESTAMP(3),
  UNIQUE KEY uk_outbox_event_id(event_id),
  KEY idx_outbox_schedule(state, next_attempt_at, lease_until)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Outbox 领取逻辑：事务内按状态与可领取时间范围查找记录并加行锁 → 标记租约并提交 → 发布消息与等待异步 Confirm → 更新 SENT；如果 Worker 崩溃，在租约过期后其他 Worker 重领。需要按事件 ID 持久化 Confirm 结果和处理重试窗口，而不是假设所有异步回调都会送达。

### 13.8 死信处置台账 DDL（示例）

```sql
CREATE TABLE dead_letter_case (
  case_id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  consumer_name VARCHAR(80) NOT NULL,
  message_id VARCHAR(100) NOT NULL,
  business_key VARCHAR(100) DEFAULT NULL,
  event_type VARCHAR(100) DEFAULT NULL,
  schema_version VARCHAR(32) DEFAULT NULL,
  original_queue VARCHAR(200) NOT NULL,
  original_routing_key VARCHAR(200) DEFAULT NULL,
  evidence_uri VARCHAR(512) NOT NULL,
  payload_hash CHAR(64) NOT NULL,
  error_category VARCHAR(64) NOT NULL,
  state VARCHAR(32) NOT NULL DEFAULT 'NEW',
  owner_name VARCHAR(80) DEFAULT NULL,
  version BIGINT NOT NULL DEFAULT 0,
  reconcile_note VARCHAR(1000) DEFAULT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
    ON UPDATE CURRENT_TIMESTAMP(3),
  UNIQUE KEY uk_dlq_consumer_message(consumer_name, message_id),
  KEY idx_dlq_case_state_time(state, updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE dead_letter_replay (
  replay_id VARCHAR(64) NOT NULL PRIMARY KEY,
  case_id BIGINT NOT NULL,
  replay_attempt INT NOT NULL,
  correlation_id VARCHAR(100) DEFAULT NULL,
  target_exchange VARCHAR(200) NOT NULL,
  target_routing_key VARCHAR(200) NOT NULL,
  state VARCHAR(32) NOT NULL DEFAULT 'PUBLISHING',
  requested_by VARCHAR(80) NOT NULL,
  approved_by VARCHAR(80) NOT NULL,
  error_summary VARCHAR(1000) DEFAULT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
    ON UPDATE CURRENT_TIMESTAMP(3),
  UNIQUE KEY uk_dlq_case_attempt(case_id, replay_attempt),
  KEY idx_dlq_replay_state_time(state, updated_at),
  CONSTRAINT fk_dlq_replay_case FOREIGN KEY(case_id)
    REFERENCES dead_letter_case(case_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`evidence_uri` 指向受控证据存储，台账不默认复制完整敏感消息体；`payload_hash` 用于发现同 ID 不同内容。`state` 应由应用按允许的状态机转换，并通过 `version` 或条件更新防并发。重放表记录的是每次尝试，不能在重试时直接覆盖掉上一次 `UNKNOWN` 的审计历史。示例没有给出统一清理 TTL，保留周期应按业务审计与隐私要求制定。

### 13.9 消息可靠性检查矩阵

| 故障点 | 直接后果 | 防护机制 | 验收手段 |
|---|---|---|---|
| DB 已提交、发 MQ 前崩溃 | 事件丢失 | Outbox | 在事务提交后强制终止进程 |
| Publish ACK 丢失 | 重发导致重复 | Confirm + 重试 + 幂等 | 故障注入和对账 |
| 路由键错误 | NO_ROUTE | mandatory + Returns | 发送错误 RoutingKey |
| Broker Leader 崩溃 | 短暂不可用/未知结果 | Quorum + 重试 | kill Leader、测恢复 |
| 消费成功、ACK 丢失 | 重复处理 | DB 唯一约束 | 消费提交后强断 Channel |
| 消费者永远报错 | 重试风暴 | 有界重试 + DLQ | 注入非法事件 |
| DLQ 目标不可达 | 异常消息可能丢失 | 可靠死信策略/补偿 | 断开 DLQ 目标 |
| 重放已发布、原 DLQ ACK 前宕机 | 原消息再次出现 | replay attempt 台账 + 稳定 messageId | 在 PUBLISHED 后强制终止工具 |
| 重放不可路由但 Confirm ACK | 误判 PUBLISHED | mandatory Return 与 Confirm 关联 | 删除目标 Binding 后重放测试样本 |
| 两人同时处理同一事件 | 重复重放或覆盖状态 | case version/CAS + attempt 唯一键 | 并发提交相同审批与执行请求 |
| 下游数据库变慢 | ready/unacked 增长 | Prefetch + 限流 | 模拟慢 SQL 和连接池耗尽 |

---

<a id="runbook"></a>

## 十四、真实生产故障排查手册

### 故障 1：队列积压持续增加

**现象**：`messages_ready` 持续上升，队列延迟增加。

**排查顺序**：
1. 对比 publish rate 和 ack rate；确认是否出现突发流量或消费能力下降。
2. 核对消费者数量、连接与 Channel 状态、最近版本变更。
3. 分析下游 MySQL/HTTP P95、线程池、GC、网络、超时与异常率。
4. 观察 MQ Broker 内存/磁盘告警、Quorum Leader、磁盘写入与节点负载。
5. 限制上游、扩容消费者或增加分区，不要直接清空队列。

**恢复验收**：ready 持续下降、业务事件年龄回到 SLA 内、DLQ 未异常增加、对账无丢失。

### 故障 2：`messages_unacknowledged` 非常高

可能原因：Prefetch 太大、消费者业务长时间阻塞、死锁/慢 SQL、ACK 代码漏调用、Channel 异常、线程池任务排队。排查消费者进程线程栈与数据库事务；临时减小 Prefetch 和消费并发、给长任务设置可恢复阶段。**不要只通过强制重启消费服务清理 unacked**，因为会触发大量重复投递。

### 故障 3：生产者发消息但消费者没收到

逐项核对：
- Exchange 是否存在、类型是否正确；
- Queue/Binding/Routing Key 是否匹配；
- 是否配置 `mandatory=true` 与 Return 回调；
- 是否只收到了 Confirm ACK，却忽略 Return；
- Queue 是否被 auto-delete/exclusive 清理；
- TTL、最大队列长度、Quorum delivery limit 是否起作用；
- 消费者是否订阅了不同 vhost；
- 是否在消费异常后直接 ACK/丢弃。

### 故障 4：收到重复消息

这是至少一次传输下的正常故障形态，重点分析生产者 Confirm 丢失后重试、消费成功但 ACK 失败、应用恢复后重新投递、DLX/重放工具重复发布。检查事件 `messageId` 是否跨重试稳定、业务幂等唯一键是否存在、是否错误地把 TTL Redis 键当唯一去重来源。

### 故障 5：RabbitMQ 内存告警或磁盘空间不足

- 首先查明队列 ready/unacked、消息大小、Stream 保留、死信循环和大量连接。
- 检查 `rabbitmq-diagnostics alarms`、磁盘剩余空间及监控曲线。
- 先限速和恢复消费，必要时按计划扩磁盘，不随意删除持久数据。
- 评估是否把图片、PDF、大 JSON 直接塞进消息体；迁移为对象存储引用。
- 针对持续积压设置上游限流和容量预算，避免反复触发告警。

### 故障 6：Quorum Queue 不能发布

排查成员数、存活节点、网络分区、Leader 选举、磁盘水位和版本兼容性。如果没有多数派，**不能通过任意强制改配置绕开共识来保障数据安全**。优先恢复故障节点和网络，确认日志状态；若涉及灾难恢复，按官方支持流程在可验证的备份与业务对账前提下执行。

### 故障 7：`PRECONDITION_FAILED - inequivalent arg` 错误

含义：使用同名队列/Exchange 声明时，参数与现有实体不同，例如队列原来是 Classic，现在声明为 Quorum。解决方法是核对历史拓扑和配置，制定迁移/新名称切换方案，**不要在生产上为了让应用启动直接删除旧队列**。

### 故障 8：消费者 `unknown delivery tag`

主要排查是否在错误 Channel 上 ACK、重复 ACK、错误使用 `multiple=true` 或异步线程管理失误。Delivery Tag 是 Channel 级作用域，不能跨 Channel 或消费实例保存复用。

### 故障 9：重试消息造成下游雪崩

发生 `nack(requeue=true)` 热循环时，消息会立即反复投递，压垮 Broker/消费者/DB。停用无限重入队、设置延时重试与次数上限、启用熔断和速率限制，问题事件进入 DLQ 后有序修复与重放。

### 故障 10：集群升级后旧队列不可用

检查是否跨 RabbitMQ 3.x → 4.x 并涉及 Classic Mirroring 删除、Classic Queue v1→v2 迁移、Feature Flags、Erlang 兼容、队列参数变化。按官方升级路径和容量评估，不把回滚等同于直接把二进制替换为旧版本。

### 故障 11：DLQ 突然增长或大量消息等待人工处理

先按异常签名、事件版本、消费者实例和时间窗口聚合，判断是否由刚发布的代码、Schema、权限、拓扑或下游故障引起；同时检查 DLQ 新增速率、最老消息年龄和业务影响。暂停无控制的自动重放，保留原消息和证据，修复根因后按「单条灰度 → 小批量限速 → 业务对账」恢复。若 DLX 未绑定或 DLQ 目标不可用，应立即修复拓扑并从 Outbox/业务事实对账，不能假设死信仍完整保存。完整步骤见[死信与人工处置闭环](#dead-letter-handbook)。

### 故障 12：重放后再次进入 DLQ，或工具显示结果未知

立即暂停当前批次，不要通过提高重试次数继续冲击。按 `caseId/replayId/messageId` 关联重放 Confirm、Return、目标消费日志、处置台账和业务表：

- 若收到 Return，即使 Confirm ACK 也按不可路由处理；修复目标 Exchange/Binding 后新建受控 attempt。
- 若 Confirm 超时，结果按未知处理；保持原事件 ID，先检查目标是否已经消费，原 DLQ 消息不得提前 ACK。
- 若目标消费者再次拒绝，核对根因是否真正修复、Schema 是否兼容、当前业务状态是否仍允许执行。
- 若 attempt 已是 `PUBLISHED`，恢复工具不得直接再发同一 attempt；先补原 DLQ ACK 状态和业务对账。
- 只有成功/失败清单、重复冲突和上下游业务差异都有明确结论后，才能继续下一批或关闭处置单。

### 常用只读诊断命令

```bash
# 节点状态和健康检查
rabbitmqctl status
rabbitmq-diagnostics check_running
rabbitmq-diagnostics listeners
rabbitmq-diagnostics alarms

# 集群与队列
rabbitmqctl cluster_status
rabbitmqctl list_queues -p /app name messages messages_ready messages_unacknowledged consumers
rabbitmqctl list_connections name state channels
rabbitmqctl list_channels connection number consumer_count messages_unacknowledged

# 交换机/绑定关系
rabbitmqctl list_exchanges -p /app name type durable
rabbitmqctl list_bindings -p /app

# 根据已启用插件/版本，获取详细统计还可使用 Management HTTP API 和 Prometheus
```

**运维谨慎操作**：不建议在没有备份/变更审批时使用 `purge_queue`、`delete_queue`、`reset`、`force_reset` 或直接删除数据目录。

### 一套可执行的告警指标模板

| 指标 | 告警逻辑（示例，需按 SLA 调整） |
|---|---|
| `oldest_unprocessed_event_age` | 连续 5 分钟大于业务容忍时延 |
| `ready` 增长速率 | publish/ack 差值为正持续 10 分钟 |
| `unacked` | 占消费者最大允许在途窗口比例异常 |
| `DLQ messages` | 任何关键业务 DLQ 增长或超出基线 |
| `publish confirm p99` | 持续高于压测基线且有结果未知 |
| `redelivery rate` | 高于正常故障恢复重投递水平 |
| `node resource alarms` | 告警出现即跟踪原因与消除进度 |
| `quorum availability` | 任何关键 Quorum Queue 丢失可用多数派 |

---

<a id="diagrams"></a>

## 十五、Mermaid 架构与时序图合集

### 15.1 可靠发布与消费三段式保障

```mermaid
flowchart LR
    A[业务事务] --> B[(MySQL Outbox)]
    B --> C[Publisher]
    C -->|Publish + messageId| D{Exchange / Routing}
    D --> Q[(Quorum Queue)]
    D -.->|mandatory + return| R[不可路由处理]
    Q -.->|Publisher Confirm| C
    Q --> E[Consumer]
    E --> F[(幂等唯一键 + 业务事务)]
    F -->|提交成功| G[Consumer ACK]
    E -->|受控失败| H[(Dead Letter Queue)]
```

### 15.2 消费重复的经典时间窗口

```mermaid
sequenceDiagram
    participant MQ as RabbitMQ
    participant C as Consumer
    participant DB as MySQL
    MQ->>C: deliver(eventId=E1)
    C->>DB: BEGIN + 幂等标记 + 业务更新
    DB-->>C: COMMIT 成功
    Note over C,MQ: ACK 前网络中断 / 进程崩溃
    MQ->>C: redeliver(eventId=E1)
    C->>DB: INSERT IGNORE 幂等标记
    DB-->>C: duplicate，跳过业务副作用
    C->>MQ: ACK
```

### 15.3 延时重试与死信分层

```mermaid
flowchart TB
    Q[(业务队列)] --> C[Consumer]
    C --> D{处理成功?}
    D -->|是| ACK[ACK]
    D -->|否| T{可恢复 & 未超限?}
    T -->|是| R[(延迟重试队列)]
    R -->|到期重新发布| Q
    T -->|否| DLX{死信交换机}
    DLX --> DLQ[(Dead Letter Queue)]
    DLQ --> M[告警 + 人工/自动补偿]
    M -->|修复后安全重放| Q
```

> 注意：重试链路中的「发布 + 确认 + ACK 原消息」需要可靠转移机制，不能在没有确认的情况下先 ACK 原消息；图中用逻辑流程简化了实现细节。

### 15.4 订单超时关闭

```mermaid
sequenceDiagram
    participant API as Order Service
    participant DB as MySQL
    participant MQ as RabbitMQ Delay / Scheduler
    participant W as Timeout Worker
    API->>DB: 创建订单 PENDING + Outbox
    API->>MQ: 异步安排到期检查（由 Outbox 发布）
    MQ-->>W: 到期事件 orderId
    W->>DB: 查询当前状态 + 版本
    alt 未支付、仍可关闭
      W->>DB: 条件更新为 CANCELLED
      W->>DB: 同事务记录释放库存事件
    else 已支付或已取消
      W->>W: 幂等跳过
    end
    W-->>MQ: ACK
```

### 15.5 多租户业务事件架构（逻辑视图）

```mermaid
flowchart TB
    T1[Tenant A API] --> O1[(Tenant A DB / Outbox)]
    T2[Tenant B API] --> O2[(Tenant B DB / Outbox)]
    O1 --> P[Publisher / Rate Limiter]
    O2 --> P
    P --> X{RabbitMQ Event Exchange}
    X -->|按租户/业务路由| QA[(Tenant A Quorum Queues)]
    X -->|按租户/业务路由| QB[(Tenant B Quorum Queues)]
    QA --> WA[Worker Pool A]
    QB --> WB[Worker Pool B]
    WA --> DA[(Tenant A Business Data)]
    WB --> DB[(Tenant B Business Data)]
    NOTE[高隔离等级应独立 vhost / 集群 / 资源配额] -.-> X
```

---

<a id="review"></a>

## 十六、速记提纲、面试追问与官方资料

### 16.1 40 秒回答「RabbitMQ 如何保证可靠性？」

> 首先我会拆成三段：业务数据库到生产者用 Transactional Outbox 防双写丢失；生产者到 Broker 用 Durable/持久消息、Publisher Confirm、mandatory Return 和必要的 Quorum Queue 复制；Broker 到消费者采用手动 ACK、有界重试、DLQ，并通过数据库唯一键/状态机实现消费幂等。DLQ 还要连接告警建单、根因修复、审批重放或补偿、限量灰度和审计流程。最后利用链路追踪、消息年龄监控、定期业务对账和故障注入验证结果。必须强调：Confirm 只保证 Broker 范围的确认，不代表消费者已经成功完成业务；DLQ 清空也不等于业务已经恢复。

### 16.2 20 道架构师面试追问（建议脱稿回答）

1. 发布者在收到 Confirm ACK 前断网，应重试还是等待？如何判断幂等？
2. 数据库提交成功但 Outbox 发布失败，如何保证事件补发？
3. Outbox Worker 重复领取同一记录，如何控制并发和租约？
4. 消费者业务完成但 ACK 丢失，如何避免重复扣款？
5. Quorum Queue 缺少多数派时，如何判断可用性与恢复流程？
6. 为什么 RabbitMQ 4.x 不再使用 Classic Mirroring？
7. 不同队列的相同事件如何追踪最终业务完成？
8. DLX 转发到目标队列失败时，消息安全如何保证？
9. TTL + DLX 的队头阻塞如何影响延迟误差？
10. 为什么 Prefetch=1000 可能导致负载不均与恢复风暴？
11. 通过哪些指标分辨「消费慢」和「发布被阻塞」？
12. 一个队列只有一个 Leader，水平扩容怎么突破瓶颈？
13. 强顺序与消费水平扩展冲突时如何取舍？
14. Redis 锁如何与消费幂等唯一约束协同？
15. Kafka 的重复消费模型与 RabbitMQ 的区别？
16. 消费事件导致外部 API 成功、本地 DB 失败，如何补偿？
17. 生产升级导致 Queue 类型变化，如何迁移且不丢消息？
18. 多租户共用 Broker 时，如何防止一个租户拖垮其他租户？
19. 订单创建、库存预留、支付回调与取消订单如何设计 Saga？
20. 设计 99.99% 消息链路可用性的测试与证据链？

### 16.3 常见误区速记

| 错误说法 | 更准确的表达 |
|---|---|
| RabbitMQ 一定保证消息不丢 | 需要端到端机制和故障模型 |
| durable 就代表消息持久化 | durable 是拓扑属性，消息持久化单独考虑 |
| Confirm ACK 代表消费者成功 | Confirm 和消费 ACK 不同域 |
| Broker ACK 丢失后重试不会重复 | 重试可能导致重复 |
| RabbitMQ 支持天然 Exactly Once | 通常需要业务幂等与状态机 |
| 多消费者天然严格顺序 | 处理完成顺序可能乱序 |
| `nack(requeue=true)` 永远安全 | 容易产生重试热循环 |
| TTL 到期必定立即清理 | TTL 不是严格毫秒定时调度 |
| RabbitMQ 集群自动复制所有队列 | 队列类型和成员配置决定数据复制 |
| Classic Mirrored Queue 是 RabbitMQ 4.x 推荐方案 | 4.0 已移除该功能 |
| RabbitMQ Broker 主要调 JVM 堆 | Broker 是 Erlang/BEAM，不是 JVM |
| 队列消息数为 0 就表示业务一致 | 还需业务对账、失败补偿和审计 |

### 16.4 官方技术参考（建议作为面试考证来源）

- [RabbitMQ 官方文档](https://www.rabbitmq.com/docs)
- [Publisher Confirms 与 Consumer Acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)
- [Classic Queues](https://www.rabbitmq.com/docs/classic-queues)
- [Streams 与 Superstreams](https://www.rabbitmq.com/docs/streams)
- [Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
- [Time-to-Live](https://www.rabbitmq.com/docs/ttl)
- [Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch)
- [Priority Queues](https://www.rabbitmq.com/docs/priority)
- [Clustering and Network Partitions](https://www.rabbitmq.com/docs/partitions)
- [RabbitMQ 4.0 变更公告](https://www.rabbitmq.com/docs/4.0/whats-new)
- [Spring AMQP RabbitTemplate / Publisher Confirms / Returns](https://docs.spring.io/spring-amqp/reference/amqp/template.html)
- [Spring AMQP Message Listener Containers](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/async-returns.html)
- [RabbitMQ Troubleshooting Networking](https://www.rabbitmq.com/docs/troubleshooting-networking)

---

**复习建议**：先按总览讲透一条事件的完整链路，再掌握 Q024—Q052（可靠性与幂等）、Q079—Q093（Quorum/Raft）、Q108—Q121（Outbox/最终一致性）、Q138—Q152（运维故障），并脱稿演练一次[死信与人工处置闭环](#dead-letter-handbook)。最后结合 Java 代码做 Broker Leader 故障、Confirm 丢失、消费者崩溃和 DLQ 不可路由的故障注入。高级面试最能拉开差距的是对失败窗口、架构取舍、业务约束、人工治理和数据安全边界的解释能力。
