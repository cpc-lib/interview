# Arthas 实战手册（Web Console 优先 · 场景化）

> 来源：阿里云开发者社区《Java 线上问题排查神器 Arthas》、Arthas 官方文档 Web Console、以及热更新场景的实操流程。
> 更新：2026-12-23　｜　配套：《Java线上故障排查手册.md》（完整版）

---

## 0. 三种入口，先选定一种

| 入口 | 怎么进 | 什么时候用 |
|---|---|---|
| **命令行（telnet）** | `java -jar arthas-boot.jar` | 服务器上直接操作，功能最全 |
| **Web Console** | attach 后浏览器打开 `http://127.0.0.1:8563/` | **推荐入门**，可远程、可截图、命令完全一样 |
| **一次性命令** | `--batch-mode -c "trace com.x.Y m"` | 脚本化、自动化、巡检 |

三个入口背后是同一个会话，敲的命令一字不差。**新手建议从 Web Console 开始**：不用记终端快捷键，输出能直接截图存档，分享给同事也方便。

### 0.1 打开 Web Console（4 步）

```bash
# 1. 挂上去（这一步必须在服务器上做，浏览器替代不了）
java -jar arthas-boot.jar --pid 12345
```

```
# 2. 看到 attach success 即可，终端可以放着不管
# 3. 浏览器打开（默认端口 8563）
http://127.0.0.1:8563/
```

```
# 4. 页面顶部有 IP 和 Port 输入框，填目标地址后点 Connect
```

连接成功后页面会出现 ARTHAS 字符画和一个 `$` 提示符，**和命令行完全一样**，直接敲命令即可。

### 0.2 想从自己电脑连服务器

默认情况下 Arthas **只监听 127.0.0.1**，别人连不上——这是有意的安全设计。要远程连接有两种做法：

| 做法 | 命令 | 风险 |
|---|---|---|
| 改监听地址 | 启动时加 `--target-ip 0.0.0.0` | ⚠️ 端口直接暴露，**不推荐**，除非有安全组和跳板机兜底 |
| 反向隧道（推荐） | 启动 `--tunnel-server` + `--agent-id` | 只出网不开放入站端口，官方推荐的远程方案 |

生产环境请优先用隧道方案或 SSH 端口转发：

```bash
# 本地 8563 转发到服务器 8563，安全且不用改监听
ssh -L 8563:127.0.0.1:8563 user@server
```

### 0.3 两个提升手感的小技巧

```bash
# 输出太多时，扩大回滚行数（默认 1000 行，3.5.5+ 支持）
http://127.0.0.1:8563/?scrollback=3000
```

- **复制粘贴**：3.5.4 之后支持鼠标右键，不用记终端快捷键
- **多标签**：一个浏览器标签跑 `trace`，另一个跑 `thread`，互不干扰（`session` 命令可查看当前所有连接）

---

## 1. 先花 10 分钟练一遍

不亲手敲，看一百遍命令表也记不住。用官方的 `math-game` 做靶子，**所有命令都会产生输出**。

### 1.1 起靶子

```bash
curl -O https://arthas.aliyun.com/math-game.jar
java -jar math-game.jar          # 每秒打印一行质因数分解结果
```

### 1.2 六步练习（Web Console 里粘贴即可）

| 步骤 | 敲什么 | 你该看到什么 | 这一步的意义 |
|---|---|---|---|
| 1 | `dashboard` | 线程列表带 `%CPU`、内存各区 usage、GC 次数 | 建立"先看全局"的习惯 |
| 2 | `thread 1 \| grep 'main('` | `at demo.MathGame.main(MathGame.java:17)` | **定位到类+方法**，后面才有目标 |
| 3 | `jad demo.MathGame` | 完整源码 + `Location: /tmp/math-game.jar` | 确认线上跑的是哪份代码 |
| 4 | `watch demo.MathGame primeFactors returnObj` | 每秒一条，带 `cost` 和返回值 | 看**单次调用**的数据 |
| 5 | `trace demo.MathGame run` | 调用树 + 每个节点耗时 | 看**耗时分布** |
| 6 | `stop` | 连接断开 | 收工必须收干净 |

练完记住这张心智地图：

```
先定位类和方法 → 再决定看什么
├─ thread 1 | grep main(  → 找入口
├─ jad 类名              → 确认代码版本
├─ watch 类 方法         → 看这一次的数据
├─ trace 类 方法         → 看慢在哪
├─ monitor 类 方法       → 看整体趋势
└─ tt 类 方法            → 看历史每一次
```

四个观测命令只差一个字，别记混：**watch 看数据、trace 看耗时、monitor 看趋势、tt 看历史**。

---

