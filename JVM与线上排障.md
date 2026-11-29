# JVM 核心原理、GC 演进与线上排障笔记（P6+ / P7 版）

> **内容范围**：运行时数据区与对象内存布局、类加载与双亲委派、GC 算法与 G1 / Generational ZGC 深度原理、安全点与 JIT 编译、容器化（Docker/K8s）JVM 参数基线、线上故障排查 SOP（CPU 飙高 / OOM / Full GC / 死锁 / 堆外内存泄漏）、高频面试追问与 60 秒速答。
>
> **适用基线（2026）**：**OpenJDK 21 LTS（兼顾 17 LTS 与 25 LTS 演进）**、HotSpot JVM；容器化部署（Linux cgroups v2 + Kubernetes）。文中主动纠偏 JDK 8 时代的过时八股，并在关键差异处标注 JDK 8/11/17/21 演进关系。
>
> **定位**：原理深挖 + 生产排障闭环。面试中不仅要答出“内存分几块、GC 有哪几种”，更要能讲清**故障现象 → 指标证据 → 根因定位 → 止血与根治**。
>
> **图表说明**：所有结构图、流程图均采用 Mermaid，请在支持 Mermaid 的编辑器（VS Code、Obsidian、GitHub 等）中查看。

---

## 目录

1. [总览：JVM 执行与内存全局视角](#1-总览jvm-执行与内存全局视角)
2. [版本提醒：必须纠正的 JDK 8 旧八股](#2-版本提醒必须纠正的-jdk-8-旧八股)
3. [运行时数据区与对象内存布局](#3-运行时数据区与对象内存布局)
4. [类加载机制与双亲委派](#4-类加载机制与双亲委派)
5. [垃圾回收基础：对象存活判定与核心算法](#5-垃圾回收基础对象存活判定与核心算法)
6. [现代垃圾收集器：G1 与 Generational ZGC 深度对比](#6-现代垃圾收集器g1-与-generational-zgc-深度对比)
7. [STW、安全点（Safepoint）与 JIT 编译](#7-stw安全点safepoint与-jit-编译)
8. [容器化与生产级 JVM 调优基线](#8-容器化与生产级-jvm-调优基线)
9. [线上排障实战手册（SOP）](#9-线上排障实战手册sop)
10. [高频面试题与深挖追问](#10-高频面试题与深挖追问)
11. [60 秒标准速答与官方参考资料](#11-60-秒标准速答与官方参考资料)

---

## 阅读指南：三遍阅读法

- **第一遍建骨架**：读第 `1、2、3、5、6` 章，分清“线程私有 vs 共享”“堆内 vs 堆外”“G1 vs ZGC”的核心边界。
- **第二遍练面试**：精读第 `4、6、7、10` 章，重点掌握**为什么这样设计、代价是什么、什么情况下会退化**（如 G1 退化为 Full GC、ZGC 内存分配停顿、Safepoint 导致的长时间 STW）。
- **第三遍抓实战**：把第 `8、9` 章的排障命令（`jcmd`、JFR、Arthas、MAT、NMT）和容器内存计算模型吃透，面试时结合自己真实线上排查经历讲出来。

---

## 1. 总览：JVM 执行与内存全局视角

> **本章先懂**：JVM 本质上是**一套字节码执行引擎 + 自动内存管理系统**。线上大多数所谓“JVM 问题”，根源都在**对象分配速率、引用生命周期、堆外/原生内存失控、或业务代码触发了不合理的并发/阻塞**，调参只是止血与适配，代码与架构才是根治。

**图 1｜从 `.java` 源码到 HotSpot 运行时与原生内存全景**

```mermaid
flowchart LR
    A[".java 源码"] -->|javac| B[".class 字节码"]
    B --> C["类加载子系统<br/>加载 → 链接 → 初始化"]
    C --> D["运行时数据区"]
    subgraph D["JVM 运行时数据区"]
        direction TB
        subgraph S["线程共享"]
            H["Java Heap 堆<br/>对象实例 / 数组"]
            M["Metaspace 元空间<br/>类元数据（本地内存）"]
        end
        subgraph P["线程私有"]
            VS["虚拟机栈 / 栈帧"]
            NS["本地方法栈"]
            PC["程序计数器"]
        end
    end
    D --> E["执行引擎<br/>解释器 + C1/C2 JIT + GC"]
    E --> F["OS 原生内存（Native Memory）<br/>DirectBuffer / 线程栈 / CodeCache / JNI"]
```

先建立 6 个核心直觉，后面所有章节都是在展开它们：

| 核心问题 | 关键机制 | 一句话直觉 |
|---|---|---|
| 字节码怎么变快？ | 解释执行 + 分层 JIT（C1/C2） | 热点代码编译成机器码缓存到 CodeCache，冷代码解释执行省启动时间 |
| 对象怎么安全分配？ | TLAB + 指针碰撞 / 空闲列表 | 每个线程在 Eden 领一小块私有区域（TLAB）无锁分配，避免多线程争抢 |
| 怎么知道谁是垃圾？ | 可达性分析 + 三色标记 + 屏障 | 从 GC Roots 出发，配合写屏障/读屏障实现并发标记不漏标 |
| 为什么 GC 会卡顿？ | STW + Safepoint | 需要冻结对象图或同步根集合；卡顿有时不是 GC 慢，而是等线程到达安全点慢 |
| 容器内存为什么爆了但堆没满？ | RSS = Heap + Metaspace + Direct + ThreadStack + CodeCache + GC 自身 | `-Xmx` 只管 Java 堆，不管堆外内存和线程栈 |
| 怎么排查线上故障？ | JFR / `jcmd` / Arthas / MAT / NMT | 先保现场（dump/指标），再分诊（CPU/堆/堆外/线程），切忌盲目重启 |

---

## 2. 版本提醒：必须纠正的 JDK 8 旧八股

面试官非常喜欢用这些演进点判断你是一直停留在 JDK 8 背书，还是真的关注现代 JVM：

1. **CMS 已被彻底移除**：CMS 在 JDK 9 废弃，**JDK 14 已正式移除**。JDK 9+ 默认收集器是 **G1**，JDK 17/21 生产大内存低延迟场景主流是 **G1** 与 **Generational ZGC**（JDK 21 引入分代 ZGC，JDK 23+ 默认开启分代模式）。不要再说“线上一般用 ParNew + CMS”。
2. **永久代（PermGen）早已成为历史**：JDK 8 起已用 **Metaspace（元空间，使用本地内存）** 替代 PermGen；**字符串常量池（StringTable）和静态变量**早在 JDK 7 就已移到 **Java 堆**中。
3. **GC 日志参数彻底变了**：JDK 9+ 引入统一日志框架（JEP 158），`-XX:+PrintGCDetails`、`-XX:+PrintGCDateStamps` 等 JDK 8 参数已废弃/移除，现代写法是 `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=50m`。
4. **容器内存感知**：JDK 8u191+ 和 JDK 11/17/21 默认支持 cgroups（JDK 15+ 完整支持 cgroups v2），容器环境下应优先使用 `-XX:MaxRAMPercentage=70.0`（或根据堆外需求调整），而非写死宿主机内存。
5. **偏向锁已废弃并默认关闭**：JDK 15 起偏向锁（Biased Locking）被标记为废弃且默认禁用，JDK 18+ 已移除大部分偏向锁路径。面试回答 `synchronized` 锁升级时，必须主动补充“**JDK 15+ 已默认禁用偏向锁，实际通常直接走无锁 → 轻量级锁 → 重量级锁**”。
6. **排查工具升级**：不要只说 `jstat`、`jmap`、`jstack`；现代生产首选 **`jcmd`**（官方一站式诊断命令）、**JFR（JDK Flight Recorder，低开销持续采样，开销通常 < 1%）** 和 **Arthas**。

---

## 3. 运行时数据区与对象内存布局

> **本章先懂**：分清**哪些区域会发生 OOM**、**哪些区域在堆外**，以及**一个 Java 对象在内存里到底长什么样**。

### 3.1 运行时数据区对照表

| 区域 | 线程共享 | 存储内容 | 常见异常 | 关键注意点 |
|---|---|---|---|---|
| **程序计数器（PC）** | 私有 | 当前线程执行的字节码行号指示器 | **唯一不会 OOM** | 执行 Native 方法时值为 `Undefined` |
| **Java 虚拟机栈** | 私有 | 栈帧（局部变量表、操作数栈、动态链接、方法返回地址） | `StackOverflowError` / `OutOfMemoryError` | 栈深度超限抛 SOF；多线程创建时无法申请栈内存抛 OOM（`-Xss` 控制单线程栈大小） |
| **本地方法栈** | 私有 | Native 方法服务 | SOF / OOM | HotSpot 中与虚拟机栈合并实现 |
| **Java 堆（Heap）** | 共享 | 对象实例、数组、字符串常量池、静态变量 | `OOM: Java heap space` / `GC overhead limit exceeded` | GC 主战场；物理上可不连续，逻辑连续 |
| **元空间（Metaspace）** | 共享 | 类元信息、运行时常量池、字段/方法描述 | `OOM: Metaspace` | 位于**本地内存**；默认无上限，**生产必须配置 `-XX:MaxMetaspaceSize`** 防动态代理/反射/Groovy 脚本打爆宿主机内存 |
| **直接内存（Direct Memory）** | 共享（非规范区） | NIO `ByteBuffer.allocateDirect`、Netty 堆外池 | `OOM: Direct buffer memory` | 受 `-XX:MaxDirectMemorySize` 限制（未设置时默认约等于 `-Xmx`），依赖 `Cleaner`/Full GC 回收 |

### 3.2 HotSpot 对象内存布局

一个对象在堆中由三部分组成：**对象头（Header） + 实例数据（Instance Data） + 对齐填充（Padding，按 8 字节对齐）**。

```mermaid
flowchart LR
    subgraph OBJ["Java 对象内存布局（按 8 字节对齐）"]
        direction LR
        subgraph H["对象头 Header"]
            MW["Mark Word (8B)<br/>HashCode / GC分代年龄 / 锁状态"]
            KP["Klass Pointer (4B 压缩 / 8B)<br/>指向方法区类元数据"]
        end
        D["Instance Data 实例数据<br/>按字段宽度重排减少空洞"]
        P["Padding 对齐填充<br/>补齐至 8 字节倍数"]
    end
```

- **指针压缩（`-XX:+UseCompressedOops`）**：64 位 JVM 在堆小于 **32GB** 时默认开启，将对象引用和 Klass 指针从 8 字节压缩到 4 字节，显著节省内存并提高 CPU Cache 命中率。
  - **生产踩坑**：不要把堆配成 `33GB` 或 `36GB`！超过 32GB 指针压缩失效，实际可用对象容量反而可能不如 `31GB`。
- **数组对象头**：额外多一个 4 字节的 `Array Length` 字段。

### 3.3 对象的创建与内存分配细节

1. **类加载检查** → 2. **分配内存**（指针碰撞 Bump the Pointer vs 空闲列表 Free List）→ 3. **零值初始化** → 4. **设置对象头** → 5. **执行 `<init>` 构造方法**。
- **并发分配如何保证安全？**
  - **TLAB（Thread Local Allocation Buffer）**：默认开启，每个线程在 Eden 预先申请一小块私有缓冲区，分配只需移动线程内指针，无锁极快。TLAB 用完或对象太大时，才走 CAS + 失败重试在共享区分配。
- **逃逸分析（Escape Analysis）与栈上分配**：
  - C2 JIT 编译器如果分析出对象不会逃逸出方法，可能触发 **标量替换（Scalar Replacement）**——根本不在堆上创建对象，而是把对象字段拆成局部变量放在栈帧/寄存器里，从根源上消除 GC 压力。

---

## 4. 类加载机制与双亲委派

> **本章先懂**：类加载决定“一个类从哪来、何时初始化、两个同名类是不是同一个类”。理解双亲委派的核心不是背定义，而是讲清**沙箱安全**与**为什么 SPI/Tomcat/热部署必须打破它**。

### 4.1 类的生命周期

```mermaid
flowchart LR
    A["Loading 加载<br/>读取字节码流生成 Class 对象"] --> B["Verification 验证<br/>文件格式/元数据/字节码/符号引用"]
    B --> C["Preparation 准备<br/>static 变量赋零值<br/>static final 常量直接赋值"]
    C --> D["Resolution 解析<br/>符号引用 → 直接引用"]
    D --> E["Initialization 初始化<br/>执行 <clinit> 静态代码块与赋值"]
    E --> F["Using 使用"]
    F --> G["Unloading 卸载<br/>类实例全回收 + ClassLoader 回收 + Class 无引用"]
```

**高频易错点**：
- `static int a = 123;` 在**准备阶段** `a = 0`，到**初始化阶段**才变成 `123`。
- `static final int b = 123;`（编译期常量）在**准备阶段**直接赋值为 `123`。
- **不会触发类初始化的被动引用**：通过子类引用父类的静态字段（只初始化父类）、定义对象数组 `User[] arr = new User[10]`、引用编译期常量 `static final`。

### 4.2 双亲委派模型（JDK 9+ 模块化演进）

- **层级（JDK 9+）**：
  1. `Bootstrap ClassLoader`（C++ 实现，加载 `java.base` 等核心模块）
  2. `Platform ClassLoader`（原 `ExtClassLoader` 演进，加载平台模块）
  3. `Application ClassLoader`（加载用户 Classpath / Modulepath）
  4. 自定义 `ClassLoader`（继承 `ClassLoader`，推荐重写 `findClass()` 而非 `loadClass()` 以保留委派）
- **核心价值**：
  1. **避免类重复加载**；
  2. **沙箱安全**：防止用户伪造 `java.lang.String` 篡改核心库。
- **如何判断两个类相等？**：必须由**同一个类加载器实例**加载的**同一个全限定类名**。

### 4.3 哪些场景必须“打破”双亲委派？（高频必考）

| 场景 | 为什么必须打破 | 实现方式 |
|---|---|---|
| **JDBC / SPI 机制** | `DriverManager` 由 Bootstrap 加载，但它需要加载厂商实现的 `com.mysql.cj.jdbc.Driver`（位于 Classpath），父加载器看不到子加载器的类 | 使用**线程上下文类加载器（TCCL：`Thread.currentThread().getContextClassLoader()`）**反向委派给 AppClassLoader |
| **Tomcat Web 容器** | 同一个 Tomcat 部署多个 WAR 应用，不同应用可能依赖不同版本的 Spring/Jackson，需要隔离；同时共享类库要复用 | `WebAppClassLoader` 优先自己加载应用目录（`/WEB-INF/classes`、`/WEB-INF/lib`），找不到再委派给父加载器（核心 `java.*` 仍先委派防篡改） |
| **OSGi / 热部署 / Arthas / 插件化框架** | 模块间网状依赖或动态卸载替换类，线性树状委派无法满足 | 自定义类加载器独立隔离，卸载旧 ClassLoader 实例实现热替换 |

---

## 5. 垃圾回收基础：对象存活判定与核心算法

> **本章先懂**：GC 解决三个问题——**谁是垃圾（标记）**、**怎么腾地方（回收/整理）**、**怎么在业务线程同时修改引用时不漏标（并发安全）**。

### 5.1 对象存活判定与引用类型

- **可达性分析（Reachability Analysis）**：从 **GC Roots** 出发沿引用链遍历，不可达则判定为可回收（解决引用计数的循环引用问题）。
  - **典型 GC Roots**：虚拟机栈/本地方法栈中引用的对象、方法区静态属性/常量引用的对象、被 `synchronized` 持有的锁对象、JVM 内部对象（基本类型 Class、系统类加载器）、跨代/跨区引用（Remembered Set）。
- **四种引用（面试常考场景映射）**：
  - **强引用（Strong）**：永不回收，宁愿 OOM。
  - **软引用（Soft）**：内存不足即将 OOM 前回收（适合内存敏感缓存，但生产大流量缓存慎用，容易引发 GC 抖动）。
  - **弱引用（Weak）**：只要发生 GC 就回收（`ThreadLocalMap` 的 Entry Key、`WeakHashMap`）。
  - **虚引用（Phantom）**：无法通过它获取对象，唯一作用是在对象被回收时收到队列通知，用于清理堆外资源（JDK 9+ `java.lang.ref.Cleaner` 底层）。

### 5.2 三大基础算法对比

| 算法 | 优点 | 缺点 | 典型应用 |
|---|---|---|---|
| **标记-清除（Mark-Sweep）** | 实现简单、不移动对象 | 产生内存碎片、大对象可能触发提前 Full GC | CMS（老年代） |
| **标记-复制（Mark-Copy）** | 无碎片、分配极快（指针碰撞） | 空间利用率低（需预留复制区） | 新生代（Eden + Survivor）、G1 Region 转移 |
| **标记-整理（Mark-Compact）** | 无碎片、空间利用率高 | 移动对象并更新引用，STW 开销大 | Parallel Old、G1 Full GC 退化、ZGC 并发转移 |

### 5.3 并发标记核心难题：三色标记与漏标（P7 高频）

并发标记期间业务线程仍在修改对象引用图，把对象分为三色：
- **白色**：尚未访问（标记结束仍为白色 → 垃圾）。
- **灰色**：已访问本身，但子节点尚未遍历完。
- **黑色**：本身和子节点都已遍历完（安全存活）。

**漏标（把存活对象误当垃圾回收，导致致命数据损坏）的两个充要条件同时满足**：
1. 赋值器插入了一条从**黑色对象**到**白色对象**的新引用；
2. 赋值器删除了所有从**灰色对象**到该**白色对象**的直接或间接引用。

**打破任一条件即可保证并发标记正确**：

| 解决方案 | 打破哪个条件 | 实现手段 | 代表收集器 |
|---|---|---|---|
| **增量更新（Incremental Update）** | 打破条件 1 | 写屏障记录黑色 → 白色的新引用，重新标记阶段以黑色对象为根重扫 | CMS |
| **原始快照（SATB, Snapshot At The Beginning）** | 打破条件 2 | 写屏障记录灰色 → 白色被删除前的旧引用，按标记开始时的快照继续遍历（可能产生少量浮动垃圾，下次回收） | **G1** |
| **读屏障 + 染色指针（Load Barrier + Colored Pointers）** | 读时自愈 | 访问引用时由读屏障拦截修正，支持并发标记与并发转移 | **ZGC** |

---

## 6. 现代垃圾收集器：G1 与 Generational ZGC 深度对比

> **本章先懂**：JDK 17/21 面试的核心不再是 CMS vs Parallel，而是 **G1 的工作机制与退化坑点**，以及 **ZGC（特别是 JDK 21 分代 ZGC）为何能把停顿压到亚毫秒级**。

### 6.1 G1（Garbage-First）核心原理

- **内存布局**：逻辑分代、物理分区。堆被划分为若干等大的 **Region**（1MB~32MB，2 的幂，目标约 2048 个）。每个 Region 动态扮演 Eden、Survivor、Old 或 **Humongous（大对象区，大小超过 Region 50% 的对象直接进这里）**。
- **Remembered Set（RSet）与 Card Table**：每个 Region 维护 RSet，记录“谁引用了我”，避免 Young GC 时扫描整个老年代。代价是写屏障开销和额外的内存占用（通常占堆的 5%~20%）。
- **核心回收类型**：
  1. **Young GC**：只回收 Eden + Survivor，STW，多线程并行复制。
  2. **Mixed GC**：当老年代占用达到 `InitiatingHeapOccupancyPercent`（IHOP，默认 45%，JDK 9+ 自动自适应调整）时触发并发标记，随后在停顿预算（`-XX:MaxGCPauseMillis`，默认 200ms）内，优先挑**垃圾最多（Garbage-First）**的老年代 Region 与年轻代一起回收。
  3. **Full GC（退化警报！）**：G1 正常运行时应尽量避免 Full GC。一旦触发，JDK 10+ 虽已多线程并行执行标记-整理，但停顿仍可能达到秒级甚至十几秒。

**图 2｜G1 并发标记与 Mixed GC 周期**

```mermaid
flowchart LR
    A["Young GC 正常运转"] -->|老年代占比触达 IHOP| B["Initial Mark 初始标记<br/>借道 Young GC（STW）"]
    B --> C["Concurrent Mark 并发标记<br/>与业务线程并行（SATB）"]
    C --> D["Remark 最终标记<br/>处理 SATB 缓冲区（短 STW）"]
    D --> E["Cleanup 清理<br/>统计各 Region 回收价值（短 STW）"]
    E --> F["Mixed GC（多轮）<br/>回收年轻代 + 高价值老年代 Region"]
    F -->|对象分配过快 / 疏散失败| G["⚠️ 退化为 Full GC<br/>全堆整理（长 STW）"]
```

**G1 线上最常见的三大坑（面试加分项）**：
1. **Humongous 大对象分配风暴**：超过 Region 50% 的对象（如大 JSON 序列化数组、大导出报表）直接分配到 Humongous 区，不仅容易产生连续空间碎片，还会加速触发并发标记甚至 Full GC。→ 对策：适当调大 `-XX:G1HeapRegionSize`，更重要的是代码层优化大对象流式处理。
2. **Evacuation Failure（疏散失败 / To-space exhausted）**：复制存活对象时没有足够空闲 Region，直接退化为 Full GC。→ 对策：调大 `-XX:G1ReservePercent`（默认 10%），降低 IHOP 让并发标记更早启动，或检查是否存在内存泄漏。
3. **把 `-XX:MaxGCPauseMillis` 设得过小**（如 20ms）：会导致每次 Mixed GC 只能回收极少 Region，垃圾越积越多，最终触发 Full GC。

### 6.2 ZGC 与 JDK 21 分代 ZGC（Generational ZGC）

- **目标**：**亚毫秒级 STW（通常 < 1ms）**，且停顿时间**不随堆大小增长**（支持几百 MB 到 16TB）。
- **核心黑科技**：
  1. **染色指针（Colored Pointers）**：在 64 位对象指针的高位嵌入元数据位（标记位、重定位位等），无需在对象头里频繁改写标记。
  2. **读屏障（Load Barrier）**：业务线程从堆加载对象引用时，执行极轻量的指针位检查；如果发现对象正在被转移，读屏障直接帮它完成转发并更新指针（**自愈 Self-Healing**）。
  3. **全阶段几乎全并发**：并发标记、并发预备重分配、**并发重分配（Relocate）**、并发重映射。STW 只发生在极短的根扫描同步点。
- **为什么 JDK 21 要推出分代 ZGC（`-XX:+UseZGC -XX:+ZGenerational`）？**
  - 单代 ZGC 每次都要扫全堆，高分配速率下容易发生 **Allocation Stall（分配停顿，业务线程被迫等 GC 腾空间）**，且 CPU 与内存冗余要求高。
  - 分代 ZGC 遵循“弱分代假说”，高频回收年轻代，大幅降低 CPU 开销、降低堆内存冗余要求，同时保持亚毫秒停顿。

### 6.3 收集器选型决策矩阵

| 维度 | Parallel GC | G1 GC（默认） | Generational ZGC（JDK 21+） |
|---|---|---|---|
| **核心优势** | 吞吐量最高 | 吞吐量与延迟均衡，生态最成熟 | 极低延迟（< 1ms），与堆大小无关 |
| **典型 STW** | 百毫秒 ~ 秒级 | 几十毫秒 ~ 200ms | < 1ms |
| **吞吐量损耗** | 最低 | 约 5%~10% | 约 5%~15%（读屏障开销） |
| **推荐场景** | 离线批处理、大数据计算 | **绝大多数在线微服务（4GB~64GB）默认首选** | 延迟极度敏感的交易/网关/实时风控/大内存服务（32GB+） |

---

## 7. STW、安全点（Safepoint）与 JIT 编译

> **本章先懂**：线上“突然卡顿 3 秒，但 GC 日志里 GC 耗时只有 30ms”，多半是 **Time-To-Safepoint（TTSP）** 过长导致的。

### 7.1 Safepoint（安全点）与 TTSP 陷阱

- **什么是 Safepoint？** GC 或线程 Dump 等操作需要所有 Java 线程暂停在“对象引用关系确定”的位置（方法调用、循环跳转、异常跳转等）。
- **如何让线程停下来？** HotSpot 采用**主动式中断（Polling）**：JVM 设置一个全局轮询页不可读，业务线程跑到安全点时读取该页触发陷阱并挂起。
- **经典生产坑（Counted Loop 无安全点）**：
  - `for (int i = 0; i < 100_000_000; i++)` 使用 `int` 计数循环时，C2 JIT 为优化性能默认不在每次循环回边插入安全点检查！如果循环内有耗时计算，其他 99 个线程已经停在安全点干等，单这 1 个线程跑了 2 秒才出循环，造成全服务 2 秒 STW。
  - **排查特征**：`-Xlog:safepoint` 中看到 `Reaching safepoint` 耗时极长，但 `At safepoint`（实际 GC）很短。
  - **解决**：把循环变量改为 `long`，或在 JDK 10+ 借助 Loop Strip Mining 优化（默认开启），避免超长纯 CPU 密集同步循环。

### 7.2 JIT 分层编译与 CodeCache

- HotSpot 默认开启分层编译（Tiered Compilation）：**解释执行（Level 0） → C1 快速编译（Level 1-3） → C2 激进优化编译（Level 4，如方法内联、逃逸分析、锁消除、锁粗化）**。
- **生产陷阱**：如果动态生成大量类（如 Groovy/Aviator 表达式、频繁字节码增强），可能填满 **CodeCache**，导致 JIT 停止工作、应用退回纯解释执行，**CPU 暴涨且 RT 飙升 10 倍**。
- 可通过 `-XX:ReservedCodeCacheSize=256m`（默认 240m）监控并按需调大。

---

## 8. 容器化与生产级 JVM 调优基线

> **本章先懂**：容器里配 JVM 的第一原则是**给堆外内存和操作系统留足安全余量，永远不要把 `-Xmx` 设成容器 Limit 的 90%+**。

### 8.1 容器内存组成模型（为什么会被 Linux OOM Killer 干掉？）

```text
容器总 RSS 占用 ≈
    Java Heap (-Xmx)
  + Metaspace (-XX:MaxMetaspaceSize)
  + Direct Memory (-XX:MaxDirectMemorySize，Netty/NIO/ByteBuffer)
  + Thread Stacks (线程数 × -Xss，如 500 线程 × 1MB = 500MB)
  + CodeCache (~240MB)
  + GC 内部结构 (G1 RSet / CardTable，约占 Heap 的 5%~15%)
  + Native / JNI / 压缩库 / OS Page Cache
```

**黄金法则**：若 K8s Pod `memory.limit = 4Gi`，Heap 通常设为 **2Gi ~ 2.5Gi**（`MaxRAMPercentage=55~65`），而非 3.5Gi。一旦进程总 RSS 超过 cgroups limit，Linux OOM Killer 会直接发 `SIGKILL (Exit Code 137)` 杀进程，**连 `HeapDumpOnOutOfMemoryError` 都来不及生成**！

### 8.2 生产推荐启动参数模板（JDK 21 + G1 + 容器）

```bash
java \
  -XX:InitialRAMPercentage=60.0 \
  -XX:MaxRAMPercentage=60.0 \
  -XX:MaxMetaspaceSize=512m \
  -XX:MaxDirectMemorySize=512m \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=100 \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/app/heapdump.hprof \
  -XX:+ExitOnOutOfMemoryError \
  -Xlog:gc*,safepoint:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50m \
  -XX:NativeMemoryTracking=summary \
  -jar app.jar
```

> **为什么建议加 `-XX:+ExitOnOutOfMemoryError`？** 在 K8s 环境下，发生 OOM 的实例往往处于“半死不活”的僵死状态（线程卡死但探针偶发成功），及时退出让 K8s 摘流并拉起新 Pod，比硬撑更安全（前提是已配置挂载卷保存 HeapDump）。

---

## 9. 线上排障实战手册（SOP）

> **本章先懂**：线上排障核心顺序是 **先止血（摘流/扩容/保留一台现场） → 再取证（指标/线程栈/JFR/堆转储） → 后根因定位**。

**图 3｜线上 JVM 故障快速分诊决策树**

```mermaid
flowchart TD
    S["收到告警：RT 飙升 / 错误率上升 / Pod 重启"] --> C1{"Pod 被杀且 Exit 137?"}
    C1 -->|是| N1["Linux OOM Killer<br/>查 dmesg + NMT + 线程数 + 堆外内存"]
    C1 -->|否| C2{"CPU 使用率 > 80%?"}
    C2 -->|是| N2["top -Hp 找高 CPU 线程<br/>→ jstack / Arthas thread -n 3<br/>区分业务死循环 vs GC 线程狂转"]
    C2 -->|否| C3{"GC 频繁或耗时飙升?"}
    C3 -->|是| N3["看 GC 日志 / jstat<br/>→ jcmd GC.heap_dump + MAT 找支配树"]
    C3 -->|否| N4["大概率是阻塞/锁争用/下游慢<br/>→ jstack 看 BLOCKED/WAITING 线程<br/>→ Arthas trace 定位慢方法"]
```

### 场景 1：CPU 飙高到 100%

1. **找进程与最耗 CPU 的线程**：
   - `top -Hp <pid>` 找到最耗 CPU 的线程 ID（TID），转为 16 进制：`printf "%x\n" <tid>`。
   - 或直接用 Arthas：`thread -n 3 -i 1000`（1 秒采样直接打印前 3 个最忙线程的栈）。
2. **区分两类核心根因**：
   - **如果是 `GC Thread` / `G1 Conc#` 占满 CPU**：本质不是 CPU 问题，而是**内存快满了引发高频 GC**，立刻转入 OOM 排查。
   - **如果是业务线程占满 CPU**：看堆栈停在哪里——常见原因包括：正则回溯灾难、死循环（如 `HashMap` 并发死链或错误分页条件）、频繁序列化大对象、无限制自旋 CAS。

### 场景 2：Heap OOM / Full GC 频繁但回收不掉

1. **保现场**：摘除一台故障实例的流量，执行 `jcmd <pid> GC.heap_dump /tmp/dump.hprof`（注意大堆 dump 会短暂 STW，**务必先摘流再 dump**）。
2. **用 MAT（Eclipse Memory Analyzer）分析**：
   - 先看 **Leak Suspects** 报告；
   - 再看 **Dominator Tree（支配树）**，按 **Retained Heap（保留堆大小）** 排序，直接定位是谁拽着大对象不放；
   - 右键 **Path to GC Roots → exclude all phantom/weak/soft etc. references**，顺藤摸瓜找到强引用源头。
3. **线上最高频 5 类内存泄漏**：
   - 无界本地缓存（`ConcurrentHashMap` 只 put 不淘汰，应用 Caffeine 设置最大容量与过期时间）；
   - `ThreadLocal` 在线程池复用场景未在 `finally` 中 `remove()`；
   - 大查询未分页（MyBatis 一次性把几十万行全拉进内存）；
   - 异步队列无界积压（`Executors.newFixedThreadPool` 默认无界 `LinkedBlockingQueue`）；
   - 监听器/回调注册后未反注册。

### 场景 3：堆内存很健康，但 Pod 内存持续上涨直至 OOM Killed（堆外泄漏）

1. 启动时开启 `-XX:NativeMemoryTracking=summary`（开销极小）。
2. 对比基线与增长后的差异：
   ```bash
   jcmd <pid> VM.native_memory baseline
   # 运行一段时间后
   jcmd <pid> VM.native_memory summary.diff
   ```
3. 重点盯防四个区域：
   - **Internal / DirectBuffer**：Netty `ByteBuf` 未 `ReferenceCountUtil.release()`；
   - **Thread**：线程泄漏（线程池局部创建未关闭，每线程占 1MB 栈）；
   - **Class / Metaspace**：动态代理/CGLIB/脚本引擎不断生成新类；
   - **原生堆（glibc malloc 碎片 / JNI）**：如 `Inflater`/`Deflater`（GZIP 流）未调用 `end()`，需结合 `pmap`、`jemalloc` 或 `async-profiler` 排查。

### 场景 4：无感低开销持续剖析（JFR + Arthas）

- **JFR 抓取 60 秒火焰图与事件（生产推荐）**：
  ```bash
  jcmd <pid> JFR.start name=prof duration=60s settings=profile filename=/tmp/app.jfr
  ```
  把 `.jfr` 拉回本地用 **JDK Mission Control（JMC）** 打开，一次看清 CPU 热点、对象分配热点、锁竞争、GC 停顿和 IO 阻塞。
- **Arthas 高频三板斧**：
  - `dashboard`：全局看线程、内存、GC；
  - `trace com.demo.OrderService createOrder`：定位单次调用哪一行耗时最长；
  - `watch com.demo.OrderService createOrder '{params, returnObj, throwExp}' -x 2`：线上无侵入看入参和返回值。

---

## 10. 高频面试题与深挖追问

### Q1. 为什么新生代要分为 Eden 和两个 Survivor（From / To）？
- **答**：如果只有 Eden，每次 Minor GC 后存活对象直接进老年代，老年代很快被短命对象填满并触发 Full GC；如果只有一个 Survivor，复制到 Survivor 后会产生碎片或无法再次执行复制算法。两个 Survivor 配合复制算法，让大多数朝生夕死的对象在新生代经历多次筛选（默认 `MaxTenuringThreshold=15`）后才晋升老年代，且无碎片、仅浪费 10% 空间（默认 8:1:1）。
- **追问**：对象一定满 15 岁才进老年代吗？
  - **答**：不一定。还有三种提前晋升：① **大对象**直接进老年代（G1 进 Humongous）；② **动态对象年龄判定**（Survivor 中相同年龄所有对象大小总和超过 Survivor 一半，则年龄 ≥ 该年龄的对象直接晋升）；③ **空间分配担保**（Survivor 放不下时直接进老年代）。

### Q2. `System.gc()` 一定会触发 Full GC 吗？生产为什么禁止乱用？
- **答**：`System.gc()` 只是向 JVM 发出建议，且受 `-XX:+DisableExplicitGC` 控制（开启后直接忽略）。
- **容易踩的反转坑**：**不要盲目在所有服务里无脑加 `-XX:+DisableExplicitGC`！** 如果使用了 Netty / NIO DirectByteBuffer，堆外内存满时会显式调用 `System.gc()` 触发清理；若禁用了它，可能导致 `OOM: Direct buffer memory`。在 G1/ZGC 下，更推荐加 `-XX:+ExplicitGCInvokesConcurrent`，让显式 GC 走并发周期而非 STW Full GC。

### Q3. 什么情况会导致 `OOM: Metaspace`？
- **答**：① 动态代理/字节码增强（CGLIB、ByteBuddy、ASM）在循环或每次请求中动态生成新类而非复用；② Groovy/Nashorn/Aviator 等脚本引擎未缓存编译结果；③ 大量自定义 ClassLoader 未被卸载导致类元数据泄漏；④ `MaxMetaspaceSize` 配得过小（微服务依赖几百个 jar，启动加载几万个类通常需要 256MB~512MB）。

### Q4. 为什么 `ThreadLocal` 会导致内存泄漏？把 Key 设为弱引用不是为了防泄漏吗？
- **答**：Key（`ThreadLocal` 实例）设为弱引用，只是在外部强引用断开后，GC 能回收 Key，但 `Entry` 里的 **Value 依然被当前线程的 `ThreadLocalMap` 强引用着**。在 Web 容器线程池中线程长期存活不销毁，如果用完不调 `remove()`，这些 `key == null` 的 Value 就会一直堆积直到 OOM。因此规范做法永远是在 `try-finally` 中显式 `remove()`。

### Q5. 线上服务突然出现 2 秒毛刺（RT 尖峰），但平均 CPU 和内存都很低，怎么排查？
- **答**：按概率从高到低分诊：① **GC 停顿或 TTSP（安全点等待）**（查 `gc.log` 与 `safepoint` 日志）；② **下游依赖/连接池耗尽/DNS 抖动**（查 Tracing 链路与连接池活跃数）；③ **宿主机 CPU Throttling（K8s CFS 配额限流）**（查容器 `nr_throttled` 指标——这是容器化极高频的隐形毛刺元凶！）；④ **全局锁竞争或同步日志刷盘阻塞**（查 JFR 锁事件与磁盘 IO）。

---

## 11. 60 秒标准速答与官方参考资料

### 面试 60 秒口述模板（JVM 调优与排障）

> “我对 JVM 的理解偏向**以业务对象生命周期和容器边界为基准，而不是盲目调参数**。在 JDK 21 容器化生产中，默认使用 G1（极低延迟或大内存场景评估分代 ZGC），Heap 按容器 Limit 的 60% 左右配置，为 Metaspace、DirectMemory、线程栈和 GC 元数据留出安全余量防 OOM Killer。遇到线上故障时，我遵循**先摘流保现场、再分诊取证**的 SOP：CPU 高用 `top -Hp`/Arthas 区分业务死循环还是 GC 狂转；堆内泄漏用 `jcmd` dump 后上 MAT 看支配树和 GC Roots；堆外上涨用 NMT 对比 diff；偶发毛刺重点查 GC 日志、Safepoint 和 K8s CPU Throttling。”

### 官方参考资料

- [OpenJDK HotSpot Virtual Machine Garbage Collection Tuning Guide (JDK 21)](https://docs.oracle.com/en/java/javase/21/gctuning/)
- [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
- [OpenJDK `jcmd` 与 JDK Flight Recorder (JFR) 官方文档](https://docs.oracle.com/en/java/javase/21/jfapi/)
- [Arthas 官方文档](https://arthas.aliyun.com/doc/)
