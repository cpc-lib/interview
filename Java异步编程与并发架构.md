# Java 异步编程与并发架构：资深开发者技术笔记

> **适用对象**：具有丰富 Java / Spring Boot 经验的后端开发者、架构师  
> **技术范围**：Java 21+、Spring Boot、JMM、并发执行、响应式编程、网络事件循环、持久化任务与分布式工作流  
> **整理日期**：2026-11-01  
> **阅读原则**：先辨析执行语义，再决定 API；先建立容量和故障模型，再优化吞吐。

---

## 目录

1. [核心认知与概念体系](#一核心认知与概念体系)
2. [JVM 原生线程、线程池与异步编排](#二jvm-原生线程线程池与异步编排)
3. [Spring Boot 异步体系](#三spring-boot-异步体系)
4. [虚拟线程与结构化并发](#四虚拟线程与结构化并发)
5. [响应式编程与协程](#五响应式编程与协程)
6. [网络事件循环、高性能队列与 Actor](#六网络事件循环高性能队列与-actor)
7. [消息驱动与持久化后台作业](#七消息驱动与持久化后台作业)
8. [分布式工作流编排](#八分布式工作流编排)
9. [生产级可靠性、事务和性能治理](#九生产级可靠性事务和性能治理)
10. [企业架构案例](#十企业架构案例)
11. [选型矩阵、排障清单和学习路线](#十一选型矩阵排障清单和学习路线)
12. [官方参考资料](#十二官方参考资料)

---

# 一、核心认知与概念体系

## 1.1 同步、异步、并发、并行、阻塞、非阻塞

这些术语分别属于**调用方式、任务执行关系和线程等待行为**，不可混为一谈。

| 术语 | 精确定义 | 常见实现或示例 |
|---|---|---|
| 同步（Synchronous） | 调用结果通过当前调用控制流返回，调用方通常等待结果 | `User user = repository.findById(id)` |
| 异步（Asynchronous） | 调用发起后通过回调、Future 或消息获知完成结果 | `CompletableFuture`、消息消费者 |
| 并发（Concurrency） | 多个任务在重叠时间区间内推进 | 单核时间片、线程池 |
| 并行（Parallelism） | 多个任务在同一时刻实际使用不同计算资源执行 | 多核 CPU 上的 Fork/Join |
| 阻塞（Blocking） | 执行线程在等待条件满足期间无法继续执行后续代码 | 阻塞 Socket、`Future.get()` |
| 非阻塞（Non-blocking） | 当前操作不能完成时，不要求当前线程持续停留等待 | NIO 事件通知、异步网络客户端 |
| 响应式（Reactive） | 用 Publisher/Subscriber、异步信号和需求传播组织数据处理 | Reactor、RxJava |
| 持久化异步 | 任务状态保存到进程之外，支持重新调度或恢复 | JobRunr、Temporal |

**结论**：异步 ≠ 多线程；多线程 ≠ 并行；异步 ≠ 非阻塞；虚拟线程 ≠ 自动非阻塞；响应式 ≠ 自动提升数据库吞吐。

### 三个服务查询的延迟模型

假设查询用户 100ms、订单 200ms、积分 150ms，三者互不依赖：

- 串行理论耗时：`100 + 200 + 150 = 450ms`。
- 理想并行关键路径：`max(100, 200, 150) = 200ms`。
- 实际耗时还包括排队、连接获取、调度、序列化、结果聚合等开销。

```mermaid
flowchart TD
    A[接收请求] --> B[查询用户 100ms]
    A --> C[查询订单 200ms]
    A --> D[查询积分 150ms]
    B --> E[聚合]
    C --> E
    D --> E
    E --> F[响应]
```

异步提高的是**等待时间重叠**的可能性；若数据库已饱和，进一步并发反而可能提高 P99 延迟。

## 1.2 五个不同维度的架构问题

1. **执行位置**：调用线程、平台线程、虚拟线程、EventLoop、远程 Worker？
2. **协作结构**：Future DAG、响应式流、Actor 消息、BPMN、Workflow？
3. **资源边界**：线程数、连接数、队列、内存、下游配额如何限制？
4. **故障语义**：超时、取消、重试、重复执行、进程重启如何处理？
5. **业务一致性**：数据库事务与外部副作用能否原子提交？如何补偿和幂等？

选型时先回答这五个问题，比从 `@Async`、Reactor 或 Temporal 中直接“挑一个最好用的”更重要。

## 1.3 JMM：可见性、原子性、有序性

### Happens-Before

JMM 的核心是通过 Happens-Before 关系推导线程之间的可见性与顺序保证。重要规则包括：

- **程序次序规则**：同一线程内的执行遵循该线程的程序顺序语义。
- **锁规则**：某个 monitor 的 unlock 先行发生于其后对同一 monitor 的 lock。
- **volatile 规则**：对 volatile 变量的写先行发生于后续对该变量的读。
- **线程规则**：`Thread.start()` 之前的动作先行发生于被启动线程中的动作；`join()` 正常返回时可观察到该线程结束前的动作。
- **传递性**：A happens-before B 且 B happens-before C，则 A happens-before C。
- **Executor / Future**：提交任务前的动作与执行器中的任务动作，以及 `Future.get()` 等相关同步操作，存在相应的内存一致性保证。

**典型错误**：

```java
class Counter {
    volatile int count;
    void increment() { count++; } // 读-改-写不是原子操作
}
```

应使用 `AtomicInteger.incrementAndGet()`、锁或其他符合业务要求的同步方式。

### 安全发布与状态所有权

- 尽量使用不可变 DTO；通过线程安全队列、Future 结果或消息传递共享数据。
- `ConcurrentHashMap` 的单个操作有其线程安全保证，但“检查后写入”等跨操作业务不变量仍需原子方法或事务。
- 线程安全不是“所有变量加 volatile”，而是**规定谁拥有状态、何时修改、如何观察**。

## 1.4 背压与容量

当平均生产速率 `λ` 超过消费速率 `μ`，积压趋势近似为：

\[
Q(t) \approx Q(0) + (\lambda-\mu)t
\]

当 `λ > μ` 长时间成立时，任何有限队列都会被填满。应选择明确的过载策略：

- **Admission control**：入口限流、按租户配额、并发令牌。
- **Bounded queue**：有界队列 + 拒绝策略。
- **Load shedding**：丢弃允许丢弃的低优先级任务。
- **Backpressure**：下游通过消费需求抑制上游生产。
- **Durable buffering**：允许异步完成时转为可靠消息，但消息积压也必须有上限和治理机制。

## 1.5 Little's Law 与真实并发量

稳定系统满足：

\[
L = \lambda W
\]

若系统每秒处理 200 个请求，平均在系统内停留 150ms，则平均在途请求约为 `200 × 0.15 = 30`。

注意 `L` 是**在系统内的平均工作量**，不等于“最佳线程数”。若请求仅在数据库阶段占 20ms，则数据库并发连接的容量估算应使用数据库阶段自己的占用时间。

## 1.6 四种完全不同的超时/取消

| 层次 | 含义 | 典型现象 |
|---|---|---|
| 等待超时 | 调用者停止等待 | Future 已超时，后端任务可能仍在运行 |
| 逻辑取消 | 任务状态转为取消 | 后台任务可能尚未感知 |
| 线程中断 | 通过 `interrupt` 请求协作停止 | 任务可能忽略中断 |
| 资源取消 | 关闭 Socket、取消 SQL、终止远程请求 | 才可能释放底层占用资源 |

生产代码必须说明超时或取消在每一层的具体语义，尤其在调用外部 HTTP、JDBC、GPU 或长作业时。

---

# 二、JVM 原生线程、线程池与异步编排

## 2.1 Thread：平台线程基础

```java
Thread worker = Thread.ofPlatform()
        .name("dedicated-worker")
        .start(() -> processTask());
```

- `start()` 启动线程；直接 `run()` 只是在当前线程调用普通方法。
- Java `Thread.State.RUNNABLE` 可能表示正在 CPU 执行，也可能表示可运行但等待 OS 调度。
- 平台线程涉及原生线程资源、线程栈、上下文切换和调度开销。
- 异常终止可通过 `UncaughtExceptionHandler` 观测，但不能代替业务任务失败处理。

### 线程中断

```java
while (!Thread.currentThread().isInterrupted()) {
    try {
        processOneBatch();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        break;
    }
}
```

本例假设 `processOneBatch()` 声明抛出 `InterruptedException`。中断应当作为**协作式取消协议**，不能依赖强制中止线程。

**适用**：少量长期运行的专用线程；大量业务任务应优先考虑 Executor 或虚拟线程。

## 2.2 ExecutorService 与 ThreadPoolExecutor

核心目标：将任务提交与执行策略解耦。

### execute() 简化决策流程

```mermaid
flowchart TD
    A[execute task] --> B{线程数小于 corePoolSize?}
    B -->|是| C[启动核心工作线程]
    B -->|否| D{工作队列可入队?}
    D -->|是| E[排队]
    D -->|否| F{线程数小于 maximumPoolSize?}
    F -->|是| G[启动非核心线程]
    F -->|否| H[拒绝策略]
    C --> I[执行任务]
    E --> I
    G --> I
```

### 生产示例

```java
ThreadPoolExecutor ioExecutor = new ThreadPoolExecutor(
        8,
        32,
        60L,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(500),
        Thread.ofPlatform().name("io-worker-", 0).factory(),
        new ThreadPoolExecutor.AbortPolicy()
);
```

| 参数 | 作用 | 常见误区 |
|---|---|---|
| `corePoolSize` | 常态核心线程规模 | 不是并发上限 |
| `maximumPoolSize` | 可扩展线程上限 | 无界队列时往往难以生效 |
| `keepAliveTime` | 空闲线程生命周期 | 不影响排队任务执行超时 |
| `workQueue` | 待处理任务缓冲 | 无界队列会把过载转为内存风险 |
| `ThreadFactory` | 线程命名、属性控制 | 不应依赖默认命名排障 |
| `RejectedExecutionHandler` | 饱和处理策略 | 静默丢弃可能违反业务要求 |

### 四种拒绝策略

- `AbortPolicy`：抛出 `RejectedExecutionException`，需要上层转换为合理的失败响应。
- `CallerRunsPolicy`：在调用线程执行任务，可形成简单反压；**不能随意在 EventLoop 或持锁线程使用**。
- `DiscardPolicy`：丢弃任务，可靠业务慎用。
- `DiscardOldestPolicy`：淘汰旧等待任务；可能破坏顺序与业务完整性。

### 线程数估算

CPU 密集型通常从可用 CPU 核心或 CPU 配额起步；阻塞型 I/O 可用初步估算：

\[
N_{threads} \approx N_{CPU} (1 + W/C)
\]

其中 `W` 是等待时间、`C` 是计算时间。它只是启动基线，最后应以连接池、下游速率、P99、内存和真实压测为准。

### 生命周期

- `shutdown()`：拒绝新任务，完成已提交任务。
- `shutdownNow()`：尝试中断执行任务并返回未开始的任务，**不保证全部任务停止**。
- `awaitTermination()`：等待线程池结束，应设置退出时间预算。
- Spring Bean 管理的执行器应设置优雅停机和任务排空策略。

## 2.3 Future 与 CompletableFuture

### 普通 Future 的局限

`Future` 能等待、查询状态、取消，但难以表达复杂任务依赖和组合。

`CompletableFuture` 同时实现 `Future<T>` 与 `CompletionStage<T>`，支持异步阶段构图。

### API 语义矩阵

| API | 语义 | 关键注意事项 |
|---|---|---|
| `runAsync` | 执行无返回任务 | 不传 Executor 通常落入 commonPool |
| `supplyAsync` | 执行有返回任务 | 优先显式提供执行器 |
| `thenApply` | 把结果转换为新值 | 不保证另起一个线程 |
| `thenApplyAsync` | 调度转换阶段 | 指定 Executor 避免争用公共池 |
| `thenCompose` | 串接依赖异步任务 | 消除嵌套 Future |
| `thenCombine` | 合并两个独立结果 | 等待两方完成 |
| `allOf` | 所有任务完成时形成组合完成阶段 | 不返回各任务结果、不会自动停止兄弟任务 |
| `anyOf` | 选择率先完成的 Future 结果 | 其他任务不会自动取消 |
| `handle` | 统一处理成功和失败 | 可以转换结果类型 |
| `exceptionally` | 从异常恢复 | 恢复后下游视为正常完成 |
| `whenComplete` | 观察结果或异常 | 一般不改变正常结果 |
| `orTimeout` | 超时异常完成 | 不保证中断底层动作 |
| `completeOnTimeout` | 超时采用默认值 | 不意味着远端任务已经结束 |

### thenApply / thenCompose

```java
CompletableFuture<String> name = loadUserAsync()
        .thenApply(User::getName);

CompletableFuture<List<Order>> orders = loadUserAsync()
        .thenCompose(user -> loadOrdersAsync(user.getId()));
```

若将第二处写为 `thenApply(user -> loadOrdersAsync(...))`，会得到 `CompletableFuture<CompletableFuture<List<Order>>>`。

### 同步后继阶段的执行位置

`thenApply`、`thenAccept` 等**非 Async** 操作，不保证在提交它们的线程执行；它们可能由完成上游任务的线程执行，也可能由注册后继阶段时发现已完成结果的线程执行。**不能假设它们一定是后台线程**。

### 多路聚合示例

```java
public Dashboard loadDashboard(long userId, Executor ioExecutor) {
    CompletableFuture<User> user = CompletableFuture.supplyAsync(
            () -> userService.find(userId), ioExecutor);
    CompletableFuture<List<Order>> orders = CompletableFuture.supplyAsync(
            () -> orderService.list(userId), ioExecutor);
    CompletableFuture<Integer> points = CompletableFuture.supplyAsync(
            () -> pointsService.get(userId), ioExecutor)
            .completeOnTimeout(0, 500, TimeUnit.MILLISECONDS);

    return CompletableFuture.allOf(user, orders, points)
            .orTimeout(2, TimeUnit.SECONDS)
            .thenApply(ignored -> new Dashboard(
                    user.join(), orders.join(), points.join()))
            .join();
}
```

> 这个示例**仅展示编排**。实际生产需设置下游客户端独立超时、执行器拒绝策略、业务降级语义和对仍在执行的底层任务的取消/清理机制。

### 异常传播

```java
future.exceptionally(ex -> fallback())
      .thenApply(this::transform);

future.whenComplete((value, error) -> {
    if (error != null) log.error("task failed", error);
});
```

- `CompletionException` / `ExecutionException` 往往是包装异常，诊断时要展开根因。
- 错误分类（超时、连接失败、业务校验、取消）应在边界统一处理。
- `allOf` 并不提供完整的结构化“某子任务失败就立刻取消所有兄弟任务”保证。
- `CompletableFuture.cancel(true)` 不承诺真实执行线程被中断。

### 生产建议

1. 为不同下游提供不同 Executor / 并发配额。
2. 规定每条异步链的 Deadline、异常策略、日志 Trace ID。
3. 请求失败时明确是否继续其他任务，是否需要补偿。
4. 避免在关键 I/O 回调线程使用耗时 `thenApply`。
5. 需要 JVM 崩溃后恢复的任务不可只保存在 Future 里。

## 2.4 ForkJoinPool 与 Work-Stealing

`ForkJoinPool` 重点是**可拆分计算任务**与工作窃取调度。任务经常以 `fork()` 分拆、`join()` 汇聚，空闲 Worker 可以从其他队列窃取可执行工作。

```java
class SumTask extends RecursiveTask<Long> {
    final long[] data;
    final int from, to;
    SumTask(long[] data, int from, int to) {
        this.data = data; this.from = from; this.to = to;
    }
    @Override protected Long compute() {
        if (to - from <= 10_000) {
            long sum = 0;
            for (int i = from; i < to; i++) sum += data[i];
            return sum;
        }
        int mid = (from + to) >>> 1;
        SumTask left = new SumTask(data, from, mid);
        SumTask right = new SumTask(data, mid, to);
        left.fork();
        long r = right.compute();
        return left.join() + r;
    }
}
```

**典型问题**：`CompletableFuture` 无显式 Executor、`parallelStream()` 等可能争用 `ForkJoinPool.commonPool()`；外部阻塞调用会造成线程饥饿或增加额外补偿开销。对阻塞 API 使用专用 Executor、虚拟线程或确实适合时采用受管理阻塞。

---

# 三、Spring Boot 异步体系

## 3.1 `@Async`：AOP 代理 + Executor

```mermaid
flowchart LR
    A[调用 Spring Bean] --> B[Spring AOP 代理]
    B --> C[Async Interceptor]
    C --> D[TaskExecutor]
    D --> E[Worker Thread]
    E --> F[目标方法]
```

`@Async` 本质上**把方法执行转交给 Executor**，没有提供独立的分布式持久化语义。

### 完整配置

```java
@Configuration
@EnableAsync
public class AsyncConfiguration {
    @Bean("businessExecutor")
    public ThreadPoolTaskExecutor businessExecutor() {
        ThreadPoolTaskExecutor e = new ThreadPoolTaskExecutor();
        e.setCorePoolSize(8);
        e.setMaxPoolSize(32);
        e.setQueueCapacity(500);
        e.setThreadNamePrefix("business-");
        e.setRejectedExecutionHandler(new ThreadPoolExecutor.AbortPolicy());
        e.initialize();
        return e;
    }
}

@Service
public class NotificationService {
    @Async("businessExecutor")
    public CompletableFuture<Boolean> sendAsync(Notification message) {
        boolean ok = send(message);
        return CompletableFuture.completedFuture(ok);
    }
}
```

代理将 `sendAsync()` 交给执行线程，方法体中返回 `completedFuture()` 并不代表 `send()` 在调用方线程执行。

### 代理机制与自调用失效

```java
@Service
class DemoService {
    public void process() { asyncProcess(); } // 同类内部调用，绕过代理
    @Async public void asyncProcess() { /* ... */ }
}
```

通常应拆分到不同 Bean，确保通过 Spring 代理调用。除了自调用，还要注意非 Spring 管理对象、方法可代理性、代理类型等问题。

## 3.2 `@Async` + `@Transactional` 的事务边界

```mermaid
sequenceDiagram
    participant M as 主线程
    participant DB as 数据库
    participant W as 异步 Worker
    M->>DB: INSERT Order（未提交）
    M->>W: 提交通知任务
    W->>DB: 查询 Order
    Note over W,DB: 不保证读到未提交数据
    M->>DB: COMMIT
```

Spring 常见声明式事务使用线程绑定的上下文。异步 Worker **不会自动加入调用方已有事务**；主事务回滚也不会自动撤销已经启动的异步副作用。

事务提交后发布非关键事件，可以考虑：

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    // 事务提交后处理；默认并不自动获得持久化消息保证
}
```

如果不能接受崩溃丢失，应使用数据库 Outbox、可靠消息或持久化作业。

## 3.3 `void`、`Future` 与异常

`@Async void` 方法无法通过 Future 将异常传播给提交者，通常需要 `AsyncUncaughtExceptionHandler` 及统一监控。业务关键任务优先返回 `CompletableFuture<T>`，或设计可观测的持久化任务状态。

## 3.4 Spring TaskExecutor

常见类型：

- `ThreadPoolTaskExecutor`：最常见的有界/可调线程池包装。
- `SimpleAsyncTaskExecutor`：任务执行器，不是传统复用线程池；是否使用虚拟线程取决于配置和版本。
- `SyncTaskExecutor`：当前线程同步执行，适用于测试/特殊场景。
- `ConcurrentTaskExecutor`：适配标准 Java Executor。
- `VirtualThreadTaskExecutor`：基于虚拟线程的 TaskExecutor。

### 业务隔离建议

| 执行器 | 工作负载 | 需要限制的真正资源 |
|---|---|---|
| `httpIoExecutor` | 阻塞 HTTP | 连接池、QPS、下游并发 |
| `computeExecutor` | CPU / Hash | 核心数、CPU 配额 |
| `embeddingExecutor` | AI 模型调用 | 模型并发配额和令牌速率 |
| `notificationExecutor` | 外部通知 | 重试次数、发送配额 |
| `maintenanceExecutor` | 低优先级作业 | 内存、磁盘 IO |

### MDC 透传

```java
executor.setTaskDecorator(task -> {
    Map<String, String> submitted = MDC.getCopyOfContextMap();
    return () -> {
        Map<String, String> previous = MDC.getCopyOfContextMap();
        try {
            if (submitted == null) MDC.clear();
            else MDC.setContextMap(submitted);
            task.run();
        } finally {
            if (previous == null) MDC.clear();
            else MDC.setContextMap(previous);
        }
    };
});
```

注意：这只处理 MDC，并不自动传播 Spring SecurityContext、OpenTelemetry Context 或数据库事务。

## 3.5 执行器观测

- 当前活动线程、线程池大小、最大线程数。
- 队列深度、排队等待 P95/P99、任务执行 P95/P99。
- 拒绝次数及拒绝后业务行为。
- 任务超时与取消率。
- 每个下游的连接池等待时间和错误率。

核心延迟关系：

\[
T_{end-to-end} = T_{queue} + T_{execution} + T_{aggregation/overhead}
\]

排队耗时未计量时，通常会误判成“下游 API 太慢”。

---

# 四、虚拟线程与结构化并发

## 4.1 Virtual Threads

Java 21 将虚拟线程正式纳入平台。虚拟线程是 `Thread` 的一种，由 JVM 调度，多个虚拟线程可以在少量 Carrier（平台线程）上执行。

```mermaid
flowchart TD
    A[数千个短生命周期虚拟线程] --> B[JVM 虚拟线程调度器]
    B --> C[Carrier Platform Thread 1]
    B --> D[Carrier Platform Thread 2]
    B --> E[Carrier Platform Thread N]
```

当执行支持虚拟线程卸载的阻塞操作时，虚拟线程可以暂停，承载线程去执行其他任务。**CPU 计算并不会因为虚拟线程而自动加速**。

### Java 21 示例

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<User> user = executor.submit(() -> userService.find(userId));
    Future<List<Order>> orders = executor.submit(() -> orderService.list(userId));
    return new Dashboard(user.get(), orders.get());
}
```

### 为什么虚拟线程不能替代限流

若创建了 10,000 个虚拟线程，而 Hikari 连接池最多只有 30 个连接，大量任务依然只能等待连接；数据库吞吐不可能因此增加到 10,000 个并发查询。

```java
private final Semaphore downstreamPermits = new Semaphore(50);

Result call() throws InterruptedException {
    downstreamPermits.acquire();
    try {
        return remoteApi.call();
    } finally {
        downstreamPermits.release();
    }
}
```

`Semaphore` 只能限制进入操作区域的数量，如果在入口无界创建百万个等待令牌的虚拟线程，内存仍可能耗尽。还需**入口有界接纳 + 排队上限**。

### Pinning 与版本区别

- Java 21：部分在 `synchronized` 内发生的阻塞可能导致 Carrier pinning。
- Java 24+：JEP 491 对对象监视器相关 pinning 做了重要改进。
- Native / Foreign 调用等仍需结合具体 JDK 版本、JFR 与线程转储诊断。

### ThreadLocal 和内存

每个虚拟线程都有自己的 ThreadLocal 状态。不要复用“每平台线程缓存一个大对象”的旧思路，否则可能在海量短生命周期线程中重复分配对象。

### 适用性

**适合**：阻塞 JDBC、阻塞 HTTP、每请求独立执行、保留同步编程风格。  
**不适合直接替代**：EventLoop、分布式工作流、CPU 并行加速、持久化后台作业。

Spring Boot 相关版本可使用：

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

实际启用范围取决于 Java / Spring Boot 版本、自动配置及是否提供了自定义 Executor，不能认为应用内所有线程与第三方组件自动虚拟化。

## 4.2 Structured Concurrency

**核心目标**：子任务受父作用域管理；父任务结束、失败或取消时，能够依据作用域策略统一处理子任务。

```mermaid
flowchart TD
    A[请求作用域] --> B[查询用户]
    A --> C[查询订单]
    A --> D[查询积分]
    B --> E[Join 与失败处理]
    C --> E
    D --> E
    E --> F[作用域关闭]
```

### 与 CompletableFuture 的根本区别

| 维度 | CompletableFuture | Structured Concurrency |
|---|---|---|
| 抽象 | 异步完成阶段 DAG | 受词法作用域管理的子任务 |
| 生命周期 | 通常需自行管理 | 由作用域约束 |
| 失败/取消 | 自行组合策略 | 作用域提供协调策略 |
| 编程风格 | 链式操作 | 类似同步代码块 |
| 适用 | 灵活异步流水线 | 请求级 Fan-out 与父子任务 |
| API 稳定性 | 已成熟 | Java 26 时仍是预览 API |

Java 26 的 `StructuredTaskScope` 仍属于预览 API，**不要把不同预览版本的代码机械混用**。

使用时通常需要 `--enable-preview`，且应按目标 JDK 官方 API 文档确认作用域策略、异常和取消的具体行为。

### 工程关键点

- 父作用域的 Deadline 应传递给 HTTP/JDBC 客户端。
- 作用域取消并不意味着所有底层外部副作用已回滚。
- 任务必须具有合理的中断/取消协作机制。
- 结构化并发也不能跨 JVM 恢复任务。

---

# 五、响应式编程与协程

## 5.1 Project Reactor

Reactor 是 Spring WebFlux 的重要响应式基础。两个核心类型：

- `Mono<T>`：0 或 1 个元素的信号序列。
- `Flux<T>`：0 到多个元素的信号序列。

### Reactive Streams 四类抽象

| 类型 | 作用 |
|---|---|
| `Publisher` | 提供可订阅的数据源 |
| `Subscriber` | 消费数据及终止信号 |
| `Subscription` | 通过 `request(n)` 与 `cancel()` 管理需求 |
| `Processor` | 同时具有上游消费和下游发布能力 |

`request(n)` 是**背压语义的核心入口**，但不保证任何真实外部数据源都能无损暂停。

### 组合操作

```java
Mono<User> user = userClient.getUser(userId);
Mono<List<Order>> orders = orderClient.getOrders(userId);

Mono<Dashboard> result = Mono.zip(user, orders)
        .map(tuple -> new Dashboard(tuple.getT1(), tuple.getT2()));
```

`map()` 用于同步转换；`flatMap()` 用于返回异步 Publisher 的转换。

### Flux 的并发与顺序

- `flatMap()`：内部流可并发执行，结果可交错。
- `concatMap()`：强调顺序处理。
- `flatMapSequential()`：允许并发处理，同时保持外部顺序。
- `flatMap(mapper, concurrency)`：显式限制在途内部 Publisher 数量。

### Scheduler

- `immediate()`：当前线程执行。
- `single()`：单线程调度。
- `parallel()`：适合 CPU 密集的小任务。
- `boundedElastic()`：用于桥接阻塞操作，存在容量限制。

```java
Mono.fromCallable(() -> jdbcRepository.findUser(id))
    .subscribeOn(Schedulers.boundedElastic())
    .map(this::transform);
```

**重要**：把阻塞 JDBC 搬到 `boundedElastic()` 并不等于实现了真正的非阻塞数据库访问。

### 错误示例

```java
@GetMapping("/user")
public Mono<User> getUser() {
    return Mono.just(jdbcRepository.findUser()); // JDBC 在构造 Mono 时就被调用
}
```

### `publishOn` 与 `subscribeOn`

- `subscribeOn` 主要影响订阅及上游源执行位置。
- `publishOn` 在流水线中切换其后续阶段的信号处理线程。
- `publishOn(Schedulers.parallel())` 不能自动让所有元素并行计算。

### 超时与重试

```java
return remoteClient.query()
    .timeout(Duration.ofSeconds(2))
    .retryWhen(Retry.backoff(2, Duration.ofMillis(100)))
    .onErrorResume(ex -> fallbackService.query());
```

重试必须考虑总 Deadline、是否幂等、错误分类、退避与重试流量放大。

### 冷流与热流

- 冷流：每个订阅者通常触发独立源执行。
- 热流：上游可独立运行，多个订阅者可共享事件。

使用 `share()`、`cache()`、`Sinks` 等机制时，要确认重复订阅是否引发重复请求，以及迟到订阅者会不会丢事件。

## 5.2 RxJava

主要类型：

| 类型 | 语义 |
|---|---|
| `Observable` | 零到多元素，不提供 Reactive Streams 标准的背压语义 |
| `Flowable` | 多元素、背压 |
| `Single` | 一个成功结果或失败 |
| `Maybe` | 零或一个结果 |
| `Completable` | 完成或失败，不产生数据元素 |

```java
Single<Dashboard> dashboard = Single.zip(
        loadUser(), loadOrders(), Dashboard::new);
```

调度器包括 `io()`、`computation()`、`single()`、`from(executor)`。`Observable` 不应在高频数据源场景下被误认为天然有界缓冲，必须明确丢弃、缓存或失败策略。

**选型**：Spring WebFlux 项目一般优先 Reactor；已有 RxJava 生态则避免无意义迁移。

## 5.3 Mutiny

Mutiny 与 Quarkus 生态紧密结合：

- `Uni<T>`：单结果或失败。
- `Multi<T>`：多个元素的流。

```java
Uni<Dashboard> result = Uni.combine().all()
        .unis(userService.find(userId), orderService.find(userId))
        .asTuple()
        .map(t -> new Dashboard(t.getItem1(), t.getItem2()));
```

`runSubscriptionOn()` 和 `emitOn()` 影响不同的订阅/事件执行阶段，不意味着所有阻塞调用自动转为非阻塞。

## 5.4 Kotlin Coroutines

Kotlin 协程通过 `suspend`、Continuation 与 Dispatcher 构建可挂起执行模型，而非要求每个协程都拥有专用 OS 线程。

```kotlin
suspend fun dashboard(userId: Long): Dashboard = coroutineScope {
    val user = async { userService.find(userId) }
    val orders = async { orderService.find(userId) }
    Dashboard(user.await(), orders.await())
}
```

- `Dispatchers.Default`：偏 CPU 密集型。
- `Dispatchers.IO`：适合阻塞 I/O 桥接。
- `coroutineScope`：结构化父子任务。
- `supervisorScope`：改变子任务失败对兄弟任务的影响策略。

`suspend` 只是支持挂起语义；阻塞式 JDBC 不会因为被 `suspend` 包裹而自动变成非阻塞。

---

# 六、网络事件循环、高性能队列与 Actor

## 6.1 Vert.x：事件驱动运行时

核心概念：EventLoop、Context、Verticle、Event Bus、Worker。

```java
Vertx.vertx().createHttpServer()
        .requestHandler(req -> req.response().end("Hello Vert.x"))
        .listen(8080);
```

### EventLoop 规则

- 一个 EventLoop 可以服务大量连接。
- Handler 不应执行长时间阻塞的计算或同步 I/O。
- 阻塞任务应放到 Worker 或适当的虚拟线程执行路径。
- Event Bus 不等于具备消息持久化、重试与重放能力的 Kafka / RabbitMQ。

Vert.x 适合实时服务、网络网关和事件驱动程序；如果业务主要使用阻塞 MyBatis，采用它不必然比 Spring MVC + 虚拟线程更好。

## 6.2 Netty：异步网络框架

```mermaid
flowchart TD
    A[Socket 连接] --> B[Boss EventLoop]
    B --> C[注册到 Worker EventLoop]
    C --> D[ChannelPipeline]
    D --> E[Decoder]
    E --> F[业务 Handler]
    F --> G[Encoder]
    G --> H[异步 Write]
```

### 核心抽象

| 抽象 | 关键职责 |
|---|---|
| `EventLoopGroup` | 管理事件循环线程 |
| `EventLoop` | 调度 I/O 事件与任务 |
| `Channel` | 网络连接的操作抽象 |
| `ChannelFuture` | 异步网络操作完成通知 |
| `ChannelPipeline` | Handler 事件链 |
| `ByteBuf` | 堆 / 直接内存缓冲、读写索引、引用计数 |

同一 Channel 在其关联 EventLoop 中有稳定的执行关联；**在 Handler 中阻塞会影响同一 EventLoop 上的其他连接**。

### ByteBuf 所有权

使用引用计数缓冲区要明确谁持有引用、谁释放引用。释放已移交给 Netty outbound pipeline 的 Buffer 可能造成提前释放；未释放又可能泄漏直接内存。

### 网络背压

- `Channel.isWritable()` 反映当前通道写入可用性。
- `WriteBufferWaterMark` 控制可写水位状态。
- `channelWritabilityChanged` 可触发暂停/恢复生产端。
- 应同时限制未完成发送、在途应用请求和内存占用。

**适用**：自定义二进制协议、长连接、WebSocket、网络下载和 RPC 框架底层。

## 6.3 LMAX Disruptor：高性能进程内事件流水线

Disruptor 使用预分配的 Ring Buffer、Sequence、Sequencer 和 WaitStrategy，适用于经测试证明队列协调开销是瓶颈的低延迟场景。

```text
Producer -> Ring Buffer -> Consumer A
                         -> Consumer B
             ^ 通过 Sequence 管理容量和消费进度
```

常见容量取 2 的整数次幂，槽位索引可用 `sequence & (capacity - 1)` 计算。

优势与风险：

- 减少特定模式下的内存分配与线程协调开销。
- 支持配置复杂消费依赖。
- `BusySpinWaitStrategy` 可能换取低延迟，却持续消耗 CPU。
- 它不提供跨进程持久化，也不保证所有负载都比 `BlockingQueue` 快。

**适用**：高频行情、实时内存计算、极低延迟日志/事件处理。

## 6.4 Apache Pekko：Actor 模型

Actor 强调状态所有权、Mailbox、消息传递、Dispatcher 和监督树。

```mermaid
flowchart LR
    A[Actor A] -->|Command| B[Actor B]
    B -->|Event| C[Actor C]
    B -->|Reply| A
```

### 核心语义

- Actor 维护自己的内部状态，外部不应直接并发修改。
- 单个 Actor 通常串行处理邮箱中的消息，不同 Actor 可并发。
- Mailbox 也会积压，需有界配置与反压方案。
- Supervision 可以定义 Restart、Resume、Stop 等策略，但**重启不意味着内存状态自动恢复**。
- 要恢复状态，需要状态持久化、事件溯源或外部检查点。

**适用**：按连接、会话、设备、Peer 或订单聚合状态的并发系统；简单接口聚合不应为 Actor 模型付出额外复杂度。

---

# 七、消息驱动与持久化后台作业

## 7.1 RabbitMQ：可靠消息投递与后台处理

```mermaid
flowchart LR
    A[Producer] --> B[Exchange]
    B --> C[Queue 1]
    B --> D[Queue 2]
    C --> E[Consumer 1]
    D --> F[Consumer 2]
```

### Exchange

- Direct：精确路由键。
- Topic：模式匹配路由。
- Fanout：广播到绑定队列。
- Headers：按消息头匹配。

### 两类确认

1. **Publisher Confirm**：生产者确认 Broker 接收/处理发布的结果。
2. **Consumer ACK**：消费者确认业务处理后的消息状态。

二者独立，不能互相代替。

### 重复消费

```
收到消息 -> 数据库业务提交 -> 发送 ACK 前崩溃 -> Broker 重投
```

因此常见可靠消费保证是 **At-Least-Once + 业务幂等**，不是任意外部业务效果恰好一次。

```sql
CREATE TABLE processed_message (
    consumer_name VARCHAR(100) NOT NULL,
    message_id VARCHAR(100) NOT NULL,
    processed_at DATETIME NOT NULL,
    PRIMARY KEY (consumer_name, message_id)
);
```

对同一数据库中的业务更新与幂等记录，应纳入同一事务。消息 ACK 只在本地事务提交后进行。外部 HTTP 等副作用还需自己的幂等与补偿设计。

### Prefetch

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        prefetch: 20
```

Prefetch 控制未 ACK 消息窗口，不应盲目增大。消费时长差异大时，过大的 Prefetch 可能形成局部积压与分配不均。

### 必备治理

死信队列、有限重试、指数退避、消息 TTL（按需）、积压阈值、消费者限流、幂等键、ACK 监控。

## 7.2 Kafka：分区追加日志与事件流

Kafka 以 Topic / Partition 组织追加日志，以 Consumer Group 和 Offset 管理消费进度。

### 重要语义

- 同一个分区内部有记录顺序；不同分区间没有自动全局顺序。
- 同一 Consumer Group 内，分区的分配约束了消费者成员并行度。
- 消费后再提交 Offset 通常能获得至少一次处理，但可能重复。
- Kafka 事务与 Exactly-Once Streams 语义不等于能使任意外部数据库和支付 API 自动进入全局原子事务。

### 常见故障模式

**先提交 Offset，再执行业务**：崩溃可能漏处理。  
**先执行业务，再提交 Offset**：崩溃可能重复处理。  
设计取决于业务是允许遗漏、允许重复，还是必须幂等处理。

### Kafka 与 RabbitMQ

| 维度 | RabbitMQ | Kafka |
|---|---|---|
| 设计重心 | 路由与任务消息传递 | 持久化事件日志与重放 |
| 消费确认 | ACK | Offset |
| 重放历史 | 依产品/拓扑设计 | 核心能力 |
| 多订阅消费 | 多队列/绑定 | 多 Consumer Group |
| 适用 | 后台任务、业务命令、灵活路由 | CDC、事件平台、数据流 |

## 7.3 JobRunr：持久化 Java 后台作业

```java
BackgroundJob.enqueue(() -> notificationService.sendEmail(userId));
```

运行任务需要持久化 StorageProvider 和 BackgroundJobServer（具体配置以版本和部署模式为准）。

```mermaid
flowchart LR
    A[Enqueued] --> B[Processing]
    B --> C[Succeeded]
    B --> D[Failed]
    D --> E[Retry / Manual Handling]
    E --> B
```

优势：作业持久化、后台执行、失败重试、监控 Dashboard、多节点 Worker 等。

**边界**：作业可能因为执行完成状态未确认而重试，外部副作用需幂等；复杂长工作流和人工事件协同通常不如专门的工作流引擎自然。

## 7.4 Quartz：任务调度器

重要对象：`Scheduler`、`Job`、`JobDetail`、`Trigger`、`JobStore`、`Calendar`、`Listener`。

```java
CronScheduleBuilder schedule =
        CronScheduleBuilder.cronSchedule("0 0 2 * * ?");
```

Cron 解释要明确时区、夏令时和 Misfire 策略。

### Misfire

任务计划在 02:00 触发，但服务 01:50—02:30 不可用，需要决定是否补发、跳过或按新时间计算下一次。不同 Trigger 和 Instruction 有不同语义。

### Quartz 集群

采用适当的 JDBC JobStore 和共享数据库，配合集群配置进行调度协调。但 Quartz **不是自动的任意分布式事务或业务工作流引擎**。

---

# 八、分布式工作流编排

## 8.1 Temporal：持久化执行与历史重放

核心组件：Workflow、Activity、Worker、Task Queue、Temporal Service、Event History、Signal、Query、Update。

### Workflow 与 Activity 的职责

| 类型 | 应负责 | 不应误用 |
|---|---|---|
| Workflow | 业务依赖、分支、状态推进、等待、恢复协调 | 直接执行不受记录约束的外部副作用 |
| Activity | HTTP、数据库、文件、第三方调用等副作用 | 假设执行永不重复 |
| Worker | 轮询任务队列并执行 | 假设 Worker 永久在线 |

### 代码示例

```java
@WorkflowInterface
public interface DocumentWorkflow {
    @WorkflowMethod
    void process(String documentId);
}

@ActivityInterface
public interface DocumentActivities {
    void parse(String documentId);
    void embed(String documentId);
    void index(String documentId);
}

public class DocumentWorkflowImpl implements DocumentWorkflow {
    private final DocumentActivities activities = Workflow.newActivityStub(
            DocumentActivities.class,
            ActivityOptions.newBuilder()
                    .setStartToCloseTimeout(Duration.ofMinutes(10))
                    .build());

    @Override
    public void process(String documentId) {
        activities.parse(documentId);
        activities.embed(documentId);
        activities.index(documentId);
    }
}
```

### 历史重放不是“线程快照”

Temporal 通过 Event History 恢复工作流的逻辑进度。Workflow Replay 依赖**确定性约束**：不要随意在 Workflow 中使用普通随机数、真实系统时间或不可重放的外部调用。

### Activity 重试和心跳

Activity 外部操作成功、但成功状态未被记录时可能重试，因此必须设计业务幂等。长任务应使用合理的 Heartbeat、超时和检查点恢复方案。

**适用**：多分钟到多天的工作流、跨服务编排、失败恢复、人工等待、业务补偿。

## 8.2 Camunda：BPMN 驱动业务流程

Camunda 适合需要业务可视化建模、审批、流程治理和审计的系统。Camunda 8 核心使用 Zeebe 和 Job Worker 模型。

```mermaid
flowchart TD
    A[提交申请] --> B[自动校验]
    B --> C{通过?}
    C -->|否| D[退回修改]
    C -->|是| E[人工审批]
    E --> F{同意?}
    F -->|是| G[执行后续业务]
    F -->|否| H[拒绝]
    G --> I[结束]
```

### BPMN 关键概念

- Service Task：自动服务任务。
- User Task：人工任务。
- Exclusive Gateway：条件选择。
- Parallel Gateway：并行分支与汇合。
- Event-Based Gateway：依据事件做路径决策。
- Timer / Message Event：等待时间或消息事件。
- Compensation：为特定业务步骤提供补偿模型。

### Temporal 与 Camunda 对比

| 维度 | Temporal | Camunda |
|---|---|---|
| 核心建模 | Code-first | BPMN-first |
| 主要使用者 | 开发者 | 开发者 + 流程设计者 |
| 可靠执行 | 持久化事件历史与重放 | 持久化流程状态与 Job 调度 |
| 外部执行 | Activity | Job Worker |
| 典型优势 | 复杂代码化编排、长任务 | 人工审批、流程可视化与治理 |
| 共同要求 | 幂等、超时、补偿、故障设计 | 幂等、超时、补偿、故障设计 |

---

# 九、生产级可靠性、事务和性能治理

## 9.1 Deadline 预算传递

总请求预算为 2000ms 时，不应在每个下游连续阶段都重新给予完整 2000ms。

```text
请求 Deadline = 14:00:02.000
认证完成      = 14:00:00.100
下游可用预算  ≈ 1900ms（继续扣除网络和聚合开销）
```

要求调用路径共享 Deadline，网络客户端的连接、读取和总调用超时应配合设置。

## 9.2 Bulkhead（隔离）

按功能、租户或依赖隔离并发预算，避免某个慢下游占满所有工作线程或连接：

```text
在线搜索 -> searchExecutor / searchPermits
Embedding -> modelExecutor / tokenRateLimit
后台解析 -> parseWorkers / memoryLimit
系统维护 -> maintenanceExecutor
```

## 9.3 Retry Budget 与重试风暴

- 仅重试**可恢复且允许重复**的操作。
- 总 Deadline 必须覆盖全部重试。
- 使用指数退避、随机抖动，避免同步雪崩。
- 避免每一跳都重复 3 次重试，从而产生乘法式流量放大。
- 关注 429、503、Retry-After、数据库死锁和幂等冲突的不同处理方式。

## 9.4 Circuit Breaker

```mermaid
flowchart LR
    A[CLOSED] -->|失败/慢调用达到阈值| B[OPEN]
    B -->|观察窗口后| C[HALF_OPEN]
    C -->|恢复成功| A
    C -->|恢复失败| B
```

熔断用于保护下游与自身资源，不是提高下游基础处理能力的手段。实际可结合 Resilience4j、限流、超时和隔离。

## 9.5 Transactional Outbox

解决“数据库提交成功、消息发布失败”的一致性窗口。

```mermaid
flowchart TD
    A[数据库事务开始] --> B[更新业务表]
    B --> C[写入 Outbox 事件]
    C --> D[同一数据库事务提交]
    D --> E[Publisher 扫描或 CDC]
    E --> F[Broker]
    F --> G[Consumer 幂等处理]
```

### 最小 Outbox 表示意

```sql
CREATE TABLE outbox_event (
    id            BIGINT PRIMARY KEY,
    aggregate_id  VARCHAR(128) NOT NULL,
    event_type    VARCHAR(128) NOT NULL,
    payload       JSON NOT NULL,
    status        VARCHAR(32) NOT NULL,
    created_at    DATETIME(6) NOT NULL,
    published_at  DATETIME(6) NULL,
    KEY idx_status_created (status, created_at)
);
```

实际还需设计并发抢占、扫描范围、重试间隔、事件序号/顺序要求、保留策略和消费端去重。Outbox 减少丢事件，但**发布可能重复**。

## 9.6 幂等、去重与“恰好一次”

使用业务唯一键：`tenantId + taskId + operationVersion` 或 `requestId`。针对不同副作用：

- 同一数据库内：唯一索引、UPSERT、事务。
- 外部 HTTP：传递稳定幂等键并明确对端支持。
- 文件写入：临时文件 + 校验 + 原子替换（受文件系统约束）。
- 模型索引：文档版本 + chunk ID，采用幂等 upsert / delete。
- 支付/资金类：不能简单重放，必须依据业务状态机和对端确认机制设计。

“只投递一次”“只执行一次”“业务效果只发生一次”是三个不同的命题。

## 9.7 Lease、Fencing Token 和故障接管

```text
Worker A 获得 lease_version=10
    -> A GC 暂停或网络分区
    -> 租约过期
Worker B 接管，lease_version=11
    -> A 恢复，携带旧版本 10 写入
    -> 系统必须拒绝旧 Worker
```

```sql
UPDATE task
SET progress = 80
WHERE id = 1001
  AND lease_version = 11;
```

只有所有共享资源写入都受版本约束时，Fencing 才能真正阻止旧 Worker 破坏状态。尤其要关注对象存储/共享文件/外部服务的写入路径，而不仅是数据库状态表。

## 9.8 Saga / Compensation

跨多个事务资源的业务可组织为步骤和补偿：

```text
创建订单 -> 锁定库存 -> 支付 -> 发货
                |        |
          失败释放库存   失败按业务执行退款/人工处理
```

补偿不是数据库回滚：外部效果可能无法完全逆转，需要可审计、可重试、允许人工介入的业务状态机。

## 9.9 观测与排障

| 指标 | 观察目标 |
|---|---|
| Queue Wait P95/P99 | 执行器排队是否爆炸 |
| Execution P95/P99 | 下游或任务执行是否变慢 |
| In-flight / Queue Depth | 在途数量和积压 |
| Rejection Rate | 入口是否超过容量 |
| Retry / Timeout / Cancel | 故障传播和重试放大 |
| Connection Pool Wait | 数据库/HTTP 连接池是否紧张 |
| EventLoop Lag | 是否在网络事件循环上阻塞 |
| GC Pause / Allocation | 内存压力与对象分配 |
| Duplicate / Recovery / Fencing Reject | 消息幂等与故障恢复正确性 |

### 推荐的工具链

- **JFR / JMC**：CPU、线程、分配、监视器和部分 I/O 事件。
- **`jstack` / `jcmd Thread.dump_to_file`**：线程栈与阻塞关系；按所用 JDK 选择命令。
- **Micrometer / Actuator**：Executor、HTTP、JDBC、业务指标。
- **OpenTelemetry**：Trace、Span、异步上下文传播。
- **Prometheus / Grafana**：延迟、错误率、饱和度、队列趋势。
- **压测工具**：wrk / Gatling / JMeter（注意闭环、开环压测区别）。

---

# 十、企业架构案例

## 10.1 Spring Boot RAG：在线检索与离线索引分离

推荐技术栈示意：Spring Boot + RabbitMQ + MySQL + Milvus + Elasticsearch + Redis + 对象存储。

```mermaid
flowchart TD
    A[API Gateway] --> B[Spring Boot API]
    B --> C{请求类型}
    C -->|文档上传| D[MySQL Task + Outbox]
    D --> E[RabbitMQ]
    E --> F[Document Worker]
    F --> G[Parse / Chunk]
    G --> H[Embedding]
    H --> I[Milvus + Elasticsearch]
    C -->|在线问答| J[Query Orchestrator]
    J --> K[Milvus Search]
    J --> L[Elasticsearch Search]
    K --> M[Hybrid Merge]
    L --> M
    M --> N[Rerank]
    N --> O[LLM Generation]
    O --> P[SSE Response]
```

### 在线查询链路

- `CompletableFuture` 或结构化并发执行并行检索。
- HTTP/SSE 流式回答可使用 Reactor/WebFlux 或对应的 MVC 流式能力。
- 每条依赖链需要 Deadline、并发控制和故障分类。
- 搜索超时可能降级为单路检索，但必须在响应中标明结果不完整（按产品要求）。

### 离线索引链路

- 上传文件与异步任务创建先持久化。
- RabbitMQ 负责调度通知而不是唯一状态事实源。
- Worker 使用任务状态机与幂等文档版本。
- 解析、Embedding、索引分阶段持久化检查点。
- 多 Worker 需处理 Lease 续期、超时接管与旧 Worker 防写。

### 需要重点监控

Embedding 429 / 401 错误、待索引积压、Chunk 处理速率、向量索引滞后、检索 P95/P99、Rerank 延迟、模型输出首 Token 延迟。

## 10.2 自研 BitTorrent 下载引擎

```mermaid
flowchart TD
    A[Task Manager] --> B[DHT / Tracker / PeX / LSD]
    B --> C[Peer Actors]
    C --> D[Block Scheduler]
    D --> E[Netty Socket I/O]
    E --> F[Hash Verification]
    F --> G[Verified Piece Store]
    G --> H[Checkpoint + Task State]
```

### 推荐职责分配

| 模块 | 推荐技术或模型 | 核心约束 |
|---|---|---|
| Peer 网络连接 | Netty | EventLoop 不阻塞、可写水位 |
| 每 Peer 协议状态 | Actor/状态机 | 串行拥有连接状态 |
| Block 调度 | 专用 Scheduler | 请求窗口、超时抢占、跨 Piece 流水线 |
| Hash 校验 | CPU Executor | 有界并发，避免抢占 I/O CPU |
| 数据落盘 | 有界 I/O 队列 | 避免大规模 Buffer 积压 |
| 任务恢复 | Checkpoint + DB | Piece 验证结果与状态一致 |
| 多 JVM 接管 | Lease + Fencing | 拒绝旧 Worker 写入 |

### 性能指标

RTT P95、Peer 请求队列占用、outstanding bytes、Socket 握手次数、跨轮连接复用、读写吞吐、Hash 校验延迟、磁盘 flush、有效 Piece 完成速率。

### 关键设计提醒

异步网络吞吐不只是“增加并发数”。应优化可用 Peer 选择、请求流水线持续填充、慢 Peer 动态降权、End-game 去重、磁盘回压与 Socket 写缓冲管理。

---

# 十一、选型矩阵、排障清单和学习路线

## 11.1 全工具归类

| 技术 | 所在层 | 核心价值 | 不负责的内容 |
|---|---|---|---|
| Thread | JVM | 线程执行 | 任务编排/持久化 |
| ExecutorService | JVM | 执行池与排队 | 分布式恢复 |
| ForkJoinPool | JVM | 分治与工作窃取 | 可靠消息 |
| CompletableFuture | JVM | 阶段组合与结果聚合 | 可靠持久化 |
| Spring `@Async` | 应用 | 声明式异步 | 跨线程事务共享 |
| TaskExecutor | 应用 | 统一执行器管理 | 分布式任务 |
| Virtual Threads | JVM | 阻塞式 I/O 的大规模并发 | 自动非阻塞/无界容量 |
| Structured Concurrency | JVM | 作用域内父子任务 | 跨 JVM 恢复 |
| Reactor | 响应式 | 非阻塞数据流/背压 | 阻塞驱动自动改造 |
| RxJava | 响应式 | 事件流/操作符 | 所有数据源天然背压 |
| Mutiny | 响应式 | Quarkus 异步流 | 自动持久化 |
| Kotlin Coroutines | 语言 | 挂起与结构化协程 | 阻塞 API 自动转换 |
| Vert.x | 网络运行时 | EventLoop + 异步应用 | 持久化消息保证 |
| Netty | 网络框架 | 高性能 Socket I/O | 业务重试/事务 |
| Disruptor | 内存事件 | 低延迟 Ring Buffer | 跨进程恢复 |
| Apache Pekko | Actor | 状态所有权/监督 | 自动业务持久化 |
| RabbitMQ | 消息系统 | 路由/可靠消息 | 任意业务恰好一次 |
| Kafka | 事件平台 | 分区日志/重放 | 任意外部事务原子性 |
| JobRunr | 后台作业 | 作业持久化/重试 | 完整 BPMN |
| Quartz | 调度 | Cron/定时/集群触发 | 完整业务编排 |
| Temporal | 工作流 | 历史重放/可靠推进 | 外部副作用天然只执行一次 |
| Camunda | 工作流 | BPMN/流程治理 | 自动补偿业务逻辑 |

## 11.2 需求到技术的快速映射

| 需求 | 优先考虑 |
|---|---|
| 多接口并行聚合 | CompletableFuture + 专用 Executor |
| 大量阻塞 JDBC / HTTP | Virtual Threads + 并发闸门 |
| CPU 密集递归计算 | ForkJoinPool 或有界计算线程池 |
| Spring 普通后台方法 | `@Async` + TaskExecutor |
| 全链路响应式 HTTP | WebFlux + Reactor |
| 高并发 TCP / 自定义协议 | Netty |
| Peer / 会话状态隔离 | Actor / 状态机 |
| 极低延迟的进程内事件 | Disruptor（压测后选用） |
| 可靠的异步任务分发 | RabbitMQ + DB 状态 + 幂等 |
| 长期保留和重放事件 | Kafka |
| 可恢复后台 Java Job | JobRunr |
| 定时、Cron、Misfire | Quartz |
| 长时间代码化工作流 | Temporal |
| BPMN / 人工审批 | Camunda |

## 11.3 生产 Code Review Checklist

### 任务边界

- [ ] 是否明确同步、异步、非阻塞含义？
- [ ] 是否区分临时任务与必须持久化任务？
- [ ] 是否明确任务结果由谁观察、确认或持久化？
- [ ] 是否明确依赖关系及失败后其他任务如何处理？

### 容量与调度

- [ ] 线程池、队列和连接池有容量上限吗？
- [ ] 是否为关键下游隔离 Executor 和并发预算？
- [ ] 是否限制无界虚拟线程创建 / 消息积压？
- [ ] 过载时是拒绝、等待、降级还是异步入队？
- [ ] 是否将阻塞操作放到了 Netty EventLoop 上？

### 异常与取消

- [ ] 是否有完整请求 Deadline？
- [ ] 超时后底层 I/O 会释放资源吗？
- [ ] 取消是否传播到相关子任务？
- [ ] 重试是否幂等、有限且带退避？
- [ ] 是否区分业务失败、资源饱和和暂时网络错误？

### 数据一致性

- [ ] `@Async` 是否跨越了预期的 Spring 事务边界？
- [ ] 数据库提交和发消息是否需要 Outbox？
- [ ] 消费者是否允许重复执行，重复时如何处理？
- [ ] 多 Worker 是否有 Lease、Fencing 和审计记录？
- [ ] Checkpoint 与可见业务进度是否一致？

### 可观测与恢复

- [ ] 是否有 Queue Wait、Execution、P99、Timeout、Reject 指标？
- [ ] Trace、MDC 和安全上下文是否按需传播且不会串请求？
- [ ] 是否演练进程崩溃、网络分区、数据库故障、旧 Worker 恢复？
- [ ] 是否验证消息重投、任务重试与幂等效果？
- [ ] 是否定义恢复时间目标与待处理任务清理策略？

## 11.4 推荐学习顺序

1. **JMM + Thread + ExecutorService**：先掌握任务运行、可见性、排队与取消。
2. **CompletableFuture + ForkJoinPool**：掌握依赖图、异常阶段和线程切换。
3. **Spring `@Async` + TaskExecutor + `@Transactional`**：掌握代理与事务边界。
4. **Virtual Threads + Structured Concurrency**：理解大规模阻塞 I/O 与父子任务结构。
5. **Reactor / RxJava / Mutiny**：理解 Publisher、背压、Scheduler 与订阅语义。
6. **Netty / Vert.x / Disruptor / Pekko**：根据网络和事件驱动需求深入。
7. **RabbitMQ / Kafka / JobRunr / Quartz**：掌握可靠异步和持久化调度。
8. **Temporal / Camunda + Outbox / Saga / Fencing**：构建可恢复的跨服务业务流程。

## 11.5 总结：异步架构的真正评价标准

> 一个成熟异步系统的质量，不取决于用了多少线程、创建了多少 Future、或者引入多少框架，而取决于它在**高负载、超时、取消、重复投递、依赖故障、进程崩溃和节点接管**时，是否仍然具有清晰、可测量、可恢复的行为。

最重要的四条工程原则：

1. **性能约束显式化**：有界队列、并发闸门、连接池容量、Deadline 和背压。
2. **故障语义显式化**：明确失败、重试、取消、恢复和幂等的协议。
3. **状态所有权显式化**：线程、Actor、数据库状态机、Lease 与 Fencing 各司其职。
4. **架构复杂度与真实需求相匹配**：不为普通接口聚合引入工作流引擎，也不使用内存 Future 承担必须恢复的长时间任务。

---

# 十二、官方参考资料

> 文档地址用于后续查阅；框架 API 随版本变化，请在实际项目中固定并核对目标版本。

- Java Virtual Threads — JEP 444：<https://openjdk.org/jeps/444>
- Java Virtual Thread Synchronization — JEP 491：<https://openjdk.org/jeps/491>
- Java `CompletableFuture` API：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html>
- Java `ThreadPoolExecutor` API：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html>
- OpenJDK JEP Index（查目标 JDK 的 Structured Concurrency 提案）：<https://openjdk.org/jeps/0>
- Spring Framework — Task Execution and Scheduling：<https://docs.spring.io/spring-framework/reference/integration/scheduling.html>
- Spring Boot Reference：<https://docs.spring.io/spring-boot/reference/>
- Project Reactor Reference：<https://projectreactor.io/docs/core/release/reference/>
- RxJava：<https://github.com/ReactiveX/RxJava>
- Eclipse Vert.x：<https://vertx.io/docs/>
- Netty User Guide：<https://netty.io/wiki/user-guide-for-4.x.html>
- LMAX Disruptor：<https://lmax-exchange.github.io/disruptor/>
- Apache Pekko：<https://pekko.apache.org/docs/>
- SmallRye Mutiny：<https://smallrye.io/smallrye-mutiny/>
- Kotlin Coroutines：<https://kotlinlang.org/docs/coroutines-overview.html>
- RabbitMQ Documentation：<https://www.rabbitmq.com/docs>
- Apache Kafka Documentation：<https://kafka.apache.org/documentation/>
- JobRunr Documentation：<https://www.jobrunr.io/en/documentation/>
- Quartz Scheduler：<https://www.quartz-scheduler.org/documentation/>
- Temporal Documentation：<https://docs.temporal.io/>
- Camunda 8 Documentation：<https://docs.camunda.io/>

---

**笔记版本**：v1.0  
**关键词**：JMM、CompletableFuture、ExecutorService、Spring @Async、Virtual Threads、Structured Concurrency、Reactor、Netty、Actor、RabbitMQ、Kafka、JobRunr、Temporal、Camunda、Outbox、Saga、Fencing、Observability