## 2. 告警来了，前 60 秒做什么

顺序不能反：

| 顺序 | 动作 | 为什么 |
|---|---|---|
| 1 | 看监控：哪个实例、哪个接口、几点起跳 | 决定去哪台机器，别在健康实例上瞎查 |
| 2 | 确认变更：24h 内有没有发版、改配置、扩缩容 | 一半以上问题由变更引入 |
| 3 | **保现场**：线程栈、GC 日志、应用日志先落地 | 重启后永久消失，唯一不可挽回的一步 |
| 4 | 摘流量：从负载均衡 / 注册中心下线 | 后面可能 dump 或热更 |
| 5 | attach Arthas | 现在才开始查 |

```bash
jstack <pid> > /tmp/s1.txt; sleep 5; jstack <pid> > /tmp/s2.txt; sleep 5; jstack <pid> > /tmp/s3.txt
cp /path/to/gc.log /tmp/gc-$(date +%H%M).log
```

---

## 3. 进去之后，30 秒定方向

```bash
java -jar arthas-boot.jar --pid 12345
dashboard
```

```
dashboard
   │
   ├─ 单线程 %CPU > 50% ─────────────→ 场景 1：CPU 飙高
   ├─ 老年代逼近 100%，Full GC 在涨 ──→ 场景 3：内存问题
   ├─ 线程成片 WAITING / BLOCKED ────→ 场景 4：线程卡死
   ├─ CPU、内存都正常但 RT 高 ───────→ 场景 2：接口变慢
   ├─ 行为异常但指标正常 ────────────→ 场景 6：偶发 500 / 结果错
   └─ 报 NoSuchMethodError 等 ───────→ 场景 7：类加载冲突
```

| 看什么 | 正常参考 | 异常意味着 |
|---|---|---|
| 单线程 `%CPU` | 业务线程 < 30% | 有热点代码在死循环或大量计算 |
| 老年代 usage | < 70% | 接近 100% 且 GC 后不降 = 泄漏 |
| Full GC 次数 | 一天几次 | 一分钟一次 = 严重问题 |
| WAITING 线程占比 | 少量 | 成片出现 = 卡在同一下游或同一把锁 |

---

## 4. 场景手册

### 场景 1：CPU 打到 90%

```bash
thread -n 3            # ① 谁在吃 CPU
```

```
"http-nio-8080-exec-5" Id=23 cpuUsage=92% RUNNABLE
    at java.util.ArrayList.contains(ArrayList.java:466)
    at com.ts.OrderService.filterValid(OrderService.java:88)
```

**怎么读**：`cpuUsage=92%` 说明就是它，栈顶 `contains` 说明 CPU 花在集合查找，不是 IO、不是 GC。若栈顶是 `GCTaskThread`，转场景 3。

```bash
jad com.ts.OrderService                                   # ② 看第 88 行在干什么
trace com.ts.OrderService filterValid -n 3                # ③ 量化耗时
```

```
`---[412.55ms] filterValid()
        +---[min=0.004ms,max=0.147ms,total=398ms,count=2812] java.util.ArrayList:contains()
```

**怎么读**：`count=2812` 是循环次数，`total=398ms` 占父节点 96%，证据坐实。

**结论**：10 万条黑名单用 `ArrayList.contains`，O(n²)。改 `HashSet` 后 CPU 从 92% 回落到 15%。

---

### 场景 2：接口从 50ms 变成 800ms

```bash
monitor com.ts.OrderService createOrder -c 5     # ① 普遍慢还是偶发
```

`avg-rt` 稳定 800ms、`fail-rate` 为 0 → 持续性性能问题。若 avg-rt 正常但个别尖刺 → 是抖动，查 GC 停顿。

```bash
trace com.ts.OrderService createOrder '#cost > 200' -n 5     # ② 慢在哪个子调用
```

```
`---[812.04ms] createOrder()
        +---[12.44ms] com.ts.OrderMapper:selectById()
        +---[768.31ms] com.ts.CouponClient:calc()      ← 问题在这
        |   `---[766.80ms] com.ts.HttpUtil:post()
