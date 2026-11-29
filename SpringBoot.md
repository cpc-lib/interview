# Spring Boot 中高级开发面试笔记（50 题）

> 适用：Java 中高级后端、Spring Boot / Spring MVC / Spring Framework 岗位。  
> 技术基线：以 **Spring Boot 3.x + Spring Framework 6.x + Java 17/21** 为主；遇到 Spring Boot 4.x 或不同配置时需核对细节。  
> 面试作答方法：**结论 → 底层原理 → 适用场景 → 易错边界 → 生产实践**。
> 图示规范：所有流程图、架构图、时序图及原理图统一使用 **Mermaid** 代码块（`mermaid`）；命令、目录结构和代码示例保留对应语言标记。  

---

## 目录

1. [Spring Boot 基础与自动配置（1—10）](#一spring-boot-基础与自动配置110)
2. [IoC、依赖注入与 Bean 生命周期（11—18）](#二ioc依赖注入与-bean-生命周期1118)
3. [AOP 与事务管理（19—27）](#三aop-与事务管理1927)
4. [Spring MVC 与 Web 开发（28—33）](#四spring-mvc-与-web-开发2833)
5. [异步、线程池与定时任务（34—38）](#五异步线程池与定时任务3438)
6. [缓存、安全与可观测性（39—43）](#六缓存安全与可观测性3943)
7. [架构设计与生产排障（44—50）](#七架构设计与生产排障4450)
8. [高频追问与面试速记](#八高频追问与面试速记)
9. [参考资料](#九参考资料)

---

## 一、Spring Boot 基础与自动配置（1—10）

### 1. Spring、Spring MVC、Spring Boot 有什么区别？【高频】

**一句话**：Spring Framework 提供底层开发基础设施；Spring MVC 负责 Servlet Web 请求处理；Spring Boot 通过自动配置、Starter、可执行部署和生产运维能力降低 Spring 应用配置成本。

| 维度 | Spring Framework | Spring MVC | Spring Boot |
|---|---|---|---|
| 核心定位 | IoC/DI、AOP、事务、事件等 | MVC 与 Web 请求分发 | 快速组装和运行 Spring 应用 |
| 关键技术 | `ApplicationContext`、Bean、AOP | `DispatcherServlet` | `SpringApplication`、自动配置、Starter |
| 关系 | 基础框架 | Spring Framework 的 Web MVC 模块 | 基于 Spring 生态，按条件集成相关模块 |

**追问**：Spring Boot 是新框架还是 Spring 的替代品？  
**答**：不是替代品，核心能力仍来自 Spring Framework；Spring Boot 主要解决项目装配、约定与运维问题。

### 2. Spring Boot 自动配置原理是什么？【必考】

**标准回答**：`@SpringBootApplication` 包含 `@EnableAutoConfiguration`，后者通过 `AutoConfigurationImportSelector` 加载候选自动配置类；候选类由配置类和条件注解判断是否满足装配条件，然后向容器注册相关 Bean。

Spring Boot 3.x 的常见自动配置候选声明位置：

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

```mermaid
flowchart TD
    A["启动类 @SpringBootApplication"] --> B["@EnableAutoConfiguration"]
    B --> C[AutoConfigurationImportSelector]
    C --> D[读取 AutoConfiguration.imports]
    D --> E{条件是否匹配?}
    E -- 是 --> F[处理自动配置类并注册 Bean 定义]
    E -- 否 --> G[跳过相应配置]
    F --> H[容器创建并初始化 Bean]
```

核心条件：

- `@ConditionalOnClass`：类路径存在指定类。
- `@ConditionalOnBean`：存在匹配的 Bean。
- `@ConditionalOnMissingBean`：不存在匹配的 Bean，允许用户自定义覆盖默认实现。
- `@ConditionalOnProperty`：配置项符合指定条件。
- `@ConditionalOnWebApplication`：匹配 Web 应用类型。

**易错点**：

1. 自动配置 **不是**“扫描所有 jar 并无条件实例化所有对象”。
2. `AutoConfiguration.imports` 是 Boot 3.x 自动配置类登记的主流方式；普通组件扫描与自动配置导入不是同一件事。
3. `@ConditionalOnMissingBean` 的结果可能与配置处理顺序有关，编写自定义 Starter 时应遵循自动配置设计规范。

### 3. `@SpringBootApplication` 由哪些注解组成？

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
public @interface SpringBootApplication { }
```

这是便于理解的简化示例，并非注解完整源码。

- `@SpringBootConfiguration`：表明应用配置类。
- `@EnableAutoConfiguration`：导入自动配置能力。
- `@ComponentScan`：扫描符合范围的组件。

**追问**：为什么启动类推荐放在根包？  
**答**：默认组件扫描通常以启动类所在包及子包为范围；放得太深，其他包中的 `@Service`、`@Controller` 可能扫描不到。

### 4. Starter 的作用与工作原理是什么？

Starter 是一组建议依赖的聚合入口，配合自动配置模块降低接入成本。

- Starter：解决“依赖要引哪些”的问题。
- 自动配置：解决“在什么条件下创建哪些 Bean”的问题。
- 配置属性：解决“用户如何按需求调整”的问题。

例如 Web Starter 会带入 Web 开发常用组件，但并不意味着每个相关组件都会无条件装配。

### 5. 如何开发自己的 Spring Boot Starter？【实战】

典型结构：

```text
my-feature-spring-boot-starter/     # 可选的聚合依赖模块
my-feature-spring-boot-autoconfigure/
  src/main/java/.../
    MyFeatureProperties.java
    MyFeatureAutoConfiguration.java
  src/main/resources/META-INF/spring/
    org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

配置属性：

```java
@ConfigurationProperties(prefix = "demo.client")
public class MyFeatureProperties {
    private String endpoint;
    public String getEndpoint() { return endpoint; }
    public void setEndpoint(String endpoint) { this.endpoint = endpoint; }
}
```

自动配置：

```java
@AutoConfiguration
@EnableConfigurationProperties(MyFeatureProperties.class)
@ConditionalOnClass(MyClient.class)
public class MyFeatureAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public MyClient myClient(MyFeatureProperties properties) {
        return new MyClient(properties.getEndpoint());
    }
}
```

`AutoConfiguration.imports` 内容：

```text
com.example.autoconfigure.MyFeatureAutoConfiguration
```

**面试追问**：如果用户定义了 `MyClient`，如何避免重复实例？  
**答**：使用 `@ConditionalOnMissingBean` 让默认 Bean 让位于用户 Bean。

### 6. Spring Boot 启动流程是什么？【必考】

```mermaid
flowchart TD
    A[main 方法] --> B[SpringApplication.run]
    B --> C[准备 Environment / 应用参数]
    C --> D[创建并准备 ApplicationContext]
    D --> E[加载 BeanDefinition]
    E --> F[refresh 容器]
    F --> G[BeanFactory 后处理器 / Bean 后处理器]
    G --> H[初始化非懒加载单例 Bean]
    H --> I[Web 应用启动内嵌服务器等]
    I --> J[ApplicationRunner / CommandLineRunner]
    J --> K[应用就绪]
```

**重点源码概念**：`SpringApplication#run()`、`AbstractApplicationContext#refresh()`、`BeanFactoryPostProcessor`、`BeanPostProcessor`、`finishBeanFactoryInitialization()`。

**追问**：`refresh()` 做什么？  
**答**：完成 BeanFactory 准备、后处理器调用、事件基础设施、单例初始化等容器关键工作。具体启动 Web Server 的时点与应用上下文实现有关，不要机械记成独立于 `refresh()` 的固定阶段。

### 7. 如何知道自动配置为什么生效或不生效？

启动时开启调试报告：

```bash
java -jar application.jar --debug
```

如果启用了对应 Actuator 端点，可查看条件评估结果：

```text
GET /actuator/conditions
```

**排查顺序**：检查依赖 → 条件评估报告 → 配置属性 → Bean 冲突/覆盖 → 组件扫描范围。

### 8. 常见 `@Conditional` 注解有哪些？

| 注解 | 判断条件 |
|---|---|
| `@ConditionalOnClass` | 指定类存在 |
| `@ConditionalOnMissingClass` | 指定类不存在 |
| `@ConditionalOnBean` | 指定 Bean 存在 |
| `@ConditionalOnMissingBean` | 指定 Bean 不存在 |
| `@ConditionalOnProperty` | 属性满足条件 |
| `@ConditionalOnWebApplication` | 当前为 Web 应用 |
| `@ConditionalOnResource` | 资源存在 |

**答题技巧**：解释条件注解如何实现“按需创建”和“用户配置优先于默认配置”。

### 9. Spring Boot 多环境配置如何工作？

常见文件：

```text
application.yml
application-dev.yml
application-test.yml
application-prod.yml
```

激活 Profile：

```bash
java -jar application.jar --spring.profiles.active=prod
```

示例：

```yaml
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 8080
```

**追问**：同名配置谁覆盖谁？  
**答**：按 PropertySource 优先级解析；命令行参数通常可覆盖配置文件中的相同配置。不可简单断言“全局配置一定优先”或“后写的一定优先”，要看来源与加载规则。

### 10. `@Value` 和 `@ConfigurationProperties` 的区别？

| 对比 | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| 适用 | 单个属性、表达式 | 成组、结构化配置 |
| 类型绑定 | 可进行类型转换 | 面向配置对象的类型安全绑定 |
| 校验 | 手工组合较多 | 可结合 Bean Validation |
| 可维护性 | 属性多时分散 | 统一管理，适合 Starter |

**推荐**：复杂配置优先 `@ConfigurationProperties`，简单配置可以用 `@Value`。

---

## 二、IoC、依赖注入与 Bean 生命周期（11—18）

### 11. IoC 和 DI 是什么？

- **IoC（控制反转）**：对象创建、依赖管理等控制权由应用代码转交给容器。
- **DI（依赖注入）**：容器通过构造器、Setter 等方式将所依赖的对象交给目标对象。

```java
@Service
public class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

**推荐构造器注入**：依赖明确、便于测试、利于不可变设计，也能更早暴露循环依赖。

### 12. Bean 完整生命周期是什么？【必考】

```mermaid
flowchart TD
    A[实例化 Bean] --> B[属性注入 / populateBean]
    B --> C[Aware 回调]
    C --> D[BeanPostProcessor 初始化前]
    D --> E["@PostConstruct / InitializingBean / 自定义 init"]
    E --> F[BeanPostProcessor 初始化后]
    F --> G[就绪 / 可能返回代理对象]
    G --> H[容器关闭]
    H --> I["@PreDestroy / DisposableBean / 自定义 destroy"]
```

**注意**：这是典型 Bean 初始化与销毁的逻辑示意。实际生命周期还有 BeanFactory 后处理、提前代理引用、BeanDefinition 合并等扩展点；`prototype` Bean 的销毁通常不由容器自动完整管理。

**面试追问**：AOP 在哪一步介入？  
**答**：代理通常由相应的 BeanPostProcessor 参与创建；循环依赖时也可能经提前引用返回代理。

### 13. BeanFactory 与 ApplicationContext 有什么区别？

`BeanFactory` 提供 Bean 注册、查询和依赖管理的基本能力；`ApplicationContext` 提供更丰富的应用级能力，如事件机制、资源加载、国际化和环境支持等。

**陷阱**：“BeanFactory 一定懒加载、ApplicationContext 一定立即加载”不准确。是否预先创建 Bean，要看容器刷新过程、作用域及懒加载配置。

### 14. Spring Bean 有哪些 Scope？

| Scope | 含义 | 备注 |
|---|---|---|
| `singleton` | 容器内一个 Bean 定义对应共享实例 | 默认 |
| `prototype` | 每次向容器请求时创建新实例 | 销毁管理有限 |
| `request` | 一个 HTTP 请求内共享 | Web 环境 |
| `session` | 一个 HTTP Session 内共享 | Web 环境 |
| `application` | ServletContext 范围 | Web 环境 |

**必须掌握**：单例 Bean 不保证线程安全。若单例 Service 中存放可变请求状态，可能发生并发覆盖，应尽量保持服务无状态。

### 15. Spring 循环依赖与三级缓存原理是什么？【必考】

经典单例创建过程使用三个缓存：

| 缓存 | 保存内容 |
|---|---|
| `singletonObjects` | 初始化完成的单例 Bean |
| `earlySingletonObjects` | 提前暴露的 Bean 引用 |
| `singletonFactories` | 返回早期引用的 `ObjectFactory` |

```mermaid
flowchart TD
    A[创建 A, 尚未完成属性注入] --> B[提前暴露 A 的 ObjectFactory]
    B --> C["A 需要 B，开始创建 B"]
    C --> D[B 需要 A]
    D --> E[从缓存获取 A 的早期引用]
    E --> F[完成 B]
    F --> G[回到 A 并完成注入与初始化]
```

三级缓存的重要原因之一是支持合适的提前引用，处理可能涉及 AOP 的代理问题。

**限制**：

- 构造器循环依赖一般无法用提前暴露来解决。
- 原型 Bean 循环依赖无法靠单例三级缓存机制解决。
- Spring Boot 3.x 默认不允许循环引用；更推荐重新拆分职责，而不是打开允许循环引用的开关。

### 16. `@Autowired`、`@Resource`、`@Inject` 区别？

- `@Autowired`：Spring 注入机制，通常按类型寻找候选者，支持 `@Qualifier` / `@Primary`。
- `@Resource`：Jakarta 注解，支持名称优先的解析语义。
- `@Inject`：标准依赖注入注解，可与对应限定符配合。

**推荐**：应用核心业务依赖优先通过构造器显式注入，不依赖字段注入作为首选。

### 17. `@Component` 和 `@Bean` 区别？

- `@Component`：标注在类上，通常通过组件扫描注册。
- `@Bean`：标注在配置方法上，方法返回对象由容器管理。
- 接入第三方 SDK、需要复杂构造步骤时，`@Bean` 常更适合。

### 18. BeanFactoryPostProcessor 与 BeanPostProcessor 的区别？

| 接口 | 处理时机 | 处理目标 |
|---|---|---|
| `BeanFactoryPostProcessor` | 普通 Bean 实例化之前 | 工厂及 Bean 定义相关元数据 |
| `BeanPostProcessor` | Bean 初始化前后 | Bean 实例本身，可参与代理生成 |

**追问**：`BeanDefinitionRegistryPostProcessor` 的特殊之处？  
**答**：可以在 BeanFactory 后处理阶段进一步注册或修改 BeanDefinition。

---

## 三、AOP 与事务管理（19—27）

### 19. Spring AOP 的底层原理是什么？【必考】

Spring AOP 常通过代理对方法调用进行横切增强：

- JDK 动态代理：基于接口。
- CGLIB：创建目标类的子类代理。
- Advice：通知；Pointcut：切点；JoinPoint：连接点；Aspect：切面。

常见场景：`@Transactional`、权限校验、审计日志、耗时监控。

**关键边界**：Spring AOP 是基于 Spring Bean 代理的方法拦截，不是对 JVM 内所有方法调用织入；同类内部自调用通常绕过代理。

### 20. JDK 动态代理与 CGLIB 的区别？

| 维度 | JDK 动态代理 | CGLIB |
|---|---|---|
| 方式 | 接口代理 | 子类代理 |
| 接口要求 | 需要接口 | 不要求接口 |
| final 类 | 仍可代理接口调用 | 不能继承 final 类 |
| final 方法 | 不受子类覆盖限制 | 无法通过覆盖增强 final 方法 |
| 性能结论 | 取决于场景 | 不可一概而论 |

**追问**：`private` 方法能通过普通 Spring 代理 AOP 增强吗？  
**答**：不能像可代理的公开方法那样经由代理拦截；具体可拦截的方法可见性还受代理类型和 Spring 版本影响。

### 21. `@Transactional` 为什么不生效？【必考】

优先检查：

1. **自调用**：类内 `this.someTransactionalMethod()` 绕过代理。
2. **非 Spring 管理的对象**：直接 `new` 创建。
3. **方法不可由代理有效拦截**：例如 private/final 方法、代理限制。
4. **异常被吞掉**：事务拦截器看不到异常，未标记回滚。
5. **异常类型与回滚规则不匹配**：默认受检异常通常不回滚。
6. **错误的事务管理器或数据源**：事务未覆盖目标数据库操作。
7. **跨线程**：事务上下文通常绑定执行线程，不会自动跨 `@Async` 传播。
8. **对传播行为有误解**：例如 `SUPPORTS` 在无事务时运行。

**排查顺序**：调用入口是否经过代理 → 是否真正创建事务 → 是否同一个数据源/管理器 → 抛出什么异常 → 回滚规则。

### 22. 同类内部调用事务失效如何解决？

```java
@Service
public class OrderService {
    public void create() {
        save(); // 自调用，不会因 save 上的注解而触发代理事务
    }

    @Transactional
    public void save() {
        // 写入数据库
    }
}
```

**优先改造**：拆分为不同 Bean，通过注入的 Bean 对外调用。不要把开启 `exposeProxy` 并调用 `AopContext.currentProxy()` 作为常规设计手段，它增加了对代理机制的耦合。

### 23. Spring 事务传播行为有哪些？【必考】

| 传播行为 | 已有事务 | 没有事务 |
|---|---|---|
| `REQUIRED` | 加入当前事务 | 新建事务 |
| `REQUIRES_NEW` | 挂起当前事务，启动独立事务 | 新建事务 |
| `SUPPORTS` | 参与当前事务 | 非事务执行 |
| `MANDATORY` | 加入当前事务 | 抛异常 |
| `NOT_SUPPORTED` | 挂起当前事务，非事务执行 | 非事务执行 |
| `NEVER` | 抛异常 | 非事务执行 |
| `NESTED` | 在支持条件下使用保存点等嵌套语义 | 通常像 `REQUIRED` 一样开启事务 |

**`REQUIRES_NEW` vs `NESTED`**：

- `REQUIRES_NEW` 使用独立物理事务；外层事务挂起，内层可独立提交和回滚，可能需要额外数据库连接。
- `NESTED` 通常依赖保存点，属于同一物理事务的局部回滚能力；若外层最终回滚，内层成果也无法独立保留。是否支持取决于事务管理器和底层资源。
- 外层捕获了内层异常，并不保证外层一定能提交：加入同一事务的内部调用如果已标记全局 rollback-only，最终提交可抛 `UnexpectedRollbackException`。

### 24. `@Transactional` 默认回滚规则是什么？

默认一般对 `RuntimeException` 和 `Error` 回滚；对受检异常（checked exception）默认不回滚，除非配置或全局规则改变。

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws Exception {
    // 数据库操作
}
```

**注意**：回滚要求对应资源参与了事务；发送了外部 HTTP 请求，数据库事务回滚不会自动撤销外部接口的效果。

### 25. 事务隔离级别有哪些？

| Spring 隔离级别 | 常见数据库语义 |
|---|---|
| `DEFAULT` | 使用数据库默认级别 |
| `READ_UNCOMMITTED` | 可能读到未提交数据 |
| `READ_COMMITTED` | 防止脏读；同一事务多次读取可能不同 |
| `REPEATABLE_READ` | 可重复读；具体幻读处理依赖数据库实现 |
| `SERIALIZABLE` | 最强隔离语义之一，但代价较高 |

**面试深入**：结合 InnoDB 的 Read View、MVCC、Undo Log、间隙锁/Next-Key Lock，区别快照读与当前读；不能用简单一句“可重复读一定没有幻读”概括所有数据库实现与查询方式。

### 26. Spring 声明式事务底层调用链是什么？【必考】

```mermaid
flowchart TD
    A[外部代码调用代理 Bean] --> B[TransactionInterceptor]
    B --> C[解析事务属性]
    C --> D[TransactionManager 获取或创建事务]
    D --> E[执行目标方法]
    E --> F{执行结果}
    F -- 成功 --> G[按传播语义提交 / 恢复外层事务]
    F -- 异常 --> H[按回滚规则提交或回滚]
```

关键组件：

- `TransactionAttributeSource`：解析 `@Transactional` 属性。
- `TransactionInterceptor`：环绕事务方法调用。
- `PlatformTransactionManager`：管理阻塞式事务的获取、提交、回滚。
- `TransactionSynchronizationManager`：管理线程关联的事务资源与同步状态。

### 27. 为什么不建议在数据库事务里长时间调用远程服务？【实战】

问题：长时间持有连接和锁、降低吞吐、提高死锁和超时风险；远程成功、数据库回滚会产生跨系统不一致。

**建议方案**：

- 把本地事务缩小到必要数据库操作。
- 用 Outbox 把业务数据变化与待发送消息放在同一数据库事务中。
- 用可靠投递 + 消费幂等 + 重试 + 死信治理保障最终一致性。
- 涉及多步骤补偿时考虑 Saga；不要将消息“发送成功”等同于下游业务完成。

---

## 四、Spring MVC 与 Web 开发（28—33）

### 28. Spring MVC 请求执行流程是什么？【必考】

```mermaid
flowchart TD
    A[HTTP 请求] --> B[Servlet Filter 链]
    B --> C[DispatcherServlet]
    C --> D[HandlerMapping 定位 Handler]
    D --> E[HandlerInterceptor.preHandle]
    E --> F[HandlerAdapter 调用 Controller]
    F --> G[业务代码 / Service]
    G --> H[返回值处理器 / HttpMessageConverter]
    H --> I[HTTP Response]
    F -.异常.-> J[HandlerExceptionResolver]
    J --> H
```

**核心对象**：`DispatcherServlet`、`HandlerMapping`、`HandlerAdapter`、`HandlerMethodArgumentResolver`、`HttpMessageConverter`、`HandlerExceptionResolver`。

**追问**：`@RequestBody` JSON 反序列化在哪里做？  
**答**：通常通过参数解析器和 `HttpMessageConverter` 完成，常见 JSON 实现由 Jackson 提供。

### 29. Filter、Interceptor、AOP 区别？

| 维度 | Filter | HandlerInterceptor | Spring AOP |
|---|---|---|---|
| 层次 | Servlet | Spring MVC | Spring Bean 代理 |
| 覆盖范围 | Servlet 请求链 | MVC Handler | 被代理的目标方法 |
| 常见场景 | CORS、安全过滤、请求包装 | MVC 参数、审计、请求耗时 | 事务、方法权限、日志 |

**易错点**：Spring Security 常通过 Servlet Filter 链发挥作用；并非所有请求都会进入某个特定的 MVC Interceptor。

### 30. `@Controller` 与 `@RestController` 区别？

`@RestController` 相当于 `@Controller + @ResponseBody`。方法返回对象时通常经过消息转换器写入 HTTP 响应；`@Controller` 常用于需要视图解析的 MVC 场景。

### 31. 如何进行全局异常处理？

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> badRequest(
            IllegalArgumentException ex) {
        return ResponseEntity.badRequest()
                .body(Map.of("code", "BAD_REQUEST", "message", ex.getMessage()));
    }
}
```

**工程规范**：定义统一错误码；预期业务异常与系统异常分开；日志避免重复记录；不要把 SQL、密钥、内部堆栈直接返回给客户端。

### 32. 什么是 CORS？如何配置？

CORS 用于浏览器跨源资源访问控制。要理解浏览器预检 `OPTIONS`、`Access-Control-Allow-Origin`、`Access-Control-Allow-Credentials` 等概念。

通常使用 `@CrossOrigin`、`WebMvcConfigurer` 或 Spring Security 的 CORS 配置。

**陷阱**：携带凭证的 CORS 请求不应将允许来源简单设置为通配符 `*`；还需要协调安全过滤链与预检请求。

### 33. Spring MVC 与 WebFlux 有什么区别？

- MVC：以 Servlet 模型为基础，普通同步请求常占用工作线程。
- WebFlux：响应式 Web 栈，提供非阻塞处理模型与背压相关抽象。

**重要误区**：使用 `Mono` / `Flux` 不意味着 JDBC 等阻塞操作自动非阻塞；阻塞操作放在事件循环线程上反而会导致严重性能问题。技术选型应依据依赖栈、吞吐模型、团队成熟度和可观测性。

---

## 五、异步、线程池与定时任务（34—38）

### 34. `@Async` 原理与失效原因？

通过异步方法拦截器把目标方法执行提交给配置的 Executor。

常见前提：

```java
@EnableAsync
@Configuration
public class AsyncConfig { }
```

```java
@Service
public class ReportService {
    @Async("businessExecutor")
    public CompletableFuture<String> generate() {
        return CompletableFuture.completedFuture("ok");
    }
}
```

**高频追问**：

- 同类自调用通常绕过代理。
- `void` 异步方法异常无法通过 Future 直接感知，应配置异常处理器或改用可感知结果的返回类型。
- 普通线程绑定事务上下文不会自动传播到新线程。
- ThreadLocal、日志 MDC、安全上下文需采用适当的上下文传播策略。

### 35. `@Async` 与 `CompletableFuture` 区别？

`@Async` 是 Spring 方法级异步执行能力；`CompletableFuture` 是 JDK 异步编排与结果组合 API。

常用 `CompletableFuture` 操作：`thenApply`、`thenCompose`、`thenCombine`、`allOf`、`exceptionally`、`handle`。

**面试加分**：说明默认执行器、指定线程池、任务超时、异常传播与有界并发的问题。

### 36. Spring Boot 线程池怎么配置和调优？【高频】

```java
@Configuration
public class ExecutorConfig {

    @Bean("businessExecutor")
    public ThreadPoolTaskExecutor businessExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(32);
        executor.setQueueCapacity(200);
        executor.setKeepAliveSeconds(60);
        executor.setThreadNamePrefix("biz-");
        executor.setRejectedExecutionHandler(
                new ThreadPoolExecutor.AbortPolicy());
        executor.initialize();
        return executor;
    }
}
```

**关键机制**（常规 `ThreadPoolExecutor`）：

1. 线程数小于 `corePoolSize`，优先新建核心线程。
2. 达到核心线程数后，任务通常优先进入工作队列。
3. 队列满后，继续创建线程直到 `maximumPoolSize`。
4. 线程数已达最大且队列满时，触发拒绝策略。

**所以**：最大线程数设置 32，但队列一直没满，线程数可能长期停留在 8。

**调优维度**：CPU 核数、任务中阻塞/计算比例、依赖连接池容量、队列延迟、P95/P99、拒绝率。不能单靠增加线程数提升吞吐。

### 37. `@Scheduled` 分布式部署有什么问题？

如果多个应用实例都启用了同一 `@Scheduled` 方法，通常每个实例都会调度该方法，导致重复执行。

方案：数据库租约、Quartz 集群、外部任务调度平台，或带续期/失效检测的分布式协调。关键业务需配合幂等和可恢复任务状态。

**追问**：分布式锁能保证 exactly-once 吗？  
**答**：不能单独保证；进程暂停、网络分区、锁过期和重试都可能导致重复执行，要通过业务幂等、唯一约束、Fencing Token 等进行防护。

### 38. `fixedRate`、`fixedDelay`、`cron` 有什么不同？

| 类型 | 语义 |
|---|---|
| `fixedRate` | 按固定频率安排任务执行 |
| `fixedDelay` | 上次执行结束后再等待指定间隔 |
| `cron` | 按日历表达式触发 |

需要结合调度器线程池和实际任务耗时判断会不会并发/积压；不要把所有调度场景都认为具有相同的重叠执行行为。

---

## 六、缓存、安全与可观测性（39—43）

### 39. Spring Cache 与 Redis 如何配合？

常见注解：

- `@Cacheable`：先查缓存，未命中时执行方法并缓存结果。
- `@CachePut`：执行方法并更新对应缓存项。
- `@CacheEvict`：按规则移除缓存项。

**关键挑战**：

1. 缓存穿透：查询不存在的 Key，可用参数校验、空值缓存、布隆过滤器等。
2. 缓存击穿：热点 Key 同时失效，可用互斥重建、逻辑过期或预热。
3. 缓存雪崩：大量 Key 集中失效，可用 TTL 随机化、多级保护、限流降级。
4. 缓存一致性：更新数据库后删除缓存是常见方案，但仍需分析并发竞态；对于强一致要求，应以数据库事务和业务约束为最终裁决。

### 40. Spring Security + JWT 鉴权流程是什么？

```mermaid
flowchart LR
    A[HTTP 请求携带 Token] --> B[SecurityFilterChain]
    B --> C[认证过滤器解析 Token]
    C --> D[验证签名/有效期/声明]
    D --> E[建立 Authentication]
    E --> F[授权决策]
    F --> G[Controller]
```

**概念区分**：认证 Authentication 确认“是谁”；授权 Authorization 确认“能做什么”。

**面试追问**：JWT 如何退出登录？  
**答**：JWT 天然不便即时撤销，可考虑短 Access Token + Refresh Token 轮换、撤销状态/版本号、服务端会话状态等，需要权衡有状态成本与撤销时效。

### 41. 怎么实现接口幂等？【实战】

常见策略：

- 唯一请求号/业务键 + 数据库唯一索引。
- 幂等状态表：`PROCESSING`、`SUCCEEDED`、`FAILED`，并定义超时恢复语义。
- 数据库条件更新，如库存扣减的原子条件。
- 可靠消息消费：唯一业务事件 ID + 幂等消费记录。

**核心观点**：不要将一次 Redis 分布式锁当作最终业务幂等保障；锁负责协调，数据约束和状态机负责业务效果的正确性。

### 42. Actuator 有哪些端点？

| 端点 | 作用 |
|---|---|
| `/actuator/health` | 健康检查 |
| `/actuator/metrics` | 指标查询 |
| `/actuator/prometheus` | 导出 Prometheus 格式指标（需相关依赖） |
| `/actuator/beans` | 查看 Bean |
| `/actuator/conditions` | 自动配置条件报告 |
| `/actuator/threaddump` | 线程转储 |

**注意**：并非所有端点默认对外暴露；要按版本、依赖和配置核对其可用性。生产环境严格限制敏感端点访问。

### 43. Spring Boot 应用 CPU 高、内存高、接口慢怎么排查？【必考】

**CPU 高**：

1. 识别是系统级还是进程级 CPU 高，并看用户态/系统态占比。
2. 查看线程情况（如 `top -H -p PID`），关联 Java 线程堆栈。
3. 用 JFR/async-profiler 等定位热点与锁竞争。
4. 核对 GC、异常日志、重试风暴、正则回溯、死循环等原因。

**内存高**：

1. 区分 JVM Heap、Metaspace、Direct Memory、线程栈与容器 RSS。
2. 查看 GC 次数、暂停时间、对象存活趋势。
3. 用安全可控的 Heap Dump / JFR 分析引用链。
4. 检查无界缓存、队列、ThreadLocal、请求体和大对象。

**接口慢**：

1. 先查 QPS、P95/P99、错误率、超时和线程池队列。
2. 用 Trace ID 追踪 DB、Redis、HTTP/RPC 耗时分布。
3. 结合慢 SQL、索引、连接池等待、锁与 GC 判断瓶颈。
4. 先止损（限流/降级/隔离），再做根因修复与回归验证。

---

## 七、架构设计与生产排障（44—50）

### 44. Spring Boot 启动慢如何优化？

**定位优先**：分析类加载、自动配置、Bean 初始化、外部依赖连接、启动期数据预热、数据库迁移等耗时。

可使用 `ApplicationStartup`、JFR、启动日志与容器指标定位。优化包括减少不必要的 Starter、精简组件扫描、避免启动阶段远程阻塞、合理延迟非关键任务。不要在未测量前盲目启用全局懒加载。

### 45. Spring Boot 如何优雅停机？

目标：停止接受新请求，等待进行中的请求结束，安全停止消费者、任务线程池，关闭数据库与网络资源。

例如（是否适用需与 Boot 版本及 WebServer 配置核对）：

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

**生产追问**：Kubernetes `terminationGracePeriodSeconds`、Readiness 健康探针和负载均衡摘流如何配合？应避免在仍有流量进入时直接强杀进程。

### 46. Spring Boot 如何防止高并发超卖？【实战】

**典型数据库原子扣减**：

```sql
UPDATE inventory
SET available = available - :qty
WHERE sku_id = :sku_id
  AND available >= :qty;
```

检查受影响行数，**1 行** 表示扣减成功，**0 行** 表示条件不满足或目标不存在。

进一步实现：订单唯一键、事务边界、幂等令牌、限流排队、库存预占与超时释放。不要依赖“先 SELECT 看库存、再 UPDATE”而不考虑并发竞态。

### 47. 多实例定时任务如何只由一个实例执行？

可以使用数据库租约、Quartz 集群或任务调度平台进行执行者协调。

**高阶问题**：如果 A 获得锁后发生长时间 GC Pause，租约过期后 B 开始执行，而 A 恢复后继续写入，如何避免旧执行者破坏数据？

回答：引入**单调递增的 Fencing Token**，下游持久化层对过期 token 拒绝写入；同时设计幂等状态机和故障恢复。单纯“续约成功”不是所有故障下的充分保障。

### 48. Spring Boot 多数据源事务如何管理？

每个数据库 DataSource 通常对应相关事务管理器，`@Transactional(transactionManager = "...")` 可选择管理器。

**陷阱**：两个独立本地事务并不自动构成真正原子的分布式事务。跨库强原子性可评估 XA/JTA 等机制；一般微服务场景则根据业务设计 Outbox、Saga 或其他最终一致性方案。

### 49. 如何构建全链路可观测性？

推荐“三大支柱”：

- **Metrics**：QPS、错误率、P50/P95/P99、JVM、线程池、连接池、消息堆积。
- **Logs**：结构化日志、请求关联 ID、异常分级、重要业务事件。
- **Traces**：Span、Trace ID、跨服务依赖和耗时归因。

常用生态：Micrometer、OpenTelemetry、Prometheus、Grafana、Tempo/Jaeger 等。

**实战**：设定 SLO 与错误预算，优先对用户影响和服务异常告警，避免仅靠 CPU 百分比产生大量低价值告警。

### 50. 如何设计高可用 Spring Boot 系统？【架构题】

按层回答：

1. **应用层**：无状态、多副本、负载均衡、就绪检查、优雅发布。
2. **流量层**：超时、限流、熔断、降级、负载保护。
3. **数据层**：数据库备份恢复、主备切换、复制延迟、连接池保护。
4. **消息层**：持久化、确认、重试、死信、幂等消费。
5. **一致性层**：事务边界、去重、状态机、Outbox、补偿。
6. **运维层**：监控告警、容量评估、混沌演练、故障恢复预案。

**面试总结**：多部署几个 Spring Boot 实例只能提高应用层可用性，并不自动解决数据库高可用、状态一致性、异地容灾或业务重复执行。

---

## 八、高频追问与面试速记

### 1. 核心知识对照表

| 考点 | 30 秒结论 | 深挖关键词 |
|---|---|---|
| 自动配置 | 导入候选配置 + 条件匹配 + 注册 Bean | `AutoConfigurationImportSelector`、`AutoConfiguration.imports` |
| IoC/DI | 容器管理对象及依赖 | 构造器注入、BeanDefinition |
| 生命周期 | 实例化→注入→初始化→后处理→销毁 | `BeanPostProcessor`、`@PostConstruct` |
| 循环依赖 | 通过早期引用解决部分单例依赖 | 三级缓存、代理、构造器限制 |
| AOP | 基于代理完成横切增强 | JDK/CGLIB、自调用 |
| 事务 | 代理拦截器 + TransactionManager | 传播、隔离、rollback-only |
| Web 请求 | `DispatcherServlet` 分发到 Handler | 解析器、Adapter、Converter |
| 异步 | 通过 Executor 提交任务 | 线程池、上下文传播、异常 |
| 缓存 | 降低重复访问成本 | 穿透、击穿、雪崩、一致性 |
| 安全 | Filter 链执行认证授权 | Token、鉴权、权限、撤销 |
| 排障 | 从症状和指标定位瓶颈 | Thread Dump、JFR、Trace、慢 SQL |
| 高可用 | 应用、数据、消息、业务一致性分层建设 | 幂等、熔断、租约、Fencing Token |

### 2. 面试官最容易追加的 15 个问题

1. 为什么 `@Transactional` 同类调用会失效？
2. `REQUIRED` 内层异常被捕获，外层提交为什么可能抛 `UnexpectedRollbackException`？
3. `REQUIRES_NEW` 为什么可能耗尽数据库连接池？
4. 为什么开启 `@Async` 后原有事务不会自动传播？
5. Spring 三级缓存为什么不是两级？
6. Spring Boot 为什么可以做到“引入依赖就自动装配”？
7. Starter 和 AutoConfiguration 是不是同一个概念？
8. 为什么 `maxPoolSize` 配得很大，线程数却不增长？
9. 单例 Service 是否线程安全？
10. Filter、Interceptor、AOP 谁先执行、谁能拦截哪些请求？
11. WebFlux 用了响应式类型后是否天然不会阻塞？
12. 更新数据库后删除缓存是否绝对保证强一致？
13. Redis 锁过期后，旧线程恢复执行怎样保证安全？
14. 为什么数据库的唯一约束比单纯“分布式锁防重复”更可靠？
15. 线上 P99 延迟飙升但 CPU 不高，可能是什么原因？

### 3. 建议复习顺序

- **第一轮（基础）**：1—18，先把自动配置、容器和生命周期讲通。
- **第二轮（核心）**：19—33，重点梳理动态代理、事务和 MVC 请求链。
- **第三轮（并发）**：34—41，掌握线程池、分布式调度、缓存和幂等。
- **第四轮（架构）**：42—50，以真实生产案例练习诊断与设计。

### 4. 自测清单

- [ ] 能不看笔记画出自动配置流程图。
- [ ] 能解释 Bean 生命周期以及三级缓存的使用条件。
- [ ] 能写出 7 种事务传播行为的区别。
- [ ] 能解释事务自调用、异常回滚、跨线程三个常见陷阱。
- [ ] 能画出 DispatcherServlet 请求链路。
- [ ] 能分析线程池队列、最大线程数、拒绝策略之间的关系。
- [ ] 能解释 Redis 缓存常见故障及一致性边界。
- [ ] 能设计接口幂等、库存条件扣减和可靠消息处理流程。
- [ ] 能针对 CPU、内存、延迟异常给出排查顺序。
- [ ] 能解释为什么租约锁还需要 Fencing Token 和下游校验。

---

## 九、参考资料

> 以下是可供深入核对的官方文档入口。版本升级时，优先查阅与你的项目版本一致的文档。

- Spring Boot Reference: https://docs.spring.io/spring-boot/reference/
- Spring Framework Reference: https://docs.spring.io/spring-framework/reference/
- Spring Framework Transaction Management: https://docs.spring.io/spring-framework/reference/data-access/transaction.html
- Spring Framework Core Container: https://docs.spring.io/spring-framework/reference/core/beans.html
- Spring MVC: https://docs.spring.io/spring-framework/reference/web/webmvc.html
- Spring Security Reference: https://docs.spring.io/spring-security/reference/
- Spring Boot Actuator: https://docs.spring.io/spring-boot/reference/actuator/

---

**面试回答模板**：先用一段话讲清结论，再画出核心调用链，指出一个容易出错的边界，最后结合高并发/线上问题说出排查或改进办法。
