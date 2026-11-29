# Redis 核心原理与生产级实践笔记

> **主题**：数据类型、性能原理、缓存雪崩/击穿/穿透、缓存一致性、分布式锁、Watchdog、Lua、Fencing Token、延时队列、失败隔离与人工处置、高可用与故障恢复  
> **适用技术栈**：Java / Spring Boot / MySQL 8 / Redis / Redisson  
> **版本说明**：示例主要按 Redis 7.x/8.x 的通用能力编写；个别命令的最低版本单独说明。  
> **核心原则**：**Redis 提供性能与协调，MySQL 提供业务权威状态，幂等和资源端校验确保故障后的正确性。**

---

## 目录

- [阅读指南：先分清 Redis 的三种角色](#reading-guide)
1. [Redis 是什么、解决什么问题](#1-redis-是什么解决什么问题)
2. [Redis 数据类型、底层结构与场景](#2-redis-数据类型底层结构与场景)
3. [Redis 为什么快](#3-redis-为什么快)
4. [缓存雪崩、击穿、穿透](#4-缓存雪崩击穿穿透)
5. [Redis 与 MySQL 缓存一致性](#5-redis-与-mysql-缓存一致性)
6. [Redis 分布式锁的原理、优点与缺点](#6-redis-分布式锁的原理优点与缺点)
7. [Redis 故障后如何确保锁安全：Fencing Token](#7-redis-故障后如何确保锁安全fencing-token)
8. [Redis 延时队列：ZSet、Stream 与 MySQL](#8-redis-延时队列zsetstream-与-mysql)
   - [Streams 的 PEL、重试与失败隔离](#stream-failure-model)
   - [Redis 类死信队列设计与人工处置](#redis-dead-letter)
   - [人工重放时序与处置台账](#redis-replay-bookkeeping)
9. [Redis 高可用与持久化](#9-redis-高可用与持久化)
10. [生产落地架构、监控与故障演练](#10-生产落地架构监控与故障演练)
11. [面试与架构评审问答](#11-面试与架构评审问答)
12. [官方参考资料](#12-官方参考资料)

---

<a id="reading-guide"></a>

## 阅读指南：先分清 Redis 的三种角色

- **第一遍看架构**：先读第 1 章和第 8 章，分清缓存、协调、队列三条链路，理解为什么它们不能使用同一套可靠性假设。
- **第二遍懂机制**：重点读缓存一致性、Owner Token、Fencing Token、Stream PEL 和 MySQL 任务状态机。每个机制都要能回答「解决什么故障、不能解决什么、代价是什么」。
- **第三遍练处置**：精读[失败隔离与人工处置](#redis-dead-letter)，并能讲清楚 Pending、重试、死信、重放和补偿的区别。

| Redis 角色 | 为什么使用 Redis | 故障时必须依靠什么 | 主要代价 |
| --- | --- | --- | --- |
| 缓存 | 降低读延迟与数据库压力 | MySQL 回源、TTL、可靠失效、回源限流 | 短暂不一致、雪崩/击穿/穿透风险 |
| 分布式协调 | 跨 JVM 提供低延迟租约、计数和互斥 | Owner Token、资源端 Fence/CAS、Fail Closed | 租约续约、异步复制丢锁、旧持有者问题 |
| 异步队列 | ZSet 提供到期索引，Stream 提供消费者组和 Pending 恢复 | MySQL 权威任务、幂等、租约、失败隔离、对账 | 重复投递、PEL 治理、容量与人工处置成本 |

**核心边界**：Redis 可以让链路更快、更易协调，但不能仅凭 `SET NX PX`、AOF、主从复制或 `XACK` 证明业务正确。关键业务仍要定义权威状态、失败恢复路径和可验证的最终结果。

---

## 1. Redis 是什么、解决什么问题

Redis 是以**内存数据结构**为中心的服务，支持不同的数据类型、原子命令、过期时间、持久化、复制、分片和消息消费功能。

在典型的 Java 微服务架构中，可以承担：

| 职责 | 典型能力 | 是否适合作为关键业务最终权威源 |
| --- | --- | --- |
| 高速缓存 | 热点数据、会话数据、查询结果 | 通常否；MySQL 是权威数据源 |
| 计数与统计 | 阅读数、活跃用户估算、排行榜 | 依业务容错要求判断 |
| 分布式协调 | 锁、限流、临时状态 | 可作协调层，不能单独提供所有故障下的正确性 |
| 消息消费 | Redis Stream、消费者组 | 可用，但要考虑持久化、复制丢失与幂等 |
| 延时调度 | ZSet 到期索引、Stream 分发 | 建议关键任务仍由数据库持久化 |

**图 1｜缓存、协调、队列三种角色与权威数据边界**

```mermaid
flowchart LR
    A["Client"] --> B["Spring Boot 实例集群"]
    B --> C["缓存读路径"]
    C --> D[("Redis Cache")]
    D -.->|Miss 后回源| E[("MySQL 权威数据")]
    B --> F["MySQL 业务事务 + Outbox"]
    F --> E
    F -.->|可靠缓存失效| D
    B --> G["关键资源协调"]
    G --> H["Redis Lock：减少争用"]
    H --> I["MySQL Fence / CAS：拒绝越权写入"]
    I --> E
    F --> J[("Redis ZSet：到期索引")]
    J --> K["Scheduler：原子转移"]
    K --> L[("Redis Stream：Ready")]
    L --> M["Worker：幂等 + 租约"]
    M --> N{"处理结果"}
    N -->|业务成功| O["MySQL DONE 后 XACK"]
    N -->|临时失败| P["有界重试"]
    P --> J
    N -->|永久失败或超过上限| Q["MySQL DEAD + 失败 Stream"]
    Q --> R["告警 + 人工处置"]
    R -->|修复后受控重放或补偿| F
```

> **不是“有 Redis 就可以不要 MySQL”**：缓存允许回源重建，锁需要资源端拒绝过期持有者，关键任务需要权威任务表恢复。三者共享 Redis 的低延迟优势，却有完全不同的正确性边界。

## 2. Redis 数据类型、底层结构与场景

### 2.1 常用数据类型总表

| 类型 | 特征 | 常用命令 | 典型场景 |
| --- | --- | --- | --- |
| **String** | 字符串、数字、二进制安全值 | `SET`、`GET`、`INCR`、`MGET` | 对象缓存、计数器、限流、锁 |
| **Hash** | 字段到字段值的映射 | `HSET`、`HGET`、`HMGET`、`HINCRBY` | 用户属性、对象局部更新 |
| **List** | 有序序列，两端操作方便 | `LPUSH`、`RPOP`、`BLMOVE` | 简单队列、待处理列表 |
| **Set** | 无序去重集合 | `SADD`、`SISMEMBER`、`SINTER` | 去重、标签、交并差 |
| **Sorted Set（ZSet）** | Member 唯一，按 Score 排序 | `ZADD`、`ZRANGE`、`ZREM` | 排行榜、延时任务索引 |
| **Stream** | 可追踪消息流、消费者组与 PEL | `XADD`、`XREADGROUP`、`XACK`、`XAUTOCLAIM` | 任务消费、事件流 |
| **Bitmap** | 对 String 的位操作 | `SETBIT`、`GETBIT`、`BITCOUNT` | 每日签到、状态位图 |
| **HyperLogLog** | 近似基数统计，存在估算误差 | `PFADD`、`PFCOUNT` | UV 统计 |
| **GEO** | 基于地理坐标索引 | `GEOADD`、`GEOSEARCH` | 附近地点 |

**补充**：JSON、Time Series、Vector Set 等功能取决于 Redis 版本、部署形态或模块支持，不能默认所有实例都可用。

### 2.2 重要类型示例

**String：对象缓存及原子计数**

```redis
SET product:1001 '{"id":1001,"price":99}' EX 3600
GET product:1001
INCR page:views:1001
```

**Hash：字段更新**

```redis
HSET user:1001 name Tom status active
HGET user:1001 name
HINCRBY user:1001 points 1
```

**Set：成员去重**

```redis
SADD article:1001:likes user-A user-B
SISMEMBER article:1001:likes user-A
SCARD article:1001:likes
```

**ZSet：按分数排序**

```redis
ZADD ranking 150 user-A
ZADD ranking 220 user-B
ZREVRANGE ranking 0 9 WITHSCORES
```

**Stream：消息流**

```redis
XADD orders * orderId 1001 type created
XGROUP CREATE orders workers 0 MKSTREAM
XREADGROUP GROUP workers worker-A COUNT 10 BLOCK 2000 STREAMS orders >
```

### 2.3 底层数据结构：理解而不死记

- String 使用 SDS 等字符串表示，支持长度记录、二进制安全访问。
- Hash、Set、ZSet 会根据元素规模和 Redis 版本使用不同内存编码：例如 listpack、哈希表、整数集合、跳表等。
- List 通常使用 quicklist 这类组织方式。
- ZSet 常见操作 `ZADD` 为 `O(log N)`，便于按照时间戳或分数范围查找。
- Stream 使用适合顺序消息与分组压缩的结构，并维护消费者组的 Pending Entries List（PEL）。

**复杂度是按操作讨论的**：`GET` 平均 `O(1)`，但读取一个超大值仍需要网络传输和内存复制；`HGETALL` 与 `SMEMBERS` 可能因集合过大拖慢 Redis。

---

## 3. Redis 为什么快

Redis 快的原因并不只有“纯内存”，还包括：

1. **以内存为主要访问介质**：通常不需要为每次读取访问磁盘。
2. **高效数据结构**：Hash 查找、ZSet 排序、位操作等针对常见场景优化。
3. **事件驱动与 I/O 多路复用**：少量线程即可管理大量连接。
4. **命令执行路径较短**：不需要执行完整 SQL 优化、复杂关系连接等流程。
5. **通常串行执行数据命令**：降低大量细粒度锁竞争；现代 Redis 仍有 I/O 和后台线程，不应笼统称为“所有操作只有一个线程”。
6. **批量命令与 Pipeline**：降低多次网络往返成本。

```mermaid
flowchart LR
    A[网络请求] --> B[I/O 多路复用 / 事件循环]
    B --> C[解析命令]
    C --> D[内存数据结构操作]
    D --> E[构造响应]
    E --> F[返回客户端]
    D -. RDB/AOF 持久化相关工作 .-> G[后台 I/O 或子进程]
```

### 3.1 为什么快也会突然变慢？

- `KEYS *`、大集合 `SMEMBERS`、大 Key `HGETALL`、长 Lua 脚本。
- AOF `fsync`、RDB 快照或 AOF Rewrite 期间的 I/O 压力。
- Redis 内存接近上限，操作系统发生 Swap 或内存碎片问题。
- 网络 RTT、连接池配置不合理、多次独立往返。
- 主从复制、集群迁槽、热点 Key 集中访问。

常用排查命令：

```redis
INFO memory
INFO stats
INFO replication
SLOWLOG GET 20
LATENCY DOCTOR
```

生产中避免直接运行 `KEYS *` 扫描完整业务空间。使用 `SCAN` 分批遍历，但也要评估遍历负载。

---

## 4. 缓存雪崩、击穿、穿透

### 4.1 区别表

| 问题 | 本质 | 典型现象 | 主要方案 |
| --- | --- | --- | --- |
| **雪崩（Avalanche）** | 大量 Key 集中过期或缓存集群不可用 | 大面积 Cache Miss，数据库流量暴涨 | TTL 抖动、限流、降级、多级缓存、高可用 |
| **击穿（Breakdown / Stampede）** | 某个热点 Key 失效，众多请求同时回源 | 单 Key 在数据库形成热点 | Singleflight、互斥重建、逻辑过期、预刷新 |
| **穿透（Penetration）** | 请求的数据根本不存在 | Redis 和数据库都 Miss，反复无效查询 | 参数校验、空值缓存、Bloom Filter、限流 |

### 4.2 缓存雪崩

```mermaid
flowchart TD
    A[大量 Key 同时过期 / Redis 故障] --> B[大批请求缓存未命中]
    B --> C[请求集中回源 MySQL]
    C --> D[连接池耗尽 / 查询积压]
    D --> E[服务雪崩]
```

解决策略：

- TTL 增加随机抖动，例如 `3600 + random(0..600)` 秒。
- 核心热点数据提前刷新；避免大批 Key 同一时刻创建和失效。
- MySQL 回源限流、有界线程池、熔断与非核心接口降级。
- 可选本地缓存（Caffeine）缓解 Redis 短暂故障，但要接受其一致性边界。
- Sentinel / Cluster 改善可用性；并不保证所有历史写入不丢失。

```java
int ttlSeconds = 3600 + ThreadLocalRandom.current().nextInt(601);
redisTemplate.opsForValue().set(key, value, Duration.ofSeconds(ttlSeconds));
```

### 4.3 缓存击穿

```mermaid
sequenceDiagram
    participant A as 请求A
    participant B as 请求B
    participant R as Redis
    participant DB as MySQL
    A->>R: GET 热点Key
    B->>R: GET 热点Key
    R-->>A: Miss
    R-->>B: Miss
    A->>DB: 查询旧缓存源
    B->>DB: 再次查询
    DB-->>A: 数据
    DB-->>B: 数据
```

优化：同一个 Key 只允许一个任务重建，其余请求等待、使用有界旧值或快速失败。若使用逻辑过期返回旧数据，应明确其最大可接受陈旧时间，不能用于最终余额、库存校验。

### 4.4 缓存穿透

```redis
SET user:missing:999 '__NULL__' EX 60
```

空值缓存有效，但需设置较短 TTL，且要明确区分“缓存没有 Key”和“缓存了不存在的结果”。

Bloom Filter 特征：**判断为不存在通常可以排除；判断为存在只表示可能存在**（仍需继续校验）。过滤器维护不当、增删不一致会影响判断正确性。

---

## 5. Redis 与 MySQL 缓存一致性

### 5.1 必须先定义一致性目标

- **强一致 / 线性化要求**：关键资源的修改不能依据过期缓存作最终决策。通常依赖权威数据库事务、约束与 CAS，或具备相应语义的协调服务。
- **最终一致**：允许短暂不一致，保证异常后最终收敛。
- **有界陈旧**：允许在明确时间窗口内使用旧数据。

> 设置 TTL 并不等于建立强一致性；Outbox/CDC 也通常只能提供可恢复的最终一致性。

### 5.2 Cache Aside 模式（常见推荐）

**读路径**：

```mermaid
flowchart TD
    A[查询请求] --> B{Redis 命中?}
    B -- 是 --> C[返回缓存]
    B -- 否 --> D[查询 MySQL]
    D --> E[写入 Redis 带 TTL]
    E --> F[返回数据]
```

**写路径**：

```mermaid
flowchart TD
    A[写请求] --> B[开启 MySQL 事务]
    B --> C[修改业务数据]
    C --> D{事务成功提交?}
    D -- 否 --> E[回滚 / 返回失败]
    D -- 是 --> F[删除对应 Redis Key]
    F --> G{删除成功?}
    G -- 是 --> H[完成]
    G -- 否 --> I[可靠重试 / Outbox / 告警]
```

写数据库后删除缓存，比先更新缓存再写数据库更容易维护。但它不是严格原子的：MySQL 提交与 Redis DEL 是跨系统两次操作。

### 5.3 为什么“先更新数据库，再删除缓存”仍可能有竞态？

```mermaid
sequenceDiagram
    participant A as 读请求A
    participant DB as MySQL
    participant R as Redis
    participant B as 写请求B
    A->>R: GET key → Miss
    A->>DB: SELECT → 读到旧值 v1
    Note over A: 暂停，尚未回填
    B->>DB: UPDATE 为 v2，COMMIT
    B->>R: DEL key
    A->>R: SET key=v1（过期读回填）
    Note over R: Redis=v1，MySQL=v2
```

解决级别：

| 方案 | 能解决什么 | 边界 |
| --- | --- | --- |
| DB 提交后删除缓存 + TTL | 简洁、适用于大多数读缓存 | 删除失败或过期读回填仍可能短暂不一致 |
| 延迟双删 | 降低部分过期读回填概率 | 延迟无法覆盖所有慢查询，不是强一致 |
| Outbox（本地事务事件表） | 避免 DB 写成功但失效任务永久无人处理 | 异步执行，仍存在短暂不一致与重试 |
| Binlog CDC（Debezium/Canal） | 监听多入口修改后的数据库变更 | 需要处理延迟、乱序、消费者恢复 |
| 版本化缓存回填与失效屏障 | 防止旧版本覆盖新版本 | 版本检查必须原子，并防止删除后的旧数据重建 |
| DB 事务 / 约束 / CAS | 保障数据库业务不变量 | 不能自动保护外部不可事务化副作用 |

### 5.4 可靠失效：Transactional Outbox

在 MySQL 同一个事务里记录业务更新和“缓存待失效事件”：

```sql
START TRANSACTION;

UPDATE product
SET price = 200, version = version + 1
WHERE id = 1001;

INSERT INTO outbox_event (event_type, aggregate_id, status)
VALUES ('PRODUCT_CHANGED', 1001, 'PENDING');

COMMIT;
```

后台事件发布器读取事件、执行缓存失效或发布消息，成功后再确认。出现网络异常时允许重试，处理器必须幂等。缓存重建仍需额外防止旧数据回填。

### 5.5 强业务约束应在 MySQL 完成

```sql
UPDATE account
SET balance = balance - 100
WHERE id = 1001 AND balance >= 100;
```

通过 SQL 原子条件更新、事务和影响行数保证扣减条件；不要直接把可能滞后的 Redis 余额用于决定能否扣款。

---

## 6. Redis 分布式锁的原理、优点与缺点

### 6.1 为什么 JVM 锁不够

`synchronized`、`ReentrantLock` 仅能协调当前 JVM 的线程。多节点 Spring Boot 需要共享的协调层。

### 6.2 正确的基础加锁

```redis
SET lock:order:1001 6e03f4e9-unique-owner NX PX 30000
```

| 参数 | 含义 |
| --- | --- |
| `lock:order:1001` | 资源名 |
| 唯一随机值 | 区分本次锁持有者（Owner Token） |
| `NX` | 仅在不存在时写入 |
| `PX 30000` | 锁租约 30 秒 |

**不要**先 `SETNX` 后 `EXPIRE`：两个命令之间宕机可能留下永久锁。

### 6.3 安全解锁必须验证 Owner Token

错误做法：直接 `DEL lock:order:1001`。旧线程恢复后可能删除新线程已经获取的锁。

```lua
-- KEYS[1]：锁 Key
-- ARGV[1]：本次加锁的 Owner Token
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

这个脚本保障“比较 Owner Token + 删除”不可被其他普通命令插入，**但没有解决 Redis 故障后数据复制丢失**。

### 6.4 Watchdog（看门狗）解决什么问题

业务耗时超过锁 TTL，会导致锁自动过期。Redisson Watchdog 可在锁仍归当前持有者时续约，降低正常任务因时间过长导致提前失锁的风险。

```mermaid
flowchart TD
    A[获取锁成功] --> B[业务处理中]
    B --> C{锁仍属于当前持有者?}
    C -- 是 --> D[看门狗续约 TTL]
    D --> B
    C -- 否 --> E[停止继续执行受保护操作]
    B --> F[业务完成]
    F --> G[校验 Owner Token 并释放]
```

Watchdog **无法保证**：长 GC、进程冻结、网络分区、Redis 主从切换，以及旧线程在锁失效后继续写入资源时的正确性。

### 6.5 Redis 分布式锁的优缺点

| 优点 | 缺点 |
| --- | --- |
| 锁操作低延迟，容易跨 JVM 协调 | 依赖 Redis 连通性、复制和故障恢复 |
| `SET NX PX` 原子创建租约 | 租约过期后旧业务逻辑可能仍在执行 |
| Lua 易于实现条件解锁、条件续约 | 锁本身不保护外部数据库、文件、HTTP 等资源 |
| Redisson 封装成熟、支持 Watchdog | Redis 异步复制主从切换可能丢锁 |
| 适合普通互斥、减少冲突 | 高安全业务还需 Fencing / CAS / 事务 |

### 6.6 组件职责不要混淆

| 组件/机制 | 作用 | **不能单独解决** |
| --- | --- | --- |
| `SET NX PX` | 获取有限期互斥租约 | 旧持有者执行超时后的副作用 |
| Owner Token + Lua | 防止误删其他人的锁 | 主从切换丢锁 |
| Watchdog | 自动续约 | 进程冻结、失联后旧线程继续执行 |
| Sentinel / Cluster | Redis 故障恢复与服务可用性 | 异步复制数据丢失 |
| `WAIT` | 等待指定副本确认写入复制偏移量 | 严格持久性与线性化 |
| `WAITAOF`（Redis 7.2+） | 等待本地/副本 AOF fsync 确认 | 共识式强一致和端到端业务正确性 |
| Redlock | 跨独立节点多数派获取租约 | 对所有网络与时钟故障提供绝对保证 |
| **Fencing Token + 资源端校验** | 拒绝旧持有者的过期写入 | 未经校验的外部副作用 |

---

## 7. Redis 故障后如何确保锁安全：Fencing Token

### 7.1 为什么 Redis 主从切换可能产生两个锁持有者？

Redis 的复制通常是异步的：

```mermaid
sequenceDiagram
    participant A as 业务实例A
    participant M as Redis Master
    participant S as Redis Replica
    participant B as 业务实例B
    A->>M: SET lock NX PX
    M-->>A: OK
    Note over M,S: 锁记录尚未复制到 Replica
    Note over M: Master 故障
    Note over S: Replica 晋升 Master
    B->>S: SET 同一个 lock NX PX
    S-->>B: OK
    Note over A,B: A 和 B 都可能认为自己持锁
```

即使使用 Sentinel、Cluster、Watchdog 或普通 Lua 解锁，也不能独立消除这种竞态。

### 7.2 Fencing Token 的核心思想

每次资源接管，从**权威、持久、单调递增**的数据源获取新的令牌。受保护资源只接受当前有效令牌的操作。假定：

- A 的 Token 是 101；A 发生长时间 GC 暂停。
- A 的 Redis 锁过期；B 获得锁，并在 MySQL 中把当前有效 Token 更新为 102。
- A 恢复，携带 101 修改资源；数据库发现当前 Token 是 102，拒绝写入。

**核心不在于数字大，而在于接管和写入校验在同一权威资源内被正确串行化。**

```mermaid
sequenceDiagram
    participant A as Worker A / Token 101
    participant R as Redis
    participant B as Worker B / Token 102
    participant DB as MySQL Fence + 业务表
    A->>R: 获取锁
    R-->>A: OK
    A->>DB: 接管资源，Token=101
    Note over A: JVM 长时间暂停
    Note over R: 锁过期或故障切换
    B->>R: 获取同名锁
    R-->>B: OK
    B->>DB: 接管资源，Token=102，COMMIT
    B->>DB: 携 Token=102 写业务
    DB-->>B: 允许
    A->>DB: 携 Token=101 写业务
    DB-->>A: 拒绝：过期持有者
```

### 7.3 MySQL 数据模型：生成和激活在同一事务内

为了降低实现复杂性，建议把 `fence_token` 的分配和“当前活动所有者”记录在**同一个 MySQL 行事务**中。以下 SQL 为示意，需在服务层校验影响行数并处理异常。

```sql
CREATE TABLE resource_fence (
    resource_key VARCHAR(128) PRIMARY KEY,
    fence_token BIGINT NOT NULL DEFAULT 0,
    owner_id VARCHAR(128) NULL,
    lease_until DATETIME(3) NULL,
    updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
) ENGINE=InnoDB;

-- 示例：预先插入资源记录
INSERT INTO resource_fence(resource_key)
VALUES ('order:1001');
```

**接管流程**：

1. Redis `SET NX PX` 成功取得*临时协调资格*；
2. 在 MySQL 中开启事务，对同一个 `resource_fence` 行加排他锁；
3. 用 `fence_token = fence_token + 1` 分配新令牌，并记录 `owner_id`、`lease_until`；
4. 读取新的令牌和有效期，提交成功后才认定接管成功；
5. 业务写入带令牌校验；Redis 锁仅用于减少接管争用。

```sql
START TRANSACTION;

SELECT fence_token
FROM resource_fence
WHERE resource_key = 'order:1001'
FOR UPDATE;

UPDATE resource_fence
SET fence_token = fence_token + 1,
    owner_id = 'worker-B',
    lease_until = DATE_ADD(NOW(3), INTERVAL 30 SECOND),
    updated_at = NOW(3)
WHERE resource_key = 'order:1001';

SELECT fence_token, owner_id, lease_until
FROM resource_fence
WHERE resource_key = 'order:1001';

COMMIT;
```

> **重要**：`SELECT ... FOR UPDATE`、`UPDATE`、读取新 Token 和 `COMMIT` 必须处于**同一个 MySQL 连接和事务**中。必须确认查询和更新成功，事务未提交不得对外宣称已拥有 Token。生产实现还需要处理资源初次创建、Token 溢出、提交结果未知和 MySQL 故障切换。

### 7.4 每个关键数据库写入必须带资源端校验

```sql
START TRANSACTION;

SELECT fence_token, owner_id, lease_until
FROM resource_fence
WHERE resource_key = 'order:1001'
FOR UPDATE;

-- 应用必须检查：
-- 1) fence_token == 本次 Worker 持有的 Token
-- 2) owner_id == 当前 Worker ID
-- 3) lease_until > 数据库当前时间（如使用租约语义）
-- 任一不满足：ROLLBACK，禁止继续修改

UPDATE orders
SET status = 'PROCESSING'
WHERE id = 1001 AND status = 'PENDING';

-- 检查影响行数等业务约束
COMMIT;
```

**为什么先锁住 Fence 行？** 因为这样 B 的接管事务和 A 的业务写事务会按同一个资源行串行化：一方持锁时另一方不能绕开令牌校验完成写入，直到当前事务结束。

**若使用 30 秒数据库租约**，Worker 可以在数据库中通过条件更新续租；每次操作都检查数据库时间 `NOW(3)` 和到期时间。没有检查 `lease_until` 的系统仅能保证“新持有者已经接管之后，旧令牌被拒绝”，不保证“旧租约单独过期后立即禁止旧 Worker 写”。

### 7.5 特别重要的四个安全边界

1. **Redis Lock 和 MySQL Fence 的更新不是一个原子事务**：Redis 成功但 MySQL 接管失败时，业务不得执行；尽力释放 Redis 锁并允许 TTL 兜底。
2. **“生成 Token”不等于“使用 Token”**：所有关键写路径必须强制校验，不得存在绕过校验的管理员后台、异步 Worker 或补偿流程。
3. **只校验 MySQL 无法保护外部文件、对象存储、HTTP API**：实际资源端必须能拒绝旧 Token，或者将副作用纳入具备幂等/事务外盒的受控协议。
4. **MySQL 故障切换也要保证已提交的令牌单调性**：若 MySQL 自身发生异步主从丢失已提交事务，Fence 同样可能回退；强安全性依赖权威存储的持久一致性假设。

### 7.6 哪些场景需要 Fencing Token？

| 场景 | 建议 |
| --- | --- |
| 普通缓存重建，只是浪费 CPU | 通常可不使用，Singleflight 或普通锁足够 |
| 非关键、可幂等的定时任务 | Redis 锁 + 幂等/状态 CAS 往往够用 |
| 订单、账务、库存核心状态 | 应以 DB 事务/条件更新为安全基础，必要时加 Fence |
| 多 Worker 共享任务所有权、故障接管 | 强烈建议：租约 + Fence + 状态机 |
| 外部文件写入、共享存储 | 仅 MySQL Fence 不够，外部资源必须被有效保护 |

**一句话**：**Redis 锁处理正常争用，Owner Token + Lua 防误解锁，Watchdog 降低续约失败，Fencing Token 防旧持有者越权；数据库事务保护真正的数据不变量。**

---

## 8. Redis 延时队列：ZSet、Stream 与 MySQL

> **本章先懂**：ZSet 解决「什么时候执行」，Stream 解决「谁在处理、哪些还没 ACK」，MySQL 解决「任务真实状态是什么、故障后如何恢复」。三者组合仍然通常只有至少一次语义，所以还必须补幂等、失败隔离、人工处置和业务对账。

### 8.1 ZSet 为什么适合延时队列

ZSet 的 Score 存储**到期时间戳**，Member 存储**稳定的任务 ID**。

```redis
ZADD delay:{bucket-0}:schedule 1893456000000 task:1001
ZADD delay:{bucket-0}:schedule 1893456060000 task:1002
ZRANGE delay:{bucket-0}:schedule -inf 1893456060000 BYSCORE LIMIT 0 100
```

**不能只做 `ZRANGE` + 单独处理**：多个调度器可能拿到同一个任务，重复执行。

### 8.2 方案对比

| 方案 | 优点 | 缺点与适用场景 |
| --- | --- | --- |
| ZSet + 轮询 | 简单、延迟控制直观 | 需自己实现分发原子性、重试、恢复 |
| ZSet + Lua + Stream | 原子转移、消费者组、Pending 恢复 | Redis 故障丢消息仍需权威任务源；有重复投递 |
| 仅 Redis 过期通知 | 开发成本低 | Pub/Sub 事件可能丢失，过期触发不精确；不用于关键任务 |
| MySQL 定时表 + Worker | 事务、持久性和恢复路径清晰 | 扫描与索引维护需优化 |
| 专用消息中间件延时消息 | 更完整的消息治理 | 运维成本与具体语义取决于产品 |

**推荐高可靠方案**：MySQL `delayed_task` 是权威任务记录；ZSet 是待执行索引；到期任务由调度器批量转移到 Stream；Worker 幂等处理并 ACK；数据库巡检负责恢复漏投任务。

```mermaid
flowchart TD
    A[业务创建延时任务] --> B[(MySQL delayed_task: PENDING)]
    B --> C[可靠投递器 / Outbox]
    C --> D[Redis ZSet: 到期索引]
    D --> E[Scheduler: Lua 原子转移]
    E --> F[Redis Stream: Ready 队列]
    F --> G[Worker 消费者组]
    G --> H{MySQL CAS / Fence 获得执行资格?}
    H -- 否 --> I[确认已完成或交由恢复逻辑]
    H -- 是 --> J[执行幂等业务]
    J --> K[(MySQL: DONE)]
    K --> L[XACK Stream]
    G -. 宕机 / 没有 ACK .-> M[XPENDING / XAUTOCLAIM]
    M --> G
    B -. 扫描逾期任务 / 故障补偿 .-> C
```

### 8.3 调度器 Lua 示例

**使用 Hash Tag 保证两个 Key 同属于 Redis Cluster 的一个 Slot**：

- `delay:{bucket-0}:schedule`
- `delay:{bucket-0}:ready`

```lua
-- KEYS[1] = ZSet 调度索引
-- KEYS[2] = Stream 待消费队列
-- ARGV[1] = 当前毫秒时间戳
-- ARGV[2] = 每批最大任务数（例如 100）
local items = redis.call(
    'ZRANGE', KEYS[1], '-inf', ARGV[1],
    'BYSCORE', 'LIMIT', 0, tonumber(ARGV[2])
)

for _, id in ipairs(items) do
    redis.call('XADD', KEYS[2], '*', 'taskId', id)
    redis.call('ZREM', KEYS[1], id)
end
return #items
```

该脚本的操作在其他正常命令看来是原子的，但**Redis Lua 执行失败不自动回滚已经执行的命令**。因此要保证脚本参数、键类型、内存容量等前置条件正确，并依靠业务幂等和 MySQL 重建消除异常影响。

### 8.4 Stream 消费、ACK 与认领

```redis
XGROUP CREATE delay:{bucket-0}:ready workers 0 MKSTREAM

XREADGROUP GROUP workers worker-A COUNT 10 BLOCK 2000 STREAMS delay:{bucket-0}:ready >
XACK delay:{bucket-0}:ready workers 1893456000000-0
XPENDING delay:{bucket-0}:ready workers
XAUTOCLAIM delay:{bucket-0}:ready workers worker-B 60000 0-0 COUNT 100
```

`XAUTOCLAIM` 从 Redis 6.2 开始支持。应结合 PEL 扫描游标反复执行恢复任务，并监控 Pending 长度、最久未 ACK 时长和重试次数。

必须区分三个事实：

- `XACK` 表示从消费者组的 PEL 中移除该投递记录，**不等于删除 Stream 条目，也不等于外部业务已经一致**；业务成功后才应 ACK。Stream 条目清理由 `XDEL`、`XTRIM` 或保留策略另行负责。
- `XAUTOCLAIM` 只转移 Pending 消息的所有权，**不会杀死仍在执行的旧 Worker**。接管后必须依赖 MySQL 租约、`execution_epoch` 或 Fence，阻止旧 Worker 覆盖新结果。
- PEL 的投递次数可以辅助诊断，但业务重试上限最好由权威任务状态持久化维护；不要把一次认领、一次重试和一次业务副作用简单画等号。

### 8.5 MySQL 任务表与幂等领取

```sql
CREATE TABLE delayed_task (
    id BIGINT PRIMARY KEY,
    task_type VARCHAR(64) NOT NULL,
    execute_at DATETIME(3) NOT NULL,
    status VARCHAR(20) NOT NULL,
    retry_count INT NOT NULL DEFAULT 0,
    worker_id VARCHAR(128) NULL,
    lease_until DATETIME(3) NULL,
    execution_epoch BIGINT NOT NULL DEFAULT 0,
    updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_schedule(status, execute_at),
    INDEX idx_recovery(status, lease_until)
) ENGINE=InnoDB;
```

示例领取（仅允许从 `PENDING` 转入 `RUNNING`）：

```sql
UPDATE delayed_task
SET status = 'RUNNING',
    worker_id = 'worker-A',
    execution_epoch = execution_epoch + 1,
    lease_until = DATE_ADD(NOW(3), INTERVAL 60 SECOND),
    updated_at = NOW(3)
WHERE id = 1001
  AND status = 'PENDING'
  AND execute_at <= NOW(3);
```

检查影响行数必须为 1 才能认为领取成功。恢复 `RUNNING` 超时任务时，应使用带条件的接管 SQL，递增 `execution_epoch`。完成任务时必须验证当前 epoch 和 owner，避免旧 Worker 在新 Worker 接管后把任务误标为完成。

**真正的可靠性语义**：

- **至少一次投递（At-Least-Once）**通常可通过重试和恢复实现；
- **可能重复执行**是正常故障语义，需靠业务幂等键、唯一约束、状态机或外部接收方幂等接口处理；
- **端到端 Exactly Once** 不能仅凭 Redis Stream 和 `XACK` 保证。

### 8.6 延时队列的五个关键故障场景

| 故障点 | 后果 | 恢复策略 |
| --- | --- | --- |
| 创建 DB 成功，ZSet 投递失败 | Redis 缺少任务 | Outbox / MySQL 定期扫描补投 |
| ZSet→Stream 转移异常 | 可能留下部分处理状态 | 幂等任务 ID + MySQL 补偿，审计异常 |
| Worker 执行业务成功，ACK 失败 | 消息重新投递 | DB DONE 状态检查，幂等 ACK |
| Worker 执行中宕机 | 任务停留 RUNNING / Pending | 到期租约接管，`XAUTOCLAIM`，递增 epoch |
| Redis 宕机或故障切换丢数据 | Redis 队列索引不完整 | 以 MySQL 为权威重建到期任务 |

**不要把普通 Redis TTL Keyspace Notification 当成关键业务可靠延时队列**：其基于 Pub/Sub，监听者断线可能丢事件，TTL 到期也不代表即时精确触发。

<a id="stream-failure-model"></a>

### 8.7 Streams 的 PEL、重试与失败隔离不是一回事

Redis **没有 RabbitMQ 式内置 DLX/DLQ**：不会因为消费失败或达到某个统一投递次数，就自动把消息路由到死信交换机。`XREADGROUP`、PEL、`XACK` 和 `XAUTOCLAIM` 只提供构建可靠消费的基础，重试与死信必须由应用明确实现。

| 状态/机制 | 真正含义 | 不能误判为 |
| --- | --- | --- |
| Ready（逻辑待消费状态） | 对某个消费者组而言尚未通过 `>` 分配的新消息；Stream 本身仍保存已读历史 | 不能用 `XLEN` 直接计算待处理任务数，也不能代表全部未完成业务 |
| PEL / Pending | 已投递给组内消费者但尚未 `XACK` 的记录 | 死信；Pending 也可能只是处理较慢 |
| `XAUTOCLAIM` | 把满足 Idle 条件的 Pending 消息转交给新消费者 | 自动重试上限、旧 Worker 停止或业务补偿 |
| 延迟重试 | 临时故障后，在持久化重试记录可恢复的前提下再次投递 | 无限 `XREADGROUP` 热循环 |
| 失败 Stream / DEAD 状态 | 应用隔离永久失败或重试耗尽的消息，并保留证据 | Redis 自动提供且绝对可靠的 DLQ |
| MySQL `DONE` + 业务对账 | 权威业务结果及全局不变量得到验证 | 单凭 `XACK` 得到的消费完成假象 |

**图 2｜Stream 从 Pending 到人工处置的完整状态流**

```mermaid
flowchart TD
    A[("MySQL PENDING + Outbox")] --> B[("ZSet 到期索引")]
    B --> C["Scheduler"]
    C --> D[("Stream Ready")]
    D --> E["XREADGROUP"]
    E --> F[("PEL：已投递未 ACK")]
    F --> G{"Worker 校验租约、epoch 和幂等"}
    G -->|业务成功| H[("MySQL DONE")]
    H --> I["XACK：移出 PEL"]
    G -->|临时失败且未超限| J["持久化下次重试时间"]
    J --> K["确认重试可恢复后 XACK 原投递"]
    K --> B
    G -->|永久失败或重试耗尽| L[("MySQL DEAD + 失败证据")]
    L --> M[("独立失败 Stream")]
    M --> N["确认失败记录可恢复后 XACK 原投递"]
    F -->|宕机或 Idle 超时| O["XPENDING / XAUTOCLAIM"]
    O --> G
    A -.->|扫描漏投和卡死任务| B
    N --> P["告警 + 处置单"]
    P --> Q{"人工审批"}
    Q -->|修复后重放| R["MySQL DEAD 转 PENDING + Outbox"]
    R --> B
    Q -->|补偿或批准关闭| S["审计 + 业务对账"]
    R --> S
```

为什么重试转移和死信转移都要先持久化、再 ACK 原投递？因为「写新记录」与「确认旧投递」之间存在进程崩溃窗口。先 ACK 可能丢任务；先写新记录则可能重复，但稳定 `taskId/eventId` 和幂等可以吸收重复。**在至少一次与可能丢失之间，关键业务通常选择可去重的重复。**

进入失败隔离前先做异常分类：

| 失败类型 | 默认策略 | 何时需要人工处置 |
| --- | --- | --- |
| 网络瞬断、下游超时、HTTP 5xx | 指数退避加抖动、有界重试；外部写结果未知时先按幂等键查询 | 超过次数/时限仍失败，或无法确认外部是否已成功 |
| 参数非法、Schema 不兼容、反序列化失败 | 不做无意义重试，隔离毒消息 | 修复消费者兼容性或审批修数据后，再灰度重放 |
| 权限、拓扑、消费者组配置错误 | 先修配置，避免全量任务反复失败 | 配置恢复后评估影响批次并受控重放 |
| 唯一键冲突、重复投递 | 核对事件 ID、内容哈希、MySQL 状态和 execution_epoch | 同 ID 不同内容、状态冲突或已有部分副作用时禁止直接重放 |
| 业务已过期、旧版本事件 | 按状态机和版本规则跳过或补偿 | 是否关闭、补偿或补拉快照无法由技术规则单独决定时 |

<a id="redis-dead-letter"></a>

### 8.8 Redis 类死信队列怎么落地

#### 存储方案选择

| 方案 | 能做什么 | 主要边界与建议 |
| --- | --- | --- |
| MySQL `DEAD/FAILED` + 失败记录表 | 保存权威状态、失败原因、处置单和对账依据 | **关键业务首选**；Redis 只保存待执行索引或通知副本 |
| 独立 Redis Stream，如 `delay:{bucket-0}:dead` | 按 Stream ID 留痕、范围查询、由运维工具读取 | 需自行实现保留、权限、重试元数据和恢复，不能称为 Broker 原生 DLQ |
| List + `BLMOVE` 转 processing/dead 列表 | 简单任务可构建待处理与失败列表 | 没有 Stream 消费者组和 PEL 语义，认领、重试和审计都要另做 |
| Pub/Sub、Keyspace Notification | 发送即时通知 | 没有可恢复 Pending 历史，不适合作为关键任务的可靠死信基础 |

失败记录至少应包含：`taskId/eventId`、原 Stream ID、消费者组、事件类型与 Schema 版本、业务主键、异常类别与摘要、累计重试次数、首次/最近失败时间、Trace ID、内容哈希和处置状态。敏感正文优先留在受控业务存储，失败 Stream 只传任务 ID 与诊断元数据，避免复制隐私数据。

#### 原消息如何安全转入失败 Stream

```redis
XADD delay:{bucket-0}:dead * taskId task:1001 originalStreamId 1710000000000-0 errorType SCHEMA_INVALID attempts 5 traceId trace-abc
XACK delay:{bucket-0}:ready workers 1710000000000-0
```

这两条命令展示顺序，不代表跨故障的 Exactly Once：

1. 先把 MySQL 任务置为 `DEAD` 并记录失败证据，关键业务通过本地事务写 Outbox。
2. 发布失败 Stream 副本并确认 `XADD` 成功，然后才 `XACK` 原 Ready 投递。
3. 两步之间宕机会造成失败副本重复；以 `taskId + originalStreamId` 或处置记录唯一键去重，不能换成新事件 ID 逃避去重。
4. 如果失败 Stream 写满、Redis 故障或结果未知，**不得直接 ACK 原消息**；应限流、扩容或切换到 MySQL 失败记录恢复路径。

需要 Lua 同时操作 Ready 与 Dead Stream 时，Redis Cluster 中必须用相同 Hash Tag 保证同 Slot；Lua 只能提供正常执行时的原子命令序列，仍不提供异常回滚、复制强一致或业务事务。不能把脚本原子性宣传成死信绝不重复、绝不丢失。

#### 重放、补偿与关闭的边界

| 动作 | 前置条件 | 正确做法 |
| --- | --- | --- |
| 重放原任务 | 根因已修复，任务仍有效，消费者兼容且幂等 | 保持原 `taskId/eventId`，新增 `replayId/replayAttempt`；MySQL 在同一事务执行 `DEAD → PENDING` 并写 Outbox，再受控发布 |
| 业务补偿 | 原任务不应再执行、部分副作用已成功或已过期 | 创建新的补偿命令 ID 并关联原任务，例如退款而非重放扣款；记录审批与业务依据 |
| 仅修数据后关闭 | 已通过受控变更将业务修到正确终态 | 数据修复与消息处置分别审计，保存修复前后值和对账证据 |
| 确认无需处理 | 已证明重复完成、被新版本取代或业务明确失效 | 不能为了清空队列直接 `XACK/XDEL`；高风险和批量操作需业务复核并留痕 |

Redis-only 场景若没有外部权威状态，即使增加 Redis 幂等键和处置台账，它们仍可能随同一次 Redis 故障一起丢失。必须明确接受这种 RPO，或把幂等记录与处置台账放入独立持久存储，不能声称具备与 MySQL 权威任务方案相同的恢复能力。重放后生成新的 Stream ID 是正常的，稳定的是业务事件 ID，不是原投递 ID。

### 8.9 人工处置 SOP 与生产治理

| 步骤 | 操作 | 完成标准 |
| --- | --- | --- |
| 1. 发现与止血 | 监控失败 Stream 增速、MySQL DEAD 数和最老未处置年龄；暂停无控制自动重放，必要时限制生产或重试流量 | 有 Owner、严重级别、影响范围和临时控制措施 |
| 2. 建单留证 | 按共同异常签名聚合，保存任务 ID、原 Stream ID、PEL/重试信息、版本、Trace 和内容哈希 | 每个任务或批次可追踪，敏感数据已脱敏 |
| 3. 核对业务状态 | 查询 MySQL 当前状态、execution_epoch、外部接口结果，判断是否部分成功或已过期 | 不是只看异常栈就决定全部重发 |
| 4. 修复并验证根因 | 修代码、Schema、权限、下游或 Redis 拓扑；用原样本验证兼容性和幂等 | 测试与变更记录齐全，未修根因不批量重放 |
| 5. 审批与灰度 | 选择重放、补偿或关闭；先 1 条，再小批次限速。资金、库存、批量和丢弃至少双人复核 | 操作人、审批人、批次、速率、工具版本可审计 |
| 6. 观察与对账 | 同时观察 Outbox、Stream、PEL、MySQL 终态和上下游不变量；失败率异常立即暂停 | 每个任务有明确业务结果，对账差异归零 |
| 7. 关闭与复盘 | 处置单标记 `VERIFIED/CLOSED` 后再按保留策略清理证据 | 不是 Dead Stream 清空就结束；根因改进已进入代码、监控或 Runbook |

生产治理还要落实：

- **失败队列容量独立预算**：不要对失败 Stream 配置会静默吞掉证据的激进 `MAXLEN` 或短 TTL；`noeviction` 下写失败必须告警，且不能忽略 `XADD` 错误。
- **权限分离**：读取、导出、重放、补偿和删除分别授权，批量工具设置上限、速率、时间窗和二次确认。
- **处置状态独立于消息**：使用 `NEW → TRIAGED → ROOT_CAUSE_FIXED → REPLAYING/COMPENSATING → VERIFIED → CLOSED` 台账，避免服务重启后重复执行整批操作。
- **告警看年龄而非只看数量**：关键业务即使只有一条 DEAD 也可能需要立即处理；普通任务则按 SLO、增速和最老年龄分级。
- **恢复必须对账**：`XACK` 只结束组内投递，Dead Stream 清空只表示证据被清理，都不证明订单、库存或权益已恢复。

<a id="redis-replay-bookkeeping"></a>

### 8.10 人工重放的安全时序与处置台账

**图 3｜失败隔离写入与原 PEL ACK 的顺序窗口**

```mermaid
flowchart LR
    W["Worker / 失败处理器"] -->|1. MySQL DEAD 加失败证据| DB[("Case DB")]
    DB -->|2. XADD 失败 Stream 副本| S[("Redis failure Stream")]
    S -->|3. XADD 成功返回| W
    W -->|4. XACK 原 Ready 投递| R[("Ready Stream PEL")]
    S -.->|宕机在第 2 与第 4 步之间| D["重复死信副本按 taskId 去重"]
    R -.->|若先 XACK 再保存失败| L["原始任务可能丢失"]
```

先保存可恢复失败证据，再 ACK 原 PEL 投递，是 Redis 失败隔离的核心顺序。Redis 没有事务能同时保证「业务状态、失败 Stream、原 PEL ACK」三者原子完成，所以必须接受可能重复，并通过稳定 `taskId/eventId`、唯一约束和对账消除重复。

**图 4｜人工重放从 DEAD 到 VERIFIED**

```mermaid
sequenceDiagram
    autonumber
    participant O as Operator
    participant DB as Case DB
    participant T as Replay Tool
    participant R as Ready Stream
    participant C as Consumer
    participant B as Business DB
    O->>DB: 审批 caseId 与 expectedVersion
    T->>DB: CAS DEAD 到 PENDING 并创建 replay attempt
    T->>R: XADD 副本并保持 taskId 不变
    alt XADD 失败或结果未知
        T->>DB: FAILED 或 UNKNOWN，不清理原失败证据
    else XADD 成功且已记录 replayId
        T->>DB: PUBLISHED
        R->>C: 投递新 Stream ID 相同 taskId
        C->>B: 幂等校验与业务事务提交
        B-->>C: 标记 DONE
        C-->>R: XACK
        T->>DB: 对账通过后标记 VERIFIED
        O->>DB: 审计完成后 CLOSED
    end
```

| 状态 | 真正含义 | 常见误用 |
| --- | --- | --- |
| `PUBLISHING` | 已领取重放，正在发布或结果未知 | 不应视为已经恢复，也不应并发创建多个 attempt |
| `PUBLISHED` | 重放副本已写入 Ready Stream 并记录 `replayId` | 不等于消费者成功，更不等于业务一致 |
| `VERIFIED` | 目标业务、上下游和处置记录已对账通过 | 不能用 `XACK` 或 Ready Stream 变短替代 |
| `CLOSED` | 证据保留策略已满足，审计关闭 | 不能为了清空失败 Stream 直接 `XDEL` |

失败窗口的恢复原则：

- `XADD` 结果未知时，按可能成功处理，保持同一 `taskId/eventId` 和同一 `replayId`，不要换新 ID 逃避去重。
- 已记录 `PUBLISHED` 但工具崩溃，恢复时不得再次发布同一 attempt；应补确认失败证据状态并进入业务对账。
- 两个操作员同时处理同一任务时，`DEAD → PENDING` 的条件更新必须只有一方影响行数为 1，另一方应停止。
- Redis-only 场景如果没有 MySQL 台账，仍可能随同一次 Redis 故障丢失处置记录；必须明确接受该 RPO，或把台账放入独立持久存储。

```sql
CREATE TABLE dead_letter_case (
  case_id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  consumer_name VARCHAR(80) NOT NULL,
  consumer_group VARCHAR(80) NOT NULL,
  task_id VARCHAR(100) NOT NULL,
  event_id VARCHAR(100) NOT NULL,
  business_key VARCHAR(100) DEFAULT NULL,
  event_type VARCHAR(100) DEFAULT NULL,
  schema_version VARCHAR(32) DEFAULT NULL,
  original_stream VARCHAR(200) NOT NULL,
  original_stream_id VARCHAR(100) NOT NULL,
  ready_stream VARCHAR(200) NOT NULL,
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
  UNIQUE KEY uk_dlq_task(consumer_name, task_id),
  KEY idx_dlq_case_state_time(state, updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE dead_letter_replay (
  replay_id VARCHAR(64) NOT NULL PRIMARY KEY,
  case_id BIGINT NOT NULL,
  replay_attempt INT NOT NULL,
  target_stream VARCHAR(200) NOT NULL,
  task_id VARCHAR(100) NOT NULL,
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

`evidence_uri` 应指向受控证据存储，台账不默认复制完整敏感消息体；`payload_hash` 用于发现同 ID 不同内容。若业务只使用 Redis 失败 Stream 而无上述台账，至少要明确它只是运维视图，不能证明重放安全、重复可控或业务已恢复。

---

## 9. Redis 高可用与持久化

### 9.1 Sentinel 与 Cluster 的区别

| 架构 | 主要用途 | 数据分布 | 故障安全边界 |
| --- | --- | --- | --- |
| 单实例 | 开发/测试/低风险业务 | 一个数据副本 | 单点故障 |
| 主从 + Sentinel | 主节点故障发现与自动切换 | 主库及副本复制 | 异步复制丢最近写入仍可能发生 |
| Redis Cluster | 多主分片与节点故障恢复 | Key 映射到 16,384 个 Hash Slot | 分片可用性增强，但非强一致数据库 |

Redis Cluster 的“多 Master”指不同 Master 持有**不同的槽位数据**，不是所有 Master 保存同一份数据。跨 Key 操作时须注意 Hash Slot；`{bucket-0}` 这样的标签可使相关 Key 映射到同一 Slot。

### 9.2 一台宿主机部署多个 Redis 节点是否高可用？

**仅具备进程级故障切换能力，不具备物理宿主机故障容灾能力。** 若所有容器运行在一台机器上，宿主机断电、内核故障、磁盘故障或断网会同时影响所有实例。

真实 HA 还需要：独立故障域、跨节点网络、持久化存储、可用的仲裁多数派、容量冗余、监控和故障演练。

### 9.3 RDB / AOF / 复制确认

| 机制 | 作用 | 重要限制 |
| --- | --- | --- |
| RDB | 定期快照，便于全量恢复 | 两次快照之间的数据可能丢失 |
| AOF `everysec` | 以较低开销记录写命令 | 异常时可能丢失近期未刷盘写入 |
| AOF `always` | 更频繁刷盘，降低单机丢数据窗口 | 延迟和吞吐成本显著增加 |
| `WAIT` | 等待复制确认 | 不提供严格共识或完整持久性保证 |
| `WAITAOF` | 等待指定写入 fsync 确认（Redis 7.2+） | 仍不等于强一致共识或业务事务 |

用于任务/协调实例的基础配置示例（应按容量与延迟目标实测）：

```conf
appendonly yes
appendfsync everysec
maxmemory-policy noeviction
```

缓存实例则可根据访问模型评估 `allkeys-lru` 等淘汰策略。**锁与队列不建议复用会主动淘汰关键 Key 的缓存实例**；`noeviction` 会在内存不足时拒绝写入，应用必须正确处理错误，而不能默默忽略。

### 9.4 HA 并不等于强一致

以下情况仍可能发生：

- 主节点确认写入后，尚未复制完成便宕机；新主节点缺少该锁或任务。
- 老 Worker 与新 Worker 因网络分区同时认为自己应继续工作。
- AOF 已配置，但当前命令尚未 fsync，发生异常断电。
- 单机 6 个 Redis 容器全部同时因宿主机故障失效。

对于这些故障，安全的做法是：

1. 锁管理依赖资源端 Fence 校验，不能只信 Redis 内的锁状态。
2. 延时任务由 MySQL 维护权威任务状态，可以重新扫描。
3. 不能取得可靠协调凭据时，对关键写入采用 **Fail Closed（拒绝不安全的修改）**。

---

## 10. 生产落地架构、监控与故障演练

### 10.1 推荐的逻辑分层

```mermaid
flowchart TB
    A[Nginx / 网关] --> B[Spring Boot 多实例]
    B --> C[Redis Cache 集群]
    B --> D[Redis Lock / Coordination]
    B --> E[Redis ZSet + Stream Queue]
    B --> F[(MySQL 8)]
    F --> G[Outbox / CDC]
    G --> C
    G --> E
    E --> H[Scheduler / Worker]
    H --> F
    D -. Fencing Token 校验在 MySQL .-> F
    I[可观测性: Redis / JVM / MySQL] -. 监控 .-> B
    I -. 监控 .-> C
    I -. 监控 .-> E
    I -. 监控 .-> F
```

**资源隔离建议**：

- **缓存 Redis**：优先命中率和读延迟；允许 TTL/淘汰和回源。
- **锁 Redis**：重视低延迟和稳定连接；`noeviction`；真正安全性来自 MySQL Fence。
- **队列 Redis**：重视 AOF、Pending、任务积压和恢复策略；`noeviction`；MySQL 保存任务源。
- **MySQL**：业务事务、资源 Token、任务执行代次、Outbox；它的持久性和主从故障策略也应纳入验收。

### 10.2 监控指标

| 类别 | 推荐指标 |
| --- | --- |
| Redis 性能 | 请求量、命令耗时 P95/P99、慢日志、连接数 |
| 缓存 | 命中率、回源 QPS、热点 Key、TTL 分布、淘汰次数 |
| 内存 | `used_memory`、内存上限、碎片率、拒绝写入次数 |
| 复制/持久化 | 主从延迟、重连次数、AOF/RDB 状态、故障切换时长 |
| 分布式锁 | 加锁成功率、等待时间、持锁时长、续约失败、Fence 拒绝次数 |
| 延时队列 | ZSet 到期积压、Stream 长度、PEL 量、最老 Pending 时间 |
| 失败处置 | DEAD/失败 Stream 增速、最老未处置年龄、转移失败、重放失败率、对账差异 |
| Worker | 重试次数、租约回收、幂等冲突、超时接管、执行时间 |
| MySQL | 事务失败率、行锁等待、慢 SQL、Fence Token 单调性与接管失败 |

### 10.3 故障演练清单

- [ ] 将 10 万个缓存 Key 设置为接近相同 TTL，验证限流与回源保护。
- [ ] 热点 Key 过期时运行并发读，验证只进行有界重建。
- [ ] Redis 删除缓存失败，验证 Outbox 重试最终完成。
- [ ] 锁持有者 A 暂停超过租约，B 接管后 A 恢复，验证 A 的写入被 Fence 拒绝。
- [ ] Redis 主节点在锁成功返回后、复制之前宕机，验证不能绕开 MySQL 资源校验。
- [ ] Worker 修改业务成功但 ACK 前宕机，验证重复消息不会重复产生业务副作用。
- [ ] Worker 执行超时，新的 execution_epoch 接管后，旧 Worker 不能覆盖新状态。
- [ ] Redis 清空队列索引后，从 MySQL 重建未完成任务。
- [ ] 注入永久性非法事件，验证任务在有界重试后进入 DEAD/失败 Stream，而非形成热循环。
- [ ] 在 `XADD dead` 成功、`XACK ready` 前终止 Worker，验证重复失败记录可以按原事件和 Stream ID 去重。
- [ ] 修复根因后先重放一条再小批量执行，验证 taskId 稳定、旧 Worker 被 epoch 拒绝且业务对账通过。
- [ ] 重放发布成功但处置台账标记 `PUBLISHED` 前终止工具，验证恢复后不会重复发布同一 attempt。
- [ ] 两个操作员并发提交同一 `caseId` 的重放，验证只有一次条件更新影响行数为 1。
- [ ] 失败 Stream 写满或 `noeviction` 拒绝写入时，验证原 Ready PEL 不被提前 ACK，系统转入告警和限流恢复。
- [ ] Redis 内存写满触发 `noeviction`，验证应用不把写入失败当成成功，也不会在失败记录未保存时 ACK 原消息。
- [ ] 宿主机故障或网络隔离，验证多机部署的真实恢复能力；单机则记录无法容灾的边界。

---

## 11. 面试与架构评审问答

**Q1：Redis 为什么快？**  
A：内存访问、针对性数据结构、事件循环与 I/O 多路复用、较短命令路径；但慢命令、网络与持久化仍可造成延迟。

**Q2：雪崩、击穿、穿透如何区分？**  
A：大量 Key 同时失效是雪崩；一个热点 Key 失效导致并发回源是击穿；查询不存在的 Key 持续穿过缓存是穿透。

**Q3：为什么更新 DB 后删除 Cache，而不是先删 Cache？**  
A：先删容易被并发读回填旧值；更新 DB 后删较简洁可靠，但仍有极端读回填竞态，因此需要 TTL、可靠失效、版本或 DB 权威校验补足。

**Q4：Lua 保证了什么？**  
A：Redis 正常执行时命令序列不会被其他客户端命令插入；**不意味着异常后自动回滚，也不意味着复制/持久化强一致**。

**Q5：Redisson Watchdog 能防主从切换丢锁吗？**  
A：不能。它主要负责正常业务执行期间续租；Redis 数据复制丢失和旧持有者越权需要其他机制。

**Q6：为什么必须有 Fencing Token？**  
A：不是所有业务都必须有。对于会产生不可接受副作用的共享资源，必须使用 Fence 或等效的资源端条件更新/事务仲裁，拒绝过期持有者。

**Q7：Fencing Token 存在 Redis 里安全吗？**  
A：Redis 异步主从故障切换可能使计数回退。对于高正确性要求，应使用能维持单调持久历史的权威存储，并在资源端校验。

**Q8：有 Fencing Token 就可以不看租约了吗？**  
A：不一定。Fence 主要拒绝“新接管已经生效后”的旧 Token；若要求租约过期即禁止写入，写操作还要验证基于权威时钟的 `lease_until`。

**Q9：Redis Stream 可以实现 Exactly Once 吗？**  
A：端到端通常不能。可靠投递 + ACK 可以实现至少一次消费倾向，重复执行仍需幂等与业务状态机处理。

**Q10：只有一台服务器部署 3 主 3 从是否 HA？**  
A：只能模拟部分进程故障恢复，不具备宿主机级容灾。容器数量不等于独立故障域。

**Q11：Redis Stream 有内置死信队列吗？**  
A：没有 RabbitMQ 式 DLX/DLQ 自动路由。需要应用按异常分类和重试上限，将任务置为权威 DEAD 状态并写入独立失败 Stream 或失败表；先保存可恢复副本再 ACK 原投递，重复由稳定事件 ID 和唯一约束吸收。

**Q12：Pending 很久是否就应该直接移入死信？**  
A：不应该。Pending 可能只是任务耗时长或 Worker 短暂失联。先结合 Idle、业务租约和 execution_epoch 判断是否接管；`XAUTOCLAIM` 只改变所有权，不会停止旧 Worker，永久失败或重试耗尽才进入失败隔离。

**Q13：失败消息如何安全重放？**  
A：先核对当前业务和外部副作用，修复根因并验证幂等，再审批、单条灰度和小批量限速。关键任务在同一 MySQL 事务中执行 DEAD→PENDING 并写 Outbox，重放保持原 taskId/eventId、增加 replayId，最终以业务对账而非 XACK 或失败 Stream 清空验收。

**Q14：`XADD dead` 成功后能否立即 `XACK ready`？**  
A：不能只看 Redis 返回成功。必须先把 MySQL 权威状态置为 DEAD 并保存可恢复失败证据，确认失败副本的 replay/case 记录可恢复，再 ACK 原 PEL。否则在两者之间宕机可能丢失任务；接受重复但用唯一键和稳定 taskId 去重。

**Q15：重放时生成了新的 Stream ID，是否算重复事件？**  
A：Stream 投递 ID 是每次写入的新标识，稳定的应是业务 taskId/eventId 和幂等键。重放生成新 Stream ID 是正常现象；如果新 ID 对应同一 taskId，消费者必须按业务幂等约束识别，不能因为 Stream ID 不同就当成全新业务事件。

---

## 12. 官方参考资料

- [Redis 数据类型](https://redis.io/docs/latest/develop/data-types/)
- [Redis 分布式锁与 Redlock](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
- [XAUTOCLAIM 命令](https://redis.io/docs/latest/commands/xautoclaim/)
- [WAITAOF 命令（Redis 7.2+）](https://redis.io/docs/latest/commands/waitaof/)
- [Redis 延迟与慢命令排查](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
- [Redis 持久化](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)

---

## 总结

**Redis 是高性能数据访问与协调组件，而不是默认强一致事务数据库。**

在 Spring Boot + MySQL 的分布式系统中，最稳妥的组合方式是：

> **Redis Cache** 缓解数据库压力；**Cache Aside + Outbox/CDC** 管理最终一致性；**Redis Lock + Owner Token + Lua** 减少正常并发冲突；**MySQL Fencing Token + 资源端校验** 阻止旧持有者越权；**MySQL 延时任务表 + ZSet + Stream + 幂等 Worker** 提供可恢复的异步调度；**有界重试 + DEAD/失败 Stream + 人工 SOP + 业务对账** 构成异常任务的处置闭环。