```

**怎么读**：沿树找**单节点占父节点 80% 以上**的那一层。这里慢在下游 `post()`，不是本服务计算。

```bash
trace com.ts.CouponClient calc --skipJDKMethod false -n 3     # ③ 钻到子调用里
stack com.ts.OrderService createOrder -n 3                    # ④ 谁在调这个接口
```

加 `--skipJDKMethod false` 才能看到 JDK 内部调用，常能看到 `SocketInputStream.read` 占满时间——说明在等对端。

**结论**：下游 P99 劣化到 2.8s，而客户端超时设 3s，线程被长期占用。超时下调 + 加降级 + 推动下游优化。

---

### 场景 3：内存持续上涨，最后 OOM

```bash
memory                        # ① 老年代是否只涨不降
getstatic com.ts.CacheManager instance
ognl '@com.ts.CacheManager@CACHE.size()'   # ② 低成本试探静态缓存
```

**怎么读**：老年代 87% + Full GC 频繁 + GC 后不降 → 真泄漏；GC 后能降到 40% 以下 → 堆太小，调 `-Xmx` 或限流。

```bash
heapdump --live /tmp/heap.hprof      # ③ 确认后导堆快照（🔴 会 STW）
```

> **必须先摘流量、挑低峰。** 用 MAT 打开看两处：`Leak Suspects` 给推断，`Dominator Tree` 排第一的通常就是元凶。

**结论**：`static Map` 无上限无过期。换 Caffeine 设 `maximumSize` + `expireAfterWrite`。

---

### 场景 4：线程卡死 / 请求堆积

```bash
thread -b                 # ① 一键找死锁
```

```
"Thread-9" Id=41 BLOCKED on java.lang.Object@2bacf306 owned by "Thread-10" Id=42
    - blocked on java.lang.Object@2bacf306
    - locked java.lang.Object@7e9046f8 <---- but blocks 1 other threads!
```

**怎么读**：输出直接指出谁在等谁、谁持有锁，按这两把锁的获取顺序查代码即可。

```bash
thread --state BLOCKED        # ② 还有哪些线程被阻塞
thread | grep pool            # ③ 线程池内状态分布
thread 41                     # ④ 看具体线程的完整栈
```

**怎么读**：池内 N 个线程全 `WAITING` 在同一行（如 `SocketInputStream.read`）→ 卡在下游，不是池太小；已到 max 且队列满 → 真容量不足。

---

### 场景 5：热更新修小 Bug（应急）

> 只用于一行判断逻辑写错的紧急止损，改完必须排进发版。

```bash
jad --source-only com.ts.UserService > /tmp/UserService.java    # ① 拿线上真实源码
```

本地改好后编译**不要直接用 javac**——带 package 的类会被输出到子目录，且缺 classpath 会编译失败。用 Arthas 的 `mc`：

```bash
sc -d com.ts.UserService | grep classLoaderHash    # ② 取 hash
mc -c 70dea4e -d /tmp/out /tmp/UserService.java    # ③ 内存编译
redefine /tmp/out/com/ts/UserService.class         # ④ 热替换（路径含包目录）
jad com.ts.UserService                             # ⑤ 验证
```

**三条硬限制**：不能增删字段/方法、不能改方法签名、不能改继承关系，违反报 `attempted to change the schema`。

**特别注意**：`stop` 不会回滚已热更的代码，效果一直持续到重启。必须走正常发版覆盖。

---

### 场景 6：偶发 500 / 结果不对，本地复现不了

这是 `tt` 的主场——**只有它能把"偶发"变成"可回放"**。

```bash
jad com.ts.OrderService createOrder              # ① 先排除发版没生效
tt -t -n 50 com.ts.OrderController createOrder   # ② 开始录制
# 让用户重试一次
tt -l                                            # ③ 找 IS-EXP = true 的那条
tt -i 1001 -x 3                                  # ④ 回放完整现场
```

```
INDEX        1001
IS-EXCEPTION true
PARAMETERS[0] @Order[ orderId=@String[ORD20261223001], amount=@BigDecimal[299.00] ]
THROW-EXCEPTION java.lang.NullPointerException
    at com.ts.OrderService.calcDiscount(OrderService.java:132)
