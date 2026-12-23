# Java 线上故障排查手册（Arthas 实战版）

> 版本：v1.0　｜　更新时间：2026-12-22　｜　适用范围：JDK 8+，Spring Boot 单体与微服务，物理机 / 容器 / K8s 环境

---

## 目录

- [0. 使用说明](#0-使用说明)
- [1. 排查方法论](#1-排查方法论)
- [2. JVM 原生工具（Arthas 的底牌）](#2-jvm-原生工具arthas-的底牌)
- [3. Arthas 快速上手](#3-arthas-快速上手)
- [4. 命令详解](#4-命令详解)
- [5. 六类故障实战剧本](#5-六类故障实战剧本)
- [6. 高阶技巧](#6-高阶技巧)
- [7. 生产使用规约](#7-生产使用规约)
- [8. 速查表](#8-速查表)
- [附录](#附录)

---

## 0. 使用说明

### 0.1 三条铁律

| 铁律 | 含义 | 违反后果 |
|---|---|---|
| **先保现场** | 重启、回滚、摘流量之前，先把 dump、线程栈、日志拿到手 | 证据永久消失，问题变成"玄学" |
| **先看监控** | 从 APM / 指标确认影响面（哪个实例、哪个接口、几点开始） | 在错误的机器上排查半天 |
| **先摘流量** | 执行 heapdump、redefine 等高风险动作前，把实例从负载均衡摘掉 | 排查动作本身造成二次故障 |

### 0.2 风险等级定义

本手册中所有命令都标注风险等级，含义如下：

| 等级 | 说明 | 典型命令 |
|---|---|---|
| 🟢 低 | 只读观测，开销可忽略，可长时间运行 | `dashboard`、`thread`、`jvm`、`sc`、`jad` |
| 🟡 中 | 有字节码增强或采样开销，必须限次数（`-n`）并及时停止 | `watch`、`trace`、`tt`、`monitor`、`profiler` |
| 🔴 高 | 触发 STW、修改运行时代码、可能不可回滚 | `heapdump`、`redefine`、`mc` |

> **原则**：能 🟢 解决的不用 🟡，能用 🟡 解决的不用 🔴。

---

## 1. 排查方法论

### 1.1 分五层定位，别一上来就看代码

线上问题几乎都落在这五层中的某一层。**从上往下逐层排除**，比直接扎进代码快得多。

| 层次 | 看什么 | 用什么 | 典型故障 |
|---|---|---|---|
| **接入层** | Nginx / 网关 QPS、5xx 比例、上游超时 | 网关日志、监控大盘 | 网关限流、上游连接数耗尽 |
| **应用层** | 接口 RT、错误率、线程池水位 | APM、Prometheus、`monitor` | 接口变慢、线程池打满 |
| **JVM 层** | CPU、堆、GC、线程状态 | `dashboard`、`jstat`、`thread`、GC 日志 | CPU 飙高、OOM、频繁 Full GC |
| **依赖层** | 下游 RPC、DB、Redis 耗时 | `trace`、`stack`、慢查询日志 | 下游超时拖垮上游 |
| **数据层** | 连接池、慢 SQL、锁等待、大 key | DB 监控、连接池指标 | 连接池耗尽、死锁、缓存击穿 |

### 1.2 标准 SOP（八步）

```
① 监控确认影响面
   ├─ 哪个实例？哪个接口？错误率/RT 曲线从几点起跳？
   ├─ 最近 24h 有发版、配置变更、扩容、切流量、跑批任务吗？
   └─ 是单实例、单可用区，还是全量？

② 保现场（高价值证据先落地）
   ├─ 线程栈：间隔 5 秒连采 3~5 次
   ├─ 堆快照：jcmd <pid> GC.heap_dump（大堆先摘流量）
   ├─ GC 日志、应用日志、top 输出
   └─ 之后才允许重启 / 回滚

③ 高风险操作前摘流量
   └─ 从 SLB / 注册中心下线当前实例

④ attach Arthas
   └─ java -jar arthas-boot.jar --pid <pid>

⑤ dashboard 定方向
   └─ CPU / 内存 / 线程 / RT，四选一

⑥ 按故障类型执行对应剧本（见第 5 章）

⑦ 拿到可复核的证据
   ├─ 栈顶方法（不是"可能是"，而是"就是这一帧"）
   ├─ trace 出的耗时节点
   └─ tt 录到的入参 / 返回值 / 异常

⑧ 收尾
   ├─ stop 退出，清理 /tmp 下的 dump 和火焰图
   ├─ 补监控项，让同类问题下次更早暴露
   └─ 输出结论：根因 + 影响面 + 修复 + 预防
```

### 1.3 必须保存的证据清单

出问题时先按下表逐项打勾，**任何一项没拿到就重启，等于放弃定位**：

- [ ] 问题发生的精确时间区间（精确到分钟）
- [ ] 当时的 `top` / `dashboard` 截图
- [ ] `jstack` 连续 3 次（间隔 5 秒）
- [ ] GC 日志对应时间段
- [ ] 应用日志（含异常栈）
- [ ] 堆 dump（内存类问题必拿）
- [ ] 出问题时段的监控曲线
- [ ] 变更记录（发版、配置、扩缩容）

### 1.4 五个常见误判

| 误判 | 真相 |
|---|---|
| "重启就好了" | 通常是问题被掩盖，下次流量上来自会复现；而且重启丢掉了全部证据 |
| "CPU 高一定是代码死循环" | 也可能是 GC 线程在疯狂 Full GC，此时看业务线程栈会一无所获 |
| "内存涨就是内存泄漏" | 也可能是堆设置过小或缓存预热期，先看 Full GC 后老年代能否降下来 |
| "接口慢就是这个接口的问题" | 八成耗在它调用的下游，必须用 `trace` 看到子调用耗时 |
| "发了新版本 Bug 还在，说明逻辑没改" | 也可能是新 jar 没生效、类被同名覆盖，用 `jad` 看一眼实际字节码 |

---

## 2. JVM 原生工具（Arthas 的底牌）

Arthas 不可用（比如不允许 attach、容器无 JDK 工具、agent 冲突）时，这套原生工具必须能顶上。

### 2.1 工具对照表

| 工具 | 作用 | 风险 | 备注 |
|---|---|---|---|
| `jps -lvm` | 列出 Java 进程及启动参数 | 🟢 | 找 PID 首选 |
| `jcmd <pid> VM.flags` | 查看生效的 JVM 参数 | 🟢 | 比 jinfo 更现代 |
| `jstat -gcutil <pid> 1000` | 各代使用率与 GC 次数 | 🟢 | 每秒刷新，观察趋势 |
| `jstack <pid>` | 线程栈 | 🟡 | 会 STW 极短时间，连续采 3 次 |
| `jmap -histo <pid>` | 对象数量与大小直方图 | 🟡 | 不加 `:live` 不会触发 GC |
| `jmap -histo:live <pid>` | 存活对象直方图 | 🔴 | 会触发 Full GC |
| `jmap -dump:live,format=b,file=x.hprof <pid>` | 堆快照 | 🔴 | 大堆 STW 可达数十秒 |
| `jcmd <pid> GC.heap_dump /path/x.hprof` | 堆快照（推荐） | 🔴 | 官方推荐替代 jmap |
| `jcmd <pid> Thread.print` | 线程栈（推荐） | 🟡 | 官方推荐替代 jstack |
| `jinfo -flags <pid>` | 查看 JVM 参数 | 🟢 | JDK 8 常用 |
| `top -Hp <pid>` | 进程内线程级 CPU | 🟢 | 无 Arthas 时的 CPU 定位入口 |

### 2.2 CPU 飙高的传统三步法

```bash
# 1. 找到最耗 CPU 的线程
top -Hp <pid>
# 记录 TID，例如 12345

# 2. 转成十六进制（jstack 里的 nid 是十六进制）
printf '%x\n' 12345
# 输出 3039

# 3. 在栈里搜
jstack <pid> > /tmp/s1.txt
grep -A 30 'nid=0x3039' /tmp/s1.txt
```

**判读**：连续采 3 次、间隔 5 秒，若三次都停在同一方法，基本可锁定该处；若三次位置不同、且都在 `GCTaskThread`，说明是 GC 问题，转内存方向。

### 2.3 GC 日志参数

**JDK 8：**

```bash
-Xloggc:/data/logs/gc.log
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-XX:+PrintGCTimeStamps
-XX:+PrintHeapAtGC
-XX:+UseGCLogFileRotation
-XX:NumberOfGCLogFiles=5
-XX:GCLogFileSize=50M
```

**JDK 9+：**

```bash
-Xlog:gc*,gc+heap=debug,gc+age=trace:file=/data/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=50M
```

**判读要点**：

- Full GC 后老年代占用**能明显下降** → 不是泄漏，可能是堆太小或瞬时峰值
- Full GC 后老年代**几乎不降** → 真泄漏，转 dump + MAT
- Full GC 频率 > 1 次/分钟且单次 > 1 秒 → 必须处理
- `GC overhead limit exceeded` → 堆里 98% 时间在 GC 且回收不到 2%，本质仍是泄漏或堆过小

### 2.4 OOM 类型对照表

| 报错信息 | 出问题的区域 | 排查方向 |
|---|---|---|
| `Java heap space` | 堆 | 内存泄漏、大对象、缓存无淘汰 |
| `GC overhead limit exceeded` | 堆 | 同上，已到临界 |
| `Metaspace` | 元空间 | 动态生成类过多（CGLIB、Groovy、热部署） |
| `Compressed class space` | 元空间 | 类数量爆炸 |
| `Direct buffer memory` | 堆外 | Netty / NIO 直接内存泄漏，检查 `-XX:MaxDirectMemorySize` |
| `unable to create new native thread` | 线程 | 线程数超上限、`ulimit -u` 限制 |
| `Requested array size exceeds VM limit` | 堆 | 一次分配超大数组，通常是计算溢出的 size |
| 容器内被 `OOMKilled`（无 Java 异常） | 容器 | JVM 未识别 cgroup 限制，需 `-XX:MaxRAMPercentage` |

---

## 3. Arthas 快速上手

### 3.1 一句话原理

Arthas 基于 Java Agent + 字节码增强（ASM），通过 `VirtualMachine.attach` 挂到目标 JVM 上，在方法入口/出口织入 Spy 回调，从而**在不重启应用的前提下**观测方法入参、返回值、异常和耗时。

由此推出它的三条能力边界：

1. **只能观测已被加载的类**，且方法要真的被执行到（没有流量就抓不到）
2. **增强有开销**，方法被高频调用时开销会放大
3. **不会持久化**，重启即失效，不适合当监控用

### 3.2 安装与启动

```bash
# 方式一：一键下载启动（最常用）
curl -O https://arthas.aliyun.com/arthas-boot.jar
java -jar arthas-boot.jar

# 方式二：下载完整包
wget https://github.com/alibaba/arthas/releases/download/arthas-all-3.7.2/arthas-bin.zip
unzip arthas-bin.zip && cd arthas-bin
java -jar arthas-boot.jar

# 方式三：Spring Boot 应用引入 starter
# <dependency>
#   <groupId>com.taobao.arthas</groupId>
#   <artifactId>arthas-spring-boot-starter</artifactId>
#   <version>3.7.2</version>
# </dependency>
```

启动后会列出本机 Java 进程，输入序号即可 attach：

```
[INFO] Found existing java process, please choose one and input the serial number of the process, eg : 1.
[1]: 12345 com.example.OrderApplication
[2]: 23456 com.example.UserService
```

**直接指定进程**（脚本化场景必备）：

```bash
java -jar arthas-boot.jar --pid 12345
java -jar arthas-boot.jar --select OrderApplication
```

### 3.3 接入方式

| 方式 | 入口 | 适用场景 |
|---|---|---|
| 命令行 | 本地 telnet 客户端 | 最常用，功能最全 |
| Web Console | `http://127.0.0.1:8563/` | 不熟命令、需要留存截图 |
| 远程 attach | `--target-ip 0.0.0.0` | 容器内、跨机器 |
| 容器内 | `kubectl exec -it <pod> -- bash` 后 attach | K8s 环境标准做法 |
| Spring Boot starter | 随应用启动 | 长期可观测（不建议生产默认开） |

### 3.4 常用连接参数

| 参数 | 作用 | 示例 |
|---|---|---|
| `--pid` | 直接指定进程，跳过选择 | `--pid 12345` |
| `--select` | 按名字选进程 | `--select OrderApplication` |
| `--target-ip` | 监听地址，默认 127.0.0.1 | `--target-ip 0.0.0.0` |
| `--telnet-port` | telnet 端口，默认 3658 | `--telnet-port 9999` |
| `--http-port` | HTTP / Web Console 端口，默认 8563 | `--http-port 9998` |
| `--session-timeout` | 会话超时（秒） | `--session-timeout 3600` |
| `-c/--command` | 启动后直接执行一条命令 | `-c "trace com.x.Y m"` |
| `--batch-mode` | 批处理模式，不进入交互 | 配合 `-c` 用于脚本 |

### 3.5 会话管理（新手最容易踩的坑）

```bash
session          # 查看当前有多少客户端连着，各自执行什么命令
quit             # 退出当前客户端，agent 仍在目标进程里
stop             # 关闭 Arthas 服务端，增强全部撤销（排查结束后必须执行）
```

> **重要**：`quit` 只是断开你的终端，`trace`、`watch` 等增强**还在跑**。排查结束一律 `stop`，否则字节码增强会一直带开销。

---

## 4. 命令详解

### 4.1 全局观测（入口命令）

#### `dashboard` 🟢

实时数据面板，三块内容：线程列表（按 CPU 排序）、内存各区使用、Runtime 与 GC 统计。

```bash
dashboard
dashboard -n 5      # 每 5 秒刷新一次
dashboard -i 2000   # 刷新间隔 2000ms
```

> 上手第一步就敲它。能一眼判断问题方向：CPU 型、内存型还是线程型。

#### `jvm` 🟢

```bash
jvm                 # 基本信息：JDK 版本、启动参数、类数量、线程数
jvm --sysprops      # 系统属性
jvm --env           # 环境变量
```

#### `memory` 🟢

```bash
memory              # 堆/非堆各池的使用量与 GC 统计
memory --grep heap  # 过滤
```

#### `sysprop` / `sysenv` 🟢

```bash
sysprop                          # 所有系统属性
sysprop user.dir                 # 查单个
sysenv | grep -i profile         # 查环境变量（确认是否加载了错误的 profile）
```

#### `vmoption` 🟡

查看并**动态修改**可写的 JVM 诊断参数（如 `HeapDumpOnOutOfMemoryError`、`PrintGCDetails`）。

```bash
vmoption                                        # 列出所有可改项
vmoption PrintGCDetails true                    # 运行时打开 GC 明细
vmoption HeapDumpOnOutOfMemoryError true        # 打开 OOM 自动 dump
```

> 这是"不用重启就补上 JVM 参数"的救命命令，出问题现场可立即打开 `HeapDumpOnOutOfMemoryError`，等下次复现自动留证据。

#### `logger` 🟢

```bash
logger                                          # 列出所有 logger 及其生效级别
logger --name root --level debug                # 临时打开全局 debug
logger --name com.example.service --level debug # 只打开某个包
logger --name root --level info                 # 排查完立刻调回
```

> **优先用它代替热更代码**：90% 的"日志不够"问题，打开对应包的 debug 就解决了。

---

### 4.2 线程（`thread` 全家桶）

| 用法 | 作用 | 风险 |
|---|---|---|
| `thread` | 列出所有线程，含状态、CPU%、耗时 | 🟢 |
| `thread -n 5` | CPU 占用 Top5 线程 + 堆栈 | 🟢 |
| `thread <id>` | 指定线程的完整堆栈 | 🟢 |
| `thread -b` | **找出阻塞其他线程的元凶** | 🟢 |
| `thread --state BLOCKED` | 按状态过滤 | 🟢 |
| `thread -i 2000 -n 3` | 每 2 秒采样一次，取 Top3 | 🟢 |
| `thread -all` | 显示所有匹配线程（含内部线程） | 🟢 |

**CPU 型故障标准动作：**

```bash
thread -n 5            # 谁在吃 CPU
thread 123             # 它的栈长什么样
```

**死锁 / 阻塞标准动作：**

```bash
thread -b
```

输出会明确指出：

```
"Thread-9" Id=41 BLOCKED on java.lang.Object@2bacf306 owned by "Thread-10" Id=42
    at com.example.LockDemo.method(LockDemo.java:27)
    - blocked on java.lang.Object@2bacf306
    - locked java.lang.Object@7e9046f8 <---- but blocks 1 other threads!
```

**线程池排查标准动作：**

```bash
thread | grep pool                          # 看线程池内线程状态分布
thread --state WAITING | grep -c pool       # 统计卡住的线程数
thread <某个池线程id>                        # 看它卡在哪个调用上
```

**判读**：如果池内 N 个线程全部 `WAITING` 在同一行（比如 `SocketInputStream.read` 或 `Condition.await`），说明下游或队列出了问题，而不是线程池大小不够。

---

### 4.3 类与类加载

```bash
sc -d com.example.OrderService          # 类详情：来源 jar、ClassLoader、是否接口
sc -d *Order*                           # 模糊匹配，查同名类是否有多份
sc -df com.example.OrderService         # 显示字段
sm com.example.OrderService             # 显示方法签名
sm -d com.example.OrderService create   # 方法详情
jad com.example.OrderService            # 反编译实际运行的字节码（最关键）
jad --source-only com.example.OrderService createOrder
classloader -t                          # ClassLoader 继承树
classloader -c <hash>                   # 指定 ClassLoader 加载的 URL 列表
```

**`sc -d` 输出重点看两个字段：**

```
code-source   /app/lib/order-service-1.2.0.jar   ← 类到底从哪个 jar 来的
classLoaderHash  70dea4e                         ← 反编译/编译时要用的 hash
```

**`jad` 的三大用途：**

1. 确认线上跑的是不是最新代码（发版后 Bug 仍在的必查项）
2. 看编译后的真实逻辑（泛型擦除、lambda、语法糖后的样子）
3. 为 `mc` + `redefine` 热更新提供源码基础

---

### 4.4 方法观测（四件套）

这是 Arthas 的核心价值区，四个命令各有分工：

| 命令 | 回答什么问题 | 开销 | 典型场景 |
|---|---|---|---|
| `watch` | 入参、返回值、异常**长什么样** | 中 | 结果不对、返回 null |
| `trace` | 方法内部**哪个子调用慢** | 中高 | 接口 RT 高 |
| `stack` | 这个方法**被谁调用** | 中 | 流量来源不明 |
| `monitor` | 一段时间内的 **RT/QPS/成功率统计** | 低 | 判断是普遍慢还是偶发 |
| `tt` | **回放每一次调用**（时空隧道） | 中 | 无法复现的 Bug |

#### `watch` 🟡

```bash
watch com.example.OrderService createOrder '{params, returnObj, throwExp}' -x 3 -n 5
watch com.example.OrderService createOrder '{params[0]}' 'params[0].amount > 10000' -n 5
watch com.example.OrderService createOrder '{returnObj}' -e -n 5     # 只在抛异常时打印
```

参数：

| 参数 | 含义 |
|---|---|
| `-x 3` | 展开对象层级（默认 1 层，看不到内部字段） |
| `-n 5` | 最多观测 5 次（**必加，否则一直挂着**） |
| `-b` | 方法执行**前**观测（只能看入参） |
| `-e` | 只在**抛异常**时观测 |
| `-s` | 方法**正常返回后**观测 |
| `-f` | 方法结束后观测（默认，能同时看返回值和异常） |
| `params` / `returnObj` / `throwExp` | OGNL 表达式里可用的三个内置变量 |

#### `trace` 🟡

```bash
trace com.example.OrderService createOrder
trace com.example.OrderService createOrder '#cost > 200'          # 只打超过 200ms 的
trace -n 5 com.example.OrderService createOrder                   # 只抓 5 次
trace com.example.OrderService createOrder -n 3 --skipJDKMethod false
```

输出是一棵调用树，每个节点带耗时：

```
`---ts=2026-12-22 10:15:23;thread_name=http-nio-8080-exec-5;id=1f;is_daemon=true
    `---[486.204ms] com.example.OrderService:createOrder()
        +---[12.44ms] com.example.OrderMapper:selectById()
        +---[451.02ms] com.example.CouponClient:calc()      ← 问题在这里
        |   `---[449.31ms] com.example.HttpUtil:post()
        `---[0.21ms] com.example.OrderService:buildVO()
```

**判读方法**：沿树往下找**单个节点耗时占父节点 80% 以上**的那一层，那里就是瓶颈；再看它是本方法计算还是外部调用。

循环场景会自动聚合：

```
`---[400ms] java.lang.StringBuilder:append() #809
      [min=0.004ms, max=0.147ms, total=398ms, count=2812]
```

`count` 很大 + `total` 很高，基本就是循环内做了不该做的操作。

#### `stack` 🟡

```bash
stack com.example.OrderService createOrder
stack com.example.OrderService createOrder -n 3
```

输出"谁调用了这个方法"的完整逆向链路。**用途**：接口被异常流量打、定时任务和用户请求混在一起、某个方法被意料之外的入口调用时，一查即知。

#### `monitor` 🟡

```bash
monitor com.example.OrderService createOrder -c 5    # 每 5 秒统计一次
monitor -c 10 com.example.*Service *
```

输出周期性统计表：timestamp、class、method、`total`（调用次数）、`success`、`fail`、`avg-rt`、`fail-rate`。

**用途**：确认"慢是持续的还是偶发"。avg-rt 稳定在 500ms → 持续性性能问题；avg-rt 正常但 fail-rate 高 → 异常型问题。

#### `tt`（时空隧道）🟡

```bash
tt -t com.example.OrderController createOrder           # 开始录制
tt -t -n 50 com.example.OrderController createOrder     # 最多录 50 条
tt -l                                                   # 列出所有录制记录
tt -i 1002                                              # 查看第 1002 条的完整信息
tt -i 1002 -x 3                                         # 展开 3 层
tt -i 1002 -p                                           # ⚠️ 重放这次调用（会真的执行业务逻辑）
tt --delete-all                                         # 清空记录
```

`tt -l` 的输出里有两个关键列：

| 列 | 含义 |
|---|---|
| `IS-RET` | 是否正常返回 |
| `IS-EXP` | 是否抛了异常 |

**典型用法**：用户报"某笔订单提交失败"，但日志没记入参。用 `tt -t` 录制该接口，让用户重试一次，`tt -l` 找到 `IS-EXP = true` 那条，`tt -i` 一看，入参和异常栈全在。

> ⚠️ `tt` 会把入参和返回值缓存在内存里，`-n` 必须设小（建议 ≤ 100），用完 `tt --delete-all` 清掉。

---

### 4.5 对象与表达式（最灵活的一组）

#### `getstatic` 🟢

读取类的静态字段，**不用 dump 就能看缓存大小**。

```bash
getstatic com.example.CacheManager instance
getstatic com.example.Config MAX_RETRY
```

#### `ognl` 🟡

执行任意 OGNL 表达式，能读、能调方法、甚至能改。

```bash
# 看静态集合大小
ognl '@com.example.CacheManager@CACHE.size()'
# 看 Runtime 内存
ognl '@java.lang.Runtime@getRuntime().freeMemory()'
# 看某个静态变量的内容
ognl '@com.example.Config@INSTANCE'
# 动态改日志级别（logger 命令的底层实现）
ognl '@com.example.App@LOGGER.logger.setLevel(@org.apache.logging.log4j.Level@ERROR)'
```

> 只读查询优先用 `getstatic`；需要调方法或算表达式时才用 `ognl`。`ognl` 能改状态，慎用。

#### `vmtool` 🟢

直接从堆里按类名捞出实例，**不用 dump 也能看对象内容**。

```bash
vmtool --action getInstances --className com.example.CacheManager --limit 10
vmtool --action getInstances --className com.example.Order --limit 5 -x 2
vmtool --action forceGc                    # 强制 Full GC（🔴 生产慎用）
```

**场景**：怀疑某个单例里的本地缓存无限增长，用 `vmtool` 直接把实例捞出来看 size。

---

### 4.6 性能采样（`profiler`）

内置 async-profiler，生成火焰图。

```bash
profiler start                                  # 开始采 CPU
profiler start --event alloc                    # 采内存分配
profiler start --event lock                     # 采锁竞争
profiler start -d 30                            # 采 30 秒后自动停
profiler status                                 # 当前状态
profiler stop                                   # 停止
profiler stop --format html --file /tmp/cpu.html
```

**火焰图判读三原则：**

1. **看宽度不看深度**：横向宽度 = 该方法占用的 CPU 时间比例
2. **找"平顶"**：顶部宽而平的方块，往往就是热点函数本体
3. **对照源码**：拿到方法名 + 行号后回代码看，结合 `trace` 确认

**三种事件的选择：**

| 事件 | 用来看什么 |
|---|---|
| `cpu` | CPU 时间去哪了（默认） |
| `alloc` | 谁在疯狂创建对象（内存问题首选，比 dump 快） |
| `lock` | 锁竞争在哪（线程堆积但 CPU 不高时用） |

---

### 4.7 内存与其它

#### `heapdump` 🔴

```bash
heapdump /tmp/heap.hprof
heapdump --live /tmp/heap.hprof     # 只 dump 存活对象（会触发 Full GC）
```

> 大堆（>8G）请务必先摘流量。生成后用 MAT 打开，看 Leak Suspects 和 Dominator Tree。

#### 其它常用

```bash
options                     # 查看/修改 Arthas 自身配置（如 unsafe 开关）
session                     # 当前会话
stop                        # 关闭 Arthas 并撤销全部增强
mbean                       # 查看 MBean 信息
perfcounter                 # 查看 JVM PerfCounter（较老版本才有）
```

---

## 5. 六类故障实战剧本

> 每个剧本按「症状 → 判断分支 → 命令序列 → 判读标准 → 常见根因」组织，可直接照做。

### 5.1 CPU 飙高

**症状**：CPU 使用率持续 > 80%，接口 RT 上升，`load average` 高于核数。

**判断分支**：

```
CPU 高
├─ 业务线程占用高 → 走 A（代码热点）
├─ GCTaskThread 占用高 → 走 B（GC 问题，转 5.5）
└─ CPU 不高但 RT 高 → 转 5.2（不是 CPU 问题）
```

**A. 业务线程热点**

```bash
dashboard                      # 先看全局：哪个线程名在吃 CPU
thread -n 5                    # Top5 线程 + 堆栈
thread <id>                    # 深入看单个线程完整栈
profiler start                 # 采 30 秒火焰图
profiler stop --format html --file /tmp/cpu.html
trace <热点类> <热点方法> -n 5  # 确认方法内部的耗时分布
```

**判读标准**：

- 三次采样栈顶都在同一行 → 就是这行代码
- 栈顶是 `HashMap.get` / `List.contains` / `String.split` / 正则 `Pattern.match` → 数据结构或正则回溯问题
- 栈顶是 `ObjectMapper.writeValue` / `JSON.toJSONString` → 序列化大对象
- 栈顶是 `Cipher.doFinal` / `MessageDigest` → 加解密计算密集

**常见根因**：

| 根因 | 特征 | 修复 |
|---|---|---|
| 循环内 `List.contains` | 栈顶是 `ArrayList.contains`，数据量大 | 换 `HashSet` / `Map` |
| 正则回溯 | 栈顶是 `Pattern$Branch.match` | 改写正则或加长度限制 |
| 大对象序列化 | 栈顶是 JSON 库 | 缩小返回字段、分页 |
| 死循环 / 自旋 | 栈顶固定且线程状态 RUNNABLE | 检查退出条件 |
| 频繁 GC | 栈顶是 `GCTaskThread` | 转 5.5 |

---

### 5.2 接口 RT 抖动 / 变慢

**症状**：接口 P99 从 50ms 涨到 500ms，无异常、无报错。

**命令序列**：

```bash
# 1. 确认是普遍慢还是偶发
monitor com.example.OrderService createOrder -c 5

# 2. 找出慢在哪个子调用
trace com.example.OrderService createOrder '#cost > 200' -n 5

# 3. 如果是外部调用，深入看具体环节
trace com.example.CouponClient calc -n 5 --skipJDKMethod false

# 4. 确认流量来源（是否被异常调用打进来）
stack com.example.OrderService createOrder -n 3
```

**判读标准**：

| trace 结果 | 结论 |
|---|---|
| 耗在本服务的方法内计算 | 代码热点，转 5.1 |
| 耗在 DB 调用（`JdbcTemplate` / `MyBatis`） | 慢 SQL 或连接池排队 |
| 耗在 HTTP / RPC 客户端 | 下游慢，或客户端未设超时 |
| 各节点耗时都不高但总耗时高 | 线程调度 / 锁等待 / GC 停顿 |
| 耗时忽高忽低、无固定节点 | 看 GC 日志确认是否 Full GC 停顿 |

**关键补充检查**：

```bash
# 连接池是否打满（看 active / idle / waiting）
vmtool --action getInstances --className com.zaxxer.hikari.HikariDataSource --limit 1 -x 2

# GC 是否在拖后腿
memory
```

**常见根因**：

- 下游未设置超时（最常见，一旦下游抖动就把上游线程耗尽）
- DB 慢查询 / 缺索引 / 全表扫描
- 连接池过小或连接泄漏
- 同步锁粒度过大
- Full GC 停顿（表现为周期性 RT 尖刺）

---

### 5.3 结果错误 / 500 / 无法复现的 Bug

**症状**：功能返回错误数据或抛 NPE，但日志没有入参、本地复现不了。

**命令序列**：

```bash
# 1. 先确认线上跑的是哪份代码
jad com.example.OrderService createOrder

# 2. 录制调用（时空隧道）
tt -t -n 50 com.example.OrderController createOrder

# 3. 让问题复现一次后查看
tt -l
tt -i <出问题那条的 INDEX> -x 3

# 4. 如果怀疑走错了重载/多态分支
watch com.example.OrderService createOrder '{params, target, returnObj}' -x 3 -n 5
```

**判读标准**：

- `params` 正常但 `returnObj` 为 null → 方法内部逻辑分支走错，或下游返回空
- `throwExp` 有值 → 直接拿到异常栈，含精确行号
- `target` 的类名和预期不符 → **多态走错实现**（真实案例：入参正确但因多态进了返回 null 的实现，导致 NPE）
- `jad` 反编译出的代码与本地源码不一致 → 发版未生效 / jar 冲突

**常见根因**：

| 根因 | 验证方式 |
|---|---|
| 多态/重载选错方法 | `watch` 看 `target` 类名 |
| 发版未生效、jar 未替换 | `jad` 对比源码 |
| 同名类多份、ClassLoader 冲突 | `sc -d *类名*` 看是否有多个 code-source |
| 参数被框架改写（拦截器 / AOP） | `watch` 在 Controller 和 Service 两层分别看 |
| 序列化/反序列化丢字段 | `watch` 看 `params` 里的实际值 |

---

### 5.4 线程池打满 / 请求堆积 / 死锁

**症状**：请求排队、大量超时，CPU 却不高；或服务完全无响应。

**命令序列**：

```bash
# 1. 一键找死锁
thread -b

# 2. 看线程状态分布
thread --state BLOCKED
thread --state WAITING

# 3. 看线程池内情况
thread | grep pool
thread | grep http-nio

# 4. 挑一个卡住的线程看栈
thread <id>
```

**判读标准**：

| 现象 | 结论 |
|---|---|
| `thread -b` 报出 BLOCKED 链 | 死锁，按提示的两把锁排查加锁顺序 |
| 池内所有线程 WAITING 在同一行 | 卡在同一个下游调用，不是池小 |
| 池内线程数已达 max 且队列满 | 真正的容量不足或被慢下游拖垮 |
| 大量 `TIMED_WAITING` 在 `Thread.sleep` | 有轮询/重试逻辑在空转 |
| 大量线程停在 `AbstractQueuedSynchronizer` | 锁竞争激烈 |

**常见根因**：

- 下游未设超时，线程被永久占住
- 用了无界队列，任务堆积到 OOM
- 父子任务共用同一线程池，导致自我死锁
- 分布式锁未释放 / 重入次数不匹配
- 数据库连接池耗尽导致线程全部等待连接

---

### 5.5 内存持续上涨 / OOM / 频繁 Full GC

**症状**：堆使用率单调上升；Full GC 频率增加且回收效果差；最终 OOM 或容器 OOMKilled。

**命令序列**：

```bash
# 1. 看内存全貌与 GC 统计
memory
dashboard

# 2. 看是否有静态集合在膨胀（不用 dump 的第一选择）
getstatic com.example.CacheManager instance
ognl '@com.example.CacheManager@CACHE.size()'
vmtool --action getInstances --className com.example.CacheManager --limit 1 -x 2

# 3. 看谁在疯狂分配对象（比 dump 快）
profiler start --event alloc -d 30
profiler stop --format html --file /tmp/alloc.html

# 4. 拿堆快照做最终确认（低峰 + 摘流量）
heapdump --live /tmp/heap.hprof
```

**判读标准**：

- `memory` 里老年代 `used` 持续贴近 `total`，且 Full GC 次数在涨 → 泄漏
- Full GC 后老年代能明显下降 → 不是泄漏，调堆或限流
- `alloc` 火焰图里某方法独占大面积 → 大对象分配源头
- MAT 里 Dominator Tree 第一名是某个 `HashMap` / `ArrayList` → 缓存无淘汰

**OOM 类型速查**：

| 报错 | 方向 |
|---|---|
| `Java heap space` | 堆内泄漏 / 大对象 |
| `Metaspace` | 动态类生成过多（CGLIB、脚本引擎、热部署） |
| `Direct buffer memory` | Netty 直接内存泄漏，检查 `-XX:MaxDirectMemorySize` |
| `unable to create new native thread` | 线程数爆炸，查线程池是否被无限制创建 |
| 容器 OOMKilled 但无 Java 异常 | JVM 未识别容器限制，加 `-XX:MaxRAMPercentage=75` |

**常见根因**：

- 本地缓存（`static Map` / Guava Cache / Caffeine）没有容量上限或过期策略
- `ThreadLocal` 使用后未 `remove`，线程池复用导致累积
- 大查询一次性 `select *` 加载全表
- 集合只增不减（监听器注册后从不注销）
- 日志框架异步队列无界

---

### 5.6 类加载冲突 / Jar 版本不对 / 发版无效

**症状**：报 `NoSuchMethodError`、`ClassNotFoundException`、`NoClassDefFoundError`、`LinkageError`；或发版后行为未变化。

**命令序列**：

```bash
# 1. 看这个类到底来自哪个 jar
sc -d com.example.OrderService
sc -d *OrderService*

# 2. 看是否有同名类被加载了多份
sc -d *Jackson* | grep code-source

# 3. 看类加载器结构
classloader -t

# 4. 反编译确认实际逻辑
jad com.example.OrderService
```

**判读标准**：

- 同一个全限定类名出现**多个不同的 `code-source`** → 依赖冲突
- `classLoaderHash` 与预期不符 → 被父加载器或其它 agent 抢先加载
- `jad` 出来的代码与本地源码不一致 → 发版未生效

**常见根因**：

| 根因 | 表现 |
|---|---|
| 依赖冲突（同 artifact 多版本） | `NoSuchMethodError`，`sc -d` 出现两个 jar |
| `provided` 作用域误用 | 运行时 `ClassNotFoundException` |
| 父子类加载器隔离问题（容器 / OSGi / Flink） | `ClassCastException: 同名类不能互相转换` |
| jar 未替换（发版脚本问题） | 行为与旧版本一致，`jad` 可验证 |
| 多个 javaagent 修改同一类 | `LinkageError` / 方法签名不匹配 |

---

## 6. 高阶技巧

### 6.1 动态调日志级别（首选方案）

比热更新安全一个数量级，**永远优先考虑它**。

```bash
logger --name root --level debug
logger --name com.example.order --level debug
# 复现并观察后立刻恢复
logger --name com.example.order --level info
```

配套的 `watch` 可以弥补"日志格式不够"的问题：

```bash
watch com.example.OrderService createOrder '{params[0].orderId, params[0].amount, returnObj.code}' -x 2 -n 20
```

### 6.2 热更新（`mc` + `redefine`）🔴

**能救急，但必须清楚边界。**

```bash
# 1. 先反编译拿到当前线上代码，在此基础上改
jad --source-only com.example.OrderService > /tmp/OrderService.java

# 2. 修改后编译（-c 指定 ClassLoader hash，来自 sc -d）
mc /tmp/OrderService.java -c 70dea4e -d /tmp/out

# 3. 热替换
redefine /tmp/out/com/example/OrderService.class

# 4. 验证
jad com.example.OrderService
```

**硬性限制（违反会失败或引发更严重问题）**：

| 限制 | 说明 |
|---|---|
| 不能新增/删除字段和方法 | 只能改方法体 |
| 不能修改方法签名 | 参数和返回值类型不可变 |
| 不能修改继承关系、实现的接口 | 类结构不可变 |
| 不可回滚 | 覆盖后无法"撤销"，只能再次 redefine 回去 |
| 重启即失效 | 下次发版会被覆盖 |

> 使用原则：**只用于一行判断逻辑写错的紧急止损**，事后必须在 24 小时内走正常发版覆盖，并在变更记录里留痕。

### 6.3 火焰图三种事件的组合用法

```bash
# 常规 CPU 问题
profiler start -d 30
profiler stop --format html --file /tmp/cpu.html

# 内存问题（找分配源头，比 dump 快）
profiler start --event alloc -d 30
profiler stop --format html --file /tmp/alloc.html

# 线程堆积但 CPU 不高（找锁竞争）
profiler start --event lock -d 30
profiler stop --format html --file /tmp/lock.html
```

**选择顺序**：CPU 高 → `cpu`；内存涨 → `alloc`；RT 高但 CPU 低 → `lock` 或 GC 日志。

### 6.4 静态字段 / 缓存观测模板

```bash
# 单例是否存在、内部字段值
getstatic com.example.ConfigManager instance

# 缓存条目数
ognl '@com.example.LocalCache@CACHE.size()'

# 缓存占用（近似）
ognl '@com.example.LocalCache@CACHE.entrySet().size()'

# 连接池状态
vmtool --action getInstances --className com.zaxxer.hikari.HikariDataSource --limit 1 -x 2
```

### 6.5 条件过滤表达式速查

`watch` / `trace` / `tt` 都支持 OGNL 条件，用来**只抓可疑的那几次调用**，大幅降低噪声与开销。

| 目的 | 表达式 |
|---|---|
| 只看大额订单 | `'params[0].amount > 10000'` |
| 只看特定用户 | `'params[0].userId == 12345'` |
| 只看耗时长 | `'#cost > 500'` |
| 只看返回 null | `'returnObj == null'` |
| 只看抛异常 | 用 `-e` 参数 |
| 只看特定异常类型 | `'throwExp instanceof java.lang.NullPointerException'` |
| 组合条件 | `'params[0].amount > 10000 && returnObj == null'` |

---

## 7. 生产使用规约

### 7.1 性能开销矩阵

| 操作 | 典型开销 | 可控手段 |
|---|---|---|
| `dashboard` / `thread` / `jvm` | 可忽略 | 无需限制 |
| `sc` / `jad` / `classloader` | 毫秒级 | 无需限制 |
| `watch` / `trace` | 单次调用 +0.1~1ms | `-n` 限制次数、加条件过滤 |
| `tt` | 额外缓存入参出参对象 | `-n ≤ 100`，用完 `--delete-all` |
| `profiler` | 采样 1~5% | `-d` 限制时长 |
| `heapdump` | STW 数秒~数十秒 | 摘流量 + 低峰 + `--live` |
| `redefine` | 一次性 | 事后必须发版覆盖 |

### 7.2 七个必须

1. **必须限次数**：所有增强类命令加 `-n`；排查完 `stop` 或 `trace -E` / `monitor -E` 清理
2. **必须在低峰做高风险操作**：`heapdump`、`redefine`、`vmtool forceGc`
3. **必须先摘流量**：大堆 dump、热更新前，从 SLB / 注册中心下线
4. **必须脱敏**：`watch` / `tt` 会把手机号、身份证、token 打到终端，注意录屏与审计日志
5. **必须收敛端口**：Arthas 默认只监听 127.0.0.1，需要远程时通过跳板机或 SSH 隧道，不要把 3658/8563 暴露到公网
6. **必须留痕**：谁在什么时候执行了什么命令，尤其是 `redefine` 和 `ognl` 写操作
7. **必须清理**：排查结束删除 `/tmp` 下的 `.hprof`、`.html`、`.class`（既占空间也含敏感数据）

### 7.3 容器 / K8s 注意事项

| 场景 | 做法 |
|---|---|
| 进入容器 attach | `kubectl exec -it <pod> -- bash`，再 `java -jar arthas-boot.jar` |
| 容器内无 JDK 工具 | 用完整包 `arthas-bin.zip` 挂载进容器 |
| 容器内存限制 | 确认 JVM 识别 cgroup（JDK 8u191+ / JDK 10+），否则用 `-XX:MaxRAMPercentage` |
| Pod 频繁重建 | 把 `arthas-boot.jar` 打进基础镜像，避免每次下载 |
| 与 javaagent 共存 | SkyWalking / APM agent 也做字节码增强，注意 `redefine` 可能冲突，优先用 `logger` 和只读命令 |

### 7.4 与 APM / 监控的分工

| 工具 | 擅长 | 不该用它做 |
|---|---|---|
| APM / Prometheus | 全量趋势、告警、多实例对比、历史回溯 | 单点方法级定位 |
| 日志 | 业务流程审计、异常记录 | 未埋点时的现场还原 |
| **Arthas** | 单点方法级证据、临时观测、无埋点排查 | 长期监控（不持久化、有开销） |
| 堆 dump + MAT | 内存泄漏的引用链最终确认 | 快速定位（太重） |

**正确顺序**：监控发现异常 → Arthas 抓单点证据 → dump/MAT 做最终确认 → 修复 → 补监控。

### 7.5 排查后清理 Checklist

- [ ] `stop` 已执行，Arthas 服务端已关闭
- [ ] `trace -E`、`monitor -E`、`tt --delete-all` 已清理增强与缓存
- [ ] `logger` 级别已恢复
- [ ] `/tmp` 下的 dump、火焰图、class 文件已删除或转移到安全位置
- [ ] 实例已重新挂回负载均衡
- [ ] 热更新的代码已排入发版计划
- [ ] 根因、证据、修复方案已写入故障记录
- [ ] 已补充对应监控指标或告警

---

## 8. 速查表

### 8.1 一页命令卡

```bash
# ── 接入 ────────────────────────────────
java -jar arthas-boot.jar --pid 12345
# Web Console: http://127.0.0.1:8563/

# ── 全局（🟢）─────────────────────────
dashboard                # 实时面板：线程 / 内存 / GC / Runtime
jvm                      # JVM 信息
memory                   # 内存各区
sysprop / sysenv         # 系统属性 / 环境变量
vmoption                 # 查看/修改 JVM 参数

# ── 线程（🟢）─────────────────────────
thread                   # 全部线程
thread -n 5              # CPU Top5 + 栈
thread <id>              # 指定线程栈
thread -b                # 找死锁/阻塞源
thread --state BLOCKED   # 按状态过滤

# ── 类（🟢）───────────────────────────
sc -d com.x.Y            # 类详情（来源 jar / ClassLoader）
sc -d *Y*                # 模糊查同名类
sm com.x.Y               # 方法签名
jad com.x.Y              # 反编译实际字节码
classloader -t           # 类加载器树

# ── 方法（🟡）─────────────────────────
watch com.x.Y m '{params, returnObj, throwExp}' -x 3 -n 5
trace com.x.Y m '#cost > 200' -n 5
stack com.x.Y m -n 3
monitor com.x.Y m -c 5
tt -t -n 50 com.x.Y m    # 录制
tt -l                    # 列出记录
tt -i 1002 -x 3          # 查看单次

# ── 对象（🟢/🟡）──────────────────────
getstatic com.x.Y field
ognl '@com.x.Y@CACHE.size()'
vmtool --action getInstances --className com.x.Y --limit 10

# ── 性能（🟡）─────────────────────────
profiler start -d 30
profiler start --event alloc -d 30
profiler stop --format html --file /tmp/cpu.html

# ── 内存（🔴）─────────────────────────
heapdump --live /tmp/heap.hprof

# ── 配置与收尾 ────────────────────────
logger --name com.x --level debug
logger --name com.x --level info
stop                     # 关闭 Arthas，撤销全部增强
```

### 8.2 症状 → 首条命令

| 你看到的 | 第一条命令 |
|---|---|
| CPU 打满 | `thread -n 5` |
| 接口慢 | `trace <类> <方法> '#cost > 200'` |
| 请求堆积 / 无响应 | `thread -b` 然后 `thread --state BLOCKED` |
| 内存涨 / OOM | `memory`，再 `getstatic` 查静态集合 |
| 返回 500 / 数据错 | `tt -t` 录制，再 `tt -i` 查看 |
| 日志级别不够 | `logger --name <包> --level debug` |
| 发版后行为没变 | `jad <类>` |
| 报 `NoSuchMethodError` | `sc -d <类>` 看 code-source |

### 8.3 异常 / 报错 → 方向

| 报错 | 方向 | 章节 |
|---|---|---|
| `OutOfMemoryError: Java heap space` | 堆泄漏 / 大对象 | 5.5 |
| `OutOfMemoryError: Metaspace` | 动态类生成过多 | 5.5 |
| `OutOfMemoryError: Direct buffer memory` | 堆外内存（Netty） | 5.5 |
| `unable to create new native thread` | 线程数爆炸 | 5.4 |
| `NoSuchMethodError` / `NoClassDefFoundError` | 依赖冲突 | 5.6 |
| `ClassCastException`（同名类） | 类加载器隔离 | 5.6 |
| `Deadlock found` | 锁顺序 | 5.4 |
| `Connection is not available, request timed out` | 连接池耗尽 | 5.2 |
| `GC overhead limit exceeded` | 堆过小或泄漏 | 5.5 |

---

## 附录

### A. Arthas 常用启动参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--pid` | - | 目标进程 ID |
| `--select` | - | 按名称匹配进程 |
| `--target-ip` | 127.0.0.1 | 监听地址 |
| `--telnet-port` | 3658 | telnet 端口 |
| `--http-port` | 8563 | HTTP / Web Console 端口 |
| `--session-timeout` | 1800 | 会话超时（秒） |
| `--tunnel-server` | - | 反向隧道服务端（内网穿透场景） |
| `--agent-id` | - | 隧道场景下的 agent 标识 |
| `-c` / `--command` | - | 启动后执行单条命令 |
| `--batch-mode` | false | 批处理模式，不进入交互 |
| `--repo-mirror` | - | 指定依赖下载镜像（离线环境） |

### B. GC 日志参数模板

**JDK 8 完整版：**

```bash
-Xms8g -Xmx8g
-Xmn4g
-XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-Xloggc:/data/logs/gc.log
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps
-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=50M
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump/
```

**JDK 11+ 完整版：**

```bash
-Xms8g -Xmx8g
-XX:MaxRAMPercentage=75
-XX:+UseG1GC
-Xlog:gc*,gc+heap=debug,gc+age=trace:file=/data/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=50M
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump/
```

> 容器环境优先用 `-XX:MaxRAMPercentage` 而非固定 `-Xmx`，避免超出容器限制被 OOMKilled。

### C. 线程状态含义

| 状态 | 含义 | 排查意义 |
|---|---|---|
| `RUNNABLE` | 正在运行或等待 CPU | 大量 RUNNABLE 且 CPU 高 → 计算密集 |
| `BLOCKED` | 等待进入 synchronized 块 | 大量出现 → 锁竞争 |
| `WAITING` | 无限期等待（`wait` / `park` / `join`） | 卡在下游 IO 或队列，重点看栈 |
| `TIMED_WAITING` | 限时等待（`sleep` / `await(timeout)`） | 大量出现 → 轮询 / 重试 / 超时设置过长 |
| `NEW` / `TERMINATED` | 未启动 / 已结束 | 通常无需关注 |

### D. 参考来源

1. 掘金《Arthas 让线上问题定位变得简单》— 入门全景与命令清单
   https://juejin.cn/post/7530635412848214054
2. 阿里云开发者社区《Java 线上问题排查神器 Arthas 快速上手与原理浅谈》— 命令实操、实战案例、原理
   https://developer.aliyun.com/article/936444
3. CSDN《Arthas 进阶：3 步定位 Java 线上性能坑，CPU 飙升、慢接口排查》— 性能实战与火焰图
   https://blog.csdn.net/nihao2q/article/details/152794785
4. Arthas 官方文档
   https://arthas.aliyun.com/doc/
5. Arthas GitHub
   https://github.com/alibaba/arthas

---

> **本手册的定位**：一份可以贴在工位上照做的操作手册，不是原理教材。
> 遇到手册里没有的故障，回到第 1 章的五层模型，从上往下逐层排除，并用第 1.3 节的证据清单保证不丢现场。