```

**怎么读**：入参完全正常，异常栈精确到行号，到这里就能改代码了。

若怀疑走错分支：

```bash
watch com.ts.OrderService calcDiscount '{target, params, returnObj}' -x 2 -n 5
```

看 `target` 打出的类名——**如果它是 `VipDiscountService` 而你以为在跑 `NormalDiscountService`，就是多态走错了实现**，这类问题日志里永远看不出来。

> `tt` 会缓存入参对象，`-n` 设小（≤100），用完 `tt --delete-all`。

---

### 场景 7：类加载冲突 / 发版无效

```bash
sc -d com.ts.OrderService            # ① 类从哪个 jar、哪个 ClassLoader 加载
sc -d *OrderService*                 # ② 是否有同名类多份
classloader -t                       # ③ 类加载器继承树
jad com.ts.OrderService              # ④ 反编译看真实字节码
```

**怎么读**：

- 同一个类名出现**多个不同的 `code-source`** → 依赖冲突
- `classLoaderHash` 与预期不符 → 被父加载器或其它 agent 抢先加载
- `jad` 出来的代码与本地不一致 → jar 没替换

---

## 5. 原理与边界：知道它做不到什么

Arthas 基于 **Java Agent + 字节码增强**：通过 `VirtualMachine.attach` 挂到目标 JVM，`loadAgent` 时把 `arthas-agent.jar` 注入，再用 ASM 在方法入口/出口织入 Spy 回调，从而拿到入参、返回值、异常和耗时。

由此推出三条硬边界：

| 边界 | 后果 |
|---|---|
| 只能观测**已加载**的类，且方法要真的被调用 | 没有流量就抓不到 |
| 增强有开销 | 高频方法要加 `-n`，用完 `-E` 清理 |
| 不持久化 | 重启即失效，不能当监控用 |

所以正确分工是：**监控发现异常 → Arthas 抓单点证据 → 堆 dump / MAT 做最终确认 → 修复 → 补监控**。

---

## 6. 收尾：定位不是终点

```bash
trace -E                              # 清除所有 trace 增强
monitor -E                            # 清除所有 monitor 增强
tt --delete-all                       # 清空 tt 缓存（占内存）
logger --name com.ts --level info     # 日志级别调回
stop                                  # 关闭 Arthas
rm -f /tmp/*.hprof /tmp/cpu.html      # 清理临时文件
```

### 写一份能复用的结论

| 项 | 示例 |
|---|---|
| 现象 | 下单接口 RT 从 50ms 涨到 600ms，CPU 92% |
| 影响面 | 3 台实例全部受影响，10:20~10:45 共 2140 笔延迟 |
| 根因 | 黑名单 10 万条用 `ArrayList.contains`，O(n²) |
| 证据 | `thread -n 3` 栈顶 + `trace` 的 `count=2812,total=398ms` |
| 修复 | 改 `HashSet`，已发版验证 |
| 预防 | 已加该方法 RT 监控，P99 > 200ms 告警 |

**最后一步永远是补监控。** 这次靠 Arthas 抓到，说明现有监控看不到这一层；补上之后，同类问题会在告警阶段被发现，而不是用户投诉阶段。

---

## 7. 备查卡

### 7.1 症状 → 首条命令

| 症状 | 命令 | 场景 |
|---|---|---|
| CPU 高 | `thread -n 5` | 1 |
| 接口慢 | `trace 类 方法 '#cost > 200'` | 2 |
| 内存涨 | `memory` | 3 |
| 卡死 / 堆积 | `thread -b` | 4 |
| 热更修 Bug | `jad` → `mc` → `redefine` | 5 |
| 偶发 500 | `tt -t -n 50 类 方法` | 6 |
| `NoSuchMethodError` | `sc -d 类名` | 7 |

### 7.2 七个观测命令的分工

| 命令 | 回答什么 | 关键参数 |
|---|---|---|
| `watch` | 这一次调用的入参/返回值/异常 | `-x` 层级、`-n`、`-e` 只看异常 |
| `trace` | 耗时花在哪个子调用 | `#cost`、`-n`、`--skipJDKMethod false` |
| `stack` | 这个方法被谁调用 | `-n` |
| `monitor` | 一段时间内的 RT/QPS/失败率 | `-c` 周期（秒） |
| `tt` | 历史每一次调用 | `-t` 录制、`-l` 列表、`-i` 查看 |
| `thread` | 哪个线程在忙、卡在哪 | `-n`、`-b`、`--state` |
| `jad` | 线上真实字节码 | `--source-only` |

### 7.3 风险等级

| 等级 | 命令 | 要求 |
|---|---|---|
| 🟢 低 | `dashboard` `thread` `jvm` `memory` `sc` `jad` `getstatic` | 可长期运行 |
| 🟡 中 | `watch` `trace` `stack` `monitor` `tt` `profiler` `ognl` | 必须 `-n`，用完 `-E` |
| 🔴 高 | `heapdump` `redefine` `mc` `vmtool forceGc` | 先摘流量、低峰、事后发版 |

### 7.4 启动参数

```bash
java -jar arthas-boot.jar --pid 12345           # 指定进程
java -jar arthas-boot.jar --select OrderApp     # 按名字选
java -jar arthas-boot.jar --target-ip 0.0.0.0   # 远程连（有风险，优先用 ssh -L）
java -jar arthas-boot.jar --repo-mirror aliyun  # 下载慢换镜像
java -jar arthas-boot.jar -h                    # 全部参数
```

---

> **一页记住**：
> attach → 浏览器开 8563 → `dashboard` 定方向 → `thread` 找线程 → `jad` 找代码 → `trace`/`watch`/`tt` 取证 → `stop` 收尾 → 补监控。
