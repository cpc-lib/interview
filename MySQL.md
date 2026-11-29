# MySQL 核心原理、InnoDB 与 Spring 事务面试笔记

> **内容范围**：索引与 B+Tree、数据页与 Buffer Pool、查询优化器、MVCC 与 InnoDB 锁、Spring Boot `@Transactional` 原理与传播行为、`NOT_SUPPORTED` 专题、读写分离与主库高可用、分布式事务演进、生产排障。
>
> **适用基线（2026）**：**MySQL 8.4 LTS / 9.x Innovation**、InnoDB；Spring Boot 3.x、Spring Framework 6.2、Java 21、MyBatis / MyBatis-Plus。MySQL 8.0 已进入支持末期（约 2026 年停止可用），文中以 8.4+ 为主，并在出现差异处标注 8.0 兼容性。
>
> **定位**：面试冲刺 + 原理深挖。每个高频考点后附「面试追问」与「易错点」；SQL / Java 片段以原理为主，生产执行 DDL、加锁或调参前务必先在测试环境验证。
>
> **图表说明**：含多张可渲染的 Mermaid 流程图、时序图和结构图，请用支持 Mermaid 的编辑器（VS Code + Mermaid 预览、Obsidian、GitHub 等）查看；纯文本查看器会显示源码。

## 目录

1. [总览：从一次请求到数据持久化](#1-总览从一次请求到数据持久化)
2. [InnoDB 索引本质与 B+Tree 原理](#2-innodb-索引本质与-btree-原理)
3. [数据页、Buffer Pool 与参数调优](#3-数据页buffer-pool-与参数调优)
4. [一条 SELECT 的执行过程与查询优化器](#4-一条-select-的执行过程与查询优化器)
5. [MVCC：版本链、Undo Log 与 Read View](#5-mvcc版本链undo-log-与-read-view)
6. [InnoDB 锁：S/X、记录锁、间隙锁、临键锁与死锁](#6-innodb-锁sx记录锁间隙锁临键锁与死锁)
7. [事务基础：ACID 与隔离级别](#7-事务基础acid-与隔离级别)
8. [Spring `@Transactional` 原理与事务传播行为](#8-spring-transactional-原理与事务传播行为)
9. [高可用：读写分离一致性与主库宕机切换](#9-高可用读写分离一致性与主库宕机切换)
10. [分布式事务演进](#10-分布式事务演进)
11. [生产排查：SQL 与 Spring 配置](#11-生产排查sql-与-spring-配置)
12. [最佳实践、常见误区与学习路线](#12-最佳实践常见误区与学习路线)
13. [官方参考资料](#13-官方参考资料)

## 阅读指南：先建立整体画面

这份笔记细节较多，不建议第一遍就逐行硬背。

- **第一遍理解主线**：按 `1 → 2 → 4 → 5 → 6 → 7 → 8` 阅读，只看每章的「本章先懂」和示例。
- **第二遍准备面试**：重点掌握 `2.3～2.5`、`4.2～4.3`、`5.3～5.5`、`6.2`、`7.1～7.2`、`8.3～8.5`，并练习脱稿讲清楚。
- **第三遍联系实战**：再读参数调优、高可用、分布式事务和生产排查。

用一次「创建订单」把所有知识串起来：

```text
Controller 调用 Service 代理
  → Spring 决定事务在哪里开始、提交或回滚
  → MySQL Server 解析 SQL，优化器选择索引和执行方式
  → InnoDB 通过 B+Tree 找到数据页，优先读 Buffer Pool
  → 普通查询用 MVCC 读取快照，写入和锁定读使用锁
  → Undo 支持回滚，Redo 支持崩溃恢复，Binlog 支持主从复制
  → Spring 提交或回滚整个本地事务
```

先记住 7 个核心概念，后面的细节都是在解释它们：

| 概念 | 解决的问题 | 一句话理解 |
|---|---|---|
| B+Tree 索引 | 怎么少扫描数据 | 用有序目录快速缩小查找范围 |
| Buffer Pool | 怎么少读磁盘 | 把常用数据页放在内存里 |
| MVCC / Read View | 普通查询看哪个版本 | 给事务一份可见性规则，而不是复制整张表 |
| 锁 | 并发写入怎么避免冲突 | 让会冲突的操作按规则等待 |
| Undo Log | 怎么回滚、怎么构造旧版本 | 保存重建历史版本所需的信息 |
| Redo Log | 崩溃后怎么恢复已提交修改 | 先持久化修改日志，再慢慢刷数据页 |
| Spring 事务代理 | 哪些 SQL 同属一个业务事务 | 在方法调用前后开启、提交或回滚事务 |

---

## 1. 总览：从一次请求到数据持久化

> **本章先懂**：SQL 执行分为两层——MySQL Server 决定「怎么执行」，InnoDB 负责「实际读写」；Spring 不参与 SQL 优化，只负责事务边界。

**图 1｜从 HTTP 请求到 InnoDB 的完整链路**

```mermaid
flowchart TD
    A["HTTP 请求"] --> B["Spring Controller / Service"]
    B --> C["Spring AOP 事务代理"]
    C --> D["MyBatis / JDBC / Connector-J"]
    D --> E["MySQL Server：连接与权限检查"]
    E --> F["SQL Parser：解析与语义处理"]
    F --> G["Optimizer：生成执行计划"]
    G --> H["Executor：执行计划"]
    H --> I["InnoDB：B+Tree / MVCC / 锁"]
    I --> J{"目标页在 Buffer Pool 中？"}
    J -->|是| K["读取缓存数据页"]
    J -->|否| L["从 SSD / 磁盘载入数据页"]
    L --> K
    K --> H
    H --> M["ResultSet / Java 对象"]
    M --> N["返回 HTTP 响应"]
    C -.-> O["TransactionManager：提交或回滚"]
    O -.-> I
    classDef spring fill:#e2ecff,stroke:#577eb3,color:#17365b;
    classDef engine fill:#e0f3e8,stroke:#4b946a,color:#195637;
    class A,B,C,D,M,N spring;
    class I,J,K,L engine;
```

> 查询过程中 Executor 与 InnoDB 通常会多次交互，不是仅访问一次数据页。

把长链路压缩成三个问题，就能分清各组件的职责：

1. **谁决定事务边界？** Spring 事务管理器：开启、参与、挂起、提交或回滚事务。
2. **谁决定 SQL 怎么执行？** MySQL Server：解析 SQL、检查权限，优化器生成执行计划。
3. **谁真正读写数据？** InnoDB：访问 B+Tree 和数据页，处理 MVCC、锁、Undo 与 Redo。

因此，「Spring 事务」和「MySQL 事务」不是两套互不相干的机制，而是 **Spring 通过事务管理器控制数据库连接上的事务边界，具体并发与持久化仍由 InnoDB 完成**。

**面试追问**：应用侧慢一定是数据库慢吗？
**答**：不一定。要分层定位——获取连接（连接池排队）、网络往返、SQL 执行、ORM 映射、JSON 序列化、下游 RPC 都可能是瓶颈。数据库里只需 20ms 的 SQL，HTTP 响应可能因连接池等待或序列化耗时数百毫秒。

---

## 2. InnoDB 索引本质与 B+Tree 原理

> **本章先懂**：索引的价值是「少访问数据页」，不是「建了就快」。聚簇索引的叶子保存完整行；二级索引的叶子保存「索引列 + 主键」，所需列不够时才回表。

### 2.1 为什么需要索引

假设表有 1000 万条记录：

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    age INT,
    email VARCHAR(255)
) ENGINE=InnoDB;

SELECT * FROM users WHERE username = 'zhangsan';
```

若 `username` 没有合适索引，可能需要扫描大量行并逐行判断，全表扫描近似 **O(N)**。创建索引后：

```sql
CREATE INDEX idx_users_username ON users(username);
```

InnoDB 为索引键建立 **B+Tree**，搜索时按有序键从根节点一路缩小范围。

### 2.2 B+Tree 的关键结构

InnoDB 使用 **B+ 树**作为索引的物理数据结构，默认每个节点对应一个 **16KB 的数据页（Page）**。

**图 2｜B+Tree 三层索引结构**

```mermaid
flowchart TB
    R["根索引页：分隔键"]
    I1["内部索引页 A"]
    I2["内部索引页 B"]
    L1["叶子页：A～F"]
    L2["叶子页：G～M"]
    L3["叶子页：N～T"]
    L4["叶子页：U～Z"]
    R --> I1
    R --> I2
    I1 --> L1
    I1 --> L2
    I2 --> L3
    I2 --> L4
    L1 <-.-> L2
    L2 <-.-> L3
    L3 <-.-> L4
    classDef internal fill:#dceaff,stroke:#638fcb,color:#1f426f;
    classDef leaf fill:#def4e7,stroke:#69a884,color:#1d6644;
    class R,I1,I2 internal;
    class L1,L2,L3,L4 leaf;
```

- **非叶子节点（内部节点）**：仅存放 **索引键（Key）** 和 **指向下一层子节点的指针（Page Number，约 6 字节）**，不存行数据。目的是最大化扇出（Fan-out）——一页 16KB 可存放上千个键值对与指针，将 B+ 树高度控制在 **2~4 层**，千万级数据通常只需 **2~3 次磁盘 I/O**，且非叶子节点常驻 Buffer Pool，实际几乎零磁盘 I/O。
- **叶子节点**：存放最终数据载荷（聚簇索引存完整行；二级索引存索引列 + 主键）。所有叶子节点之间通过 **双向指针** 连接，使 **范围查询（`BETWEEN`、`>`、`<`）和 `ORDER BY`** 无需回溯上层，直接顺链表扫描。
- **大扇出**：B+Tree 搜索复杂度近似 **O(log_F N)**，`F` 为扇出。数据库真正重要的是「索引能否显著减少访问的数据页及随机 I/O」。

### 2.3 聚簇索引与二级索引【必考】

**图 3｜二级索引查询、回表和覆盖索引分支**

```mermaid
flowchart TD
    Q["WHERE tenant_id = 1001"] --> S["访问 idx_tenant 二级索引 B+Tree"]
    S --> P["得到 tenant_id + 主键 id"]
    P --> D{"所需列都被索引覆盖？"}
    D -->|是| C["覆盖索引：直接返回所需列"]
    D -->|否| B["通过主键访问 PRIMARY 聚簇索引"]
    B --> F["聚簇索引叶子记录：获取完整行"]
    F --> O["返回 id / user_id / amount 等列"]
    classDef yes fill:#ddf4e7,stroke:#5da97c,color:#175a37;
    classDef no fill:#ffeddc,stroke:#cb9458,color:#814e1a;
    class C yes;
    class B,F no;
```

两者核心区别在于 **数据行是否与索引存储在一起**：

| 维度 | 聚簇索引 (Clustered Index) | 非聚簇 / 二级索引 (Secondary Index) |
|---|---|---|
| 叶子节点存储内容 | **完整的行数据**（所有字段，含隐藏列 `DB_TRX_ID`、`DB_ROLL_PTR`） | **索引列的值 + 主键值**（不含其他非索引字段） |
| 物理存储顺序 | 表数据按主键顺序物理存储（逻辑连续，双向链表连接） | 仅索引键有序，与表数据物理顺序无关 |
| 数量限制 | 每张表 **有且仅有 1 个**（默认主键；无主键选第一个非空唯一索引；再无则 InnoDB 生成隐藏 `DB_ROW_ID`） | 每张表可 **多个**（普通、联合、唯一等） |
| 查询效率 | 直接命中数据，**无需回表** | 若查询含非索引列，需拿主键再去聚簇索引查一次（**回表**） |

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    amount DECIMAL(12,2) NOT NULL,
    created_at DATETIME NOT NULL,
    KEY idx_tenant (tenant_id)
) ENGINE=InnoDB;

-- idx_tenant 叶子记录含主键 id → 覆盖索引，无需回表
SELECT id, tenant_id FROM orders WHERE tenant_id = 1001;

-- user_id、amount 不在索引中 → 需回表
SELECT id, user_id, amount FROM orders WHERE tenant_id = 1001;
```

二级索引的第二步叫 **回表**；若所需列全部能从二级索引取得，则属于 **覆盖索引**，可避免回表。

### 2.4 联合索引与最左前缀【必考】

```sql
CREATE INDEX idx_tenant_user_time ON orders(tenant_id, user_id, created_at);
```

排序规则：**先按 `tenant_id`；相同再按 `user_id`；再相同按 `created_at`**。

**最左前缀原则**：要用联合索引的有序前缀**缩小扫描范围**，条件应从最左列开始；缺少最左列时，不能利用这棵树的排序直接定位。它描述的是索引访问方式，不等于「缺少首列就必然全表扫描」。

| 条件 | 索引利用情况 |
|---|---|
| `tenant_id = ?` | 可高效定位前缀 |
| `tenant_id = ? AND user_id = ?` | 可使用更长等值前缀 |
| 前两列等值 + `created_at` 范围 | 可定位更窄有序范围 |
| 仅 `user_id = ?` | 不能直接利用最左前缀定位（全局 `b` 无序） |
| `tenant_id = ? AND created_at >= ?` | 按 `tenant_id` 定位，第三列不参与范围缩减 |

- **范围查询阻断**：`WHERE a = 1 AND b > 2 AND c = 3`，`a`、`b` 可走索引，但 `b > 2` 范围内的 `c` 无序，因此 `c` 无法用于定位（可用于索引下推过滤）。
- **覆盖索引**：`SELECT` 所有字段都在联合索引中时，直接从二级索引叶子返回，避免回表。
- **索引下推（ICP, Index Condition Pushdown）**：MySQL 5.6+，对无法利用有序性定位的字段（如上例 `c = 3`），存储引擎层在回表前直接用二级索引中已有的 `c` 值过滤，减少无效回表。

> 最左前缀并非「跳过首列后索引绝对无用」——索引覆盖、索引扫描、优化器的特殊访问方式要区别看待。

### 2.5 索引未必提高速度

以下场景更可能失去索引优势：

- `LIKE '%abc'` 前导通配符。
- 对索引列施加函数或运算，如 `YEAR(created_at) = 2026`（可用函数索引改写：`CREATE INDEX idx_year ON orders((YEAR(created_at)))`，MySQL 8.0.13+ 支持函数索引）。
- 返回整表大量数据、低选择性条件、过多回表。
- 与 `ORDER BY` / JOIN 条件不匹配的索引设计。
- 为每列单独建索引，而不考虑高频组合查询。

**原则：先观察 SQL 的谓词、返回列、排序与访问频率，再设计索引。**

**面试追问**：为什么有时加了索引优化器反而走全表扫描？
**答**：索引失配时回表比例过高（20%~30% 只是常见经验值，并非固定阈值），大量随机 I/O 总成本可能高于全表顺序扫描，优化器会主动放弃索引——见第 4 节。

---

## 3. 数据页、Buffer Pool 与参数调优

> **本章先懂**：数据页是 InnoDB 读写和缓存的基本单位，Buffer Pool 缓存这些数据页。线上调优应先检查 SQL 和索引，最后才调整参数；内存参数不是越大越好。

### 3.1 数据页是否越大越好

**图 4｜查询访问数据页时的 Buffer Pool 判定**

```mermaid
flowchart TD
    A["InnoDB 需要访问某个数据页"] --> B{"Buffer Pool 中已有该页？"}
    B -->|命中| C["访问内存中的页面"]
    B -->|未命中| D["从存储设备读取整页"]
    D --> E["将页载入 Buffer Pool"]
    E --> C
    C --> F["在页内定位索引记录 / 数据记录"]
    F --> G["向执行器提供记录"]
    classDef hot fill:#ddf4e7,stroke:#4f9e73,color:#155b39;
    classDef cold fill:#fff0db,stroke:#cf9855,color:#774514;
    class C,E hot;
    class D cold;
```

InnoDB 默认页大小 **16KB**；可选 4/8/16/32/64KB：

```sql
SHOW VARIABLES LIKE 'innodb_page_size';
```

| 因素 | 较小页 | 较大页 |
|---|---|---|
| B+Tree 扇出 / 高度 | 扇出小、可能较高 | 扇出大、可能较低 |
| 随机读一条小记录 | 无关数据少 | 无关数据多 |
| 大范围扫描 | 需访问更多页 | 更少页 |
| Buffer Pool 缓存粒度 | 更细 | 更粗 |

**关键问题**不是「页是否最大」，而是：每条 SQL 访问多少不同页？这些页是否在 Buffer Pool？查询有无空间/时间局部性？

- **推荐**：常规 OLTP 保留 16KB，除非基准测试说明其他页大小明显更好。
- **重要限制**：`innodb_page_size` 只能在初始化实例前配置；已初始化实例不能动态修改，不同页大小的实例不能直接混用原有 InnoDB 数据文件。

### 3.2 Buffer Pool 是重点，但不是越大越好

- 缓存聚簇索引页、二级索引页和脏页等；命中后不必再从磁盘加载。
- 独立数据库服务器可占内存较大比例，但必须预留连接、临时表、排序、系统缓存及操作系统空间；非独立服务器还要为其他应用留内存。
- **索引失配造成的大扫描，即使完全命中 Buffer Pool，仍可能浪费大量 CPU。**

### 3.3 `my.cnf` 关键参数

| 参数 | 影响 | 调优原则 |
|---|---|---|
| `innodb_buffer_pool_size` | InnoDB 数据/索引页缓存 | 优先看真实读盘与内存余量 |
| `innodb_redo_log_capacity` | Redo 容量及检查点压力（8.0.30+ 替代 `innodb_log_file_size`） | 写入密集场景结合检查点指标 |
| `innodb_flush_log_at_trx_commit` | 事务提交日志持久化 | 优先保证数据安全（重要数据设 1） |
| `sync_binlog` | Binlog 持久化 | 与持久性/复制要求匹配（1 = 每次事务同步） |
| `innodb_io_capacity` / `_max` | 后台刷脏页 I/O 预算 | 按设备能力与刷盘瓶颈测试 |
| `innodb_flush_method` | InnoDB 文件 I/O 方式 | 随版本/系统而异，不盲目改 |
| `tmp_table_size` | 内部内存临时表大小限制 | 结合磁盘临时表与查询形态 |
| `temptable_max_ram` | TempTable 引擎全局 RAM 限额 | 关注并发复杂查询总内存 |
| `sort_buffer_size` | 部分排序的会话缓冲 | 不能替代合适索引，不宜全局过大 |
| `join_buffer_size` | 部分 JOIN 缓冲 | 优先保证连接键索引 |
| `max_connections` | 最大连接数 | 与 HikariCP 总连接池规模匹配 |
| `thread_cache_size` | 线程复用 | 频繁建连有效，优先连接池 |
| `table_open_cache` | 打开表的缓存 | 据表数量、`Opened_tables` 观察 |
| `slow_query_log` / `long_query_time` | 慢 SQL 诊断 | 按负载开启并设阈值 |

**不要把排序/连接缓冲全部调大**：这类内存按连接或执行操作分配，高并发下设太大会造成内存压力，优先找能支持过滤/JOIN/ORDER BY 的索引。

一个保守示例（非通用最优）：MySQL 8.4、8 核、16GB、独立服务器、SSD/NVMe、OLTP 读写混合：

```ini
[mysqld]
innodb_buffer_pool_size = 10G
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1
innodb_redo_log_capacity = 1G
max_connections = 200
sort_buffer_size = 256K
join_buffer_size = 256K
slow_query_log = ON
long_query_time = 1
log_output = FILE
```

### 3.4 GLOBAL、SESSION、SQL 与 TABLE 的配置范围

**图 5｜参数作用域如何决定实际生效值**

```mermaid
flowchart TD
    A["需要设置一个 MySQL 参数"] --> B{"该参数支持什么作用域？"}
    B -->|仅实例级| G["GLOBAL / 配置文件：整个实例生效"]
    B -->|GLOBAL + SESSION| S["新连接继承 GLOBAL 默认值"]
    S --> T{"当前连接执行 SET SESSION？"}
    T -->|是| U["当前连接采用 SESSION 值"]
    T -->|否| V["当前连接保留继承的值"]
    U --> W{"本条 SQL 使用受支持的 SET_VAR？"}
    V --> W
    W -->|是| X["仅本条 SQL 临时采用 SET_VAR 值"]
    W -->|否| Y["采用当前 SESSION 值"]
    B -->|支持 TABLE 选项| Z["ALTER TABLE：对指定表配置对应选项"]
    classDef scope fill:#e1edff,stroke:#7295c6,color:#1d4873;
    classDef item fill:#def3e7,stroke:#61a57f,color:#1d6240;
    class G,S,Z scope;
    class X,Y item;
```

> 不是所有参数都支持四级覆盖；例如 `innodb_buffer_pool_size` 不能通过 SESSION 或 TABLE 调整。

| 作用域 | 配置方式 | 举例 |
|---|---|---|
| 实例/全局 | `my.cnf`、`SET GLOBAL`、`SET PERSIST` | `innodb_buffer_pool_size`、`max_connections` |
| 当前连接/会话 | `SET SESSION` | `sort_buffer_size`、`join_buffer_size` |
| 单条 SQL | `/*+ SET_VAR(...) */` | 对个别排序 SQL 提高 `sort_buffer_size` |
| 数据表 | `ALTER TABLE` 表选项 | `STATS_PERSISTENT`、`STATS_SAMPLE_PAGES`、`ROW_FORMAT` |

```sql
SHOW GLOBAL VARIABLES LIKE 'sort_buffer_size';
SHOW SESSION VARIABLES LIKE 'sort_buffer_size';
SET SESSION sort_buffer_size = 4194304;   -- 仅当前连接
SET GLOBAL sort_buffer_size = 1048576;    -- 新建连接默认值，不影响既有会话

SELECT /*+ SET_VAR(sort_buffer_size = 4M) */ *
FROM orders WHERE tenant_id = 1001 ORDER BY created_at DESC;
```

`SET_VAR` 是优化器提示，只有支持的变量才生效，用 `SHOW WARNINGS` 检查是否被忽略。

**误区**：「全局一定优先，会覆盖表或会话配置」。不同变量支持不同作用域，只有支持相应作用域的设置才存在覆盖关系。**也不支持给一张表单独分配 Buffer Pool**——Buffer Pool 是 InnoDB 实例级共享缓存。

---

## 4. 一条 SELECT 的执行过程与查询优化器

> **本章先懂**：解析器弄清「SQL 是什么意思」，优化器估算「怎样执行成本低」，执行器按计划调用 InnoDB。`EXPLAIN` 看优化器的估计，`EXPLAIN ANALYZE` 看实际执行结果。

### 4.1 执行链路

**图 6｜SELECT 处理流水线与主要性能瓶颈**

```mermaid
flowchart TD
    A["连接池取得 JDBC Connection"] --> B["客户端发送 SELECT"]
    B --> C["连接 / 认证 / 权限与元数据检查"]
    C --> D["SQL 词法与语法解析"]
    D --> E["语义解析：表、列、表达式"]
    E --> F["优化器：统计信息与成本估算"]
    F --> G["执行计划：索引扫描、JOIN、排序等"]
    G --> H["执行器迭代执行"]
    H --> I["InnoDB：索引 / 数据页 / MVCC"]
    I --> H
    H --> J["过滤 / 聚合 / 排序 / LIMIT（按计划执行）"]
    J --> K["MySQL 协议发送结果集"]
    K --> L["JDBC / MyBatis 映射并返回"]
    classDef opt fill:#dceaff,stroke:#6d93c5,color:#1b4679;
    classDef io fill:#f8ebd7,stroke:#c99b59,color:#744713;
    class F,G opt;
    class I io;
```

| 阶段 | 工作 | 主要性能关注点 |
|---|---|---|
| 连接管理 | JDBC/连接池发送 SQL | 获取连接等待、网络往返 |
| 解析 | 词法、语法解析，生成内部结构 | SQL 复杂度与频繁解析 |
| 语义与权限 | 解析表列、检查权限、类型 | 解析及字典开销 |
| 优化器 | 选择索引、访问顺序、JOIN、排序策略 | 行数估算、统计信息、执行计划 |
| 执行器 | 按计划获取、过滤、聚合或排序 | 无效扫描、排序、临时表 |
| InnoDB | B+Tree、Buffer Pool、MVCC、锁 | 回表、页面未命中、长版本链 |
| 返回 | 协议输出结果给客户端 | 结果集大小、传输、ORM 映射 |

> 不是固定「先过滤全部行，再排序全部行」：优化器可能用索引消除排序，也可能需要临时表或额外排序。**MySQL 8.0 已移除旧式 Query Cache**：Buffer Pool 缓存的是数据/索引页，不是任意 SELECT 的完整结果集。

### 4.2 优化器：RBO 与 CBO【高频】

优化器位于解析器之后、执行器之前，生成**成本最低的执行计划**。

1. **逻辑优化（RBO，基于规则）**：
   - 常量传递与折叠：`a = b AND b = 5` → `a = 5 AND b = 5`。
   - 死码消除：`WHERE 1 = 0` 直接短路。
   - 子查询重写：部分 `IN` 子查询转半连接（Semi-Join）。
   - 外连接消除：`WHERE` 明确过滤右表非空字段时，`LEFT JOIN` 退化为 `INNER JOIN`。
2. **物理优化（CBO，基于成本）**：
   - **总成本 = I/O 成本 + CPU 成本**（默认读一个数据页 I/O 成本 `1.0`，检测一条记录 CPU 成本 `0.2`）。
   - 结合统计信息（`SHOW TABLE STATUS`、索引基数 `Cardinality`、**直方图 Histogram**，8.0 起支持）估算不同索引的扫描行数与回表代价。
   - **索引失效的本质**：当回表比例过高（常见经验值是超过全表 **20%~30%**，并非固定阈值）时，大量随机 I/O 总成本可能高于全表顺序扫描，优化器主动放弃索引——不是「出 Bug」。

### 4.3 EXPLAIN 与 EXPLAIN ANALYZE

```sql
EXPLAIN
SELECT id, user_id, amount FROM orders
WHERE tenant_id = 1001 ORDER BY created_at DESC LIMIT 10;

EXPLAIN ANALYZE          -- 8.0.18+，实际执行查询，返回运行时耗时/实际行数/循环次数
SELECT id, user_id, amount FROM orders
WHERE tenant_id = 1001 ORDER BY created_at DESC LIMIT 10;
```

- `EXPLAIN` 展示估算与计划；`EXPLAIN ANALYZE` 实际执行并给运行时数据。
- 重点看：`key`、`type`、`rows`、`Extra`、是否排序与回表、实际返回行数及耗时。
- 估算与实际偏差大时，考虑 `ANALYZE TABLE` 更新统计信息或调整采样页。

---

## 5. MVCC：版本链、Undo Log 与 Read View【必考】

> **本章先懂**：普通 `SELECT` 不直接争夺行锁，而是按 Read View 判断哪个历史版本可见。RC 每条快照读使用新视图；RR 在同一事务内复用第一次快照读的视图，所以同一事务反复查询的结果更稳定。

**MVCC（Multi-Version Concurrency Control）** 通过保存数据的多个历史版本，让「读不阻塞写、写不阻塞读」（读写不冲突），高效实现 **RC** 与 **RR**。

### 5.1 一次并发读写示例

```sql
CREATE TABLE account (id BIGINT PRIMARY KEY, balance DECIMAL(12,2) NOT NULL) ENGINE=InnoDB;
INSERT INTO account VALUES (1, 1000.00);

-- 事务 A
START TRANSACTION;
UPDATE account SET balance = 800 WHERE id = 1;   -- 暂不 COMMIT

-- 事务 B（RC/RR 下普通 SELECT）
SELECT balance FROM account WHERE id = 1;          -- 读到旧版本 1000.00
```

B 通常读到可见的旧版本 `1000.00`，而不是等待 A 或读到未提交的 `800`——这就是一致性快照读。

### 5.2 三大底层基石

**图 7｜当前记录与 Undo 版本链**

```mermaid
flowchart LR
    V3["聚簇索引当前行 V3<br/>TRX_ID=300<br/>balance=600"] -->|"ROLL_PTR"| U2["Undo：重建 V2<br/>TRX_ID=200<br/>balance=800"]
    U2 -->|"更早的 Undo"| U1["Undo：重建 V1<br/>TRX_ID=100<br/>balance=1000"]
    classDef current fill:#dceaff,stroke:#6d93c5,color:#1b4679;
    classDef historical fill:#e0f4e8,stroke:#67a784,color:#175d3b;
    class V3 current;
    class U2,U1 historical;
```

> 逻辑版本链，不是表中同时存在三条完整行；Undo 提供回滚和构造旧版本所需的信息。

1. **隐藏字段**（聚簇索引每行记录维护）：
   - `DB_TRX_ID`（6 字节）：最近修改该行的事务 ID。
   - `DB_ROLL_PTR`（7 字节）：指向 Undo Log 上一版本的回滚指针。
   - `DB_ROW_ID`（6 字节）：无主键时 InnoDB 自动生成聚簇索引用的隐藏行 ID，不是每张表都有。
2. **Undo Log 版本链**：每次 `UPDATE`/`DELETE` 前，先把旧数据拷贝至 Undo Log，再更新当前行的 `DB_TRX_ID` 并用 `DB_ROLL_PTR` 串联成按时间倒序的版本链。
3. **ReadView（一致性视图）**：执行普通 `SELECT`（快照读）时生成，含 4 个核心属性：
   - `m_ids`：生成时系统中**活跃（未提交）事务 ID 列表**。
   - `min_trx_id`：`m_ids` 中的最小值。
   - `max_trx_id`：生成时系统应分配给**下一个新事务**的 ID。
   - `creator_trx_id`：生成该 ReadView 的当前事务 ID。

### 5.3 可见性判断算法【必考】

**图 8｜Read View 版本可见性判断（简化）**

```mermaid
flowchart TD
    A["读取记录版本，获得其 TRX_ID"] --> B{"是当前事务自己的修改？"}
    B -->|是| Y["版本可见"]
    B -->|否| C{"TRX_ID 早于 Read View 下界？"}
    C -->|是| Y
    C -->|否| D{"TRX_ID 达到或超过上界？"}
    D -->|是| N["版本不可见"]
    D -->|否| E{"TRX_ID 在快照活跃集合中？"}
    E -->|否| Y
    E -->|是| N
    N --> F{"存在更早的 Undo 版本？"}
    F -->|是| A
    F -->|否| Z["当前快照下无可见版本"]
    classDef green fill:#dff5e6,stroke:#66a77d,color:#175e3c;
    classDef orange fill:#fff0dd,stroke:#c7955c,color:#7a4818;
    class Y green;
    class N,F orange;
```

顺着版本链遍历，拿每个历史版本的 `trx_id`，四步比对：

1. `trx_id == creator_trx_id`：当前事务自己修改的，**可见**。
2. `trx_id < min_trx_id`：生成 ReadView 前已提交，**可见**。
3. `trx_id >= max_trx_id`：生成 ReadView 后才开启的事务修改的，**不可见**，沿链表找旧版本。
4. `min_trx_id <= trx_id < max_trx_id`：看 `trx_id` 是否在 `m_ids` 中——**在则不可见（未提交），不在则可见（已提交）**。

**用一组数字走一遍**，比背四条规则更容易理解：

- 版本链从新到旧为 `300 → 200 → 100`；事务 100 早已提交。
- 当前事务是 250，它创建 Read View 时，事务 200 和 250 仍未提交，下一个将分配的事务 ID 是 300。
- 因此 `m_ids = [200, 250]`、`min_trx_id = 200`、`max_trx_id = 300`、`creator_trx_id = 250`。

| 检查版本 | 套用规则 | 结果 |
|---|---|---|
| `trx_id = 300` | `300 >= max_trx_id` | 不可见，继续找旧版本 |
| `trx_id = 200` | 200 仍在 `m_ids` 中 | 不可见，继续找旧版本 |
| `trx_id = 100` | `100 < min_trx_id` | 可见，停止查找 |

即使事务 200 随后提交，**当前 RR 事务也不会修改已经生成的 Read View**，所以仍读版本 100；若换成 RC，下一条快照读会生成新视图，就可能读到事务 200 已提交的版本。

### 5.4 RC 与 RR 的本质区别【必考】

- **读已提交（RC）**：**每次执行普通 `SELECT`** 都重新生成一个全新 ReadView，故同一事务两次 SELECT 可能看到不同已提交结果。
- **可重复读（RR，InnoDB 默认）**：**仅事务中第一次普通 `SELECT`** 生成一个 ReadView，后续快照读复用同一个。
- **重要**：`BEGIN` 本身通常不意味着 ReadView 已立即创建，一般在首次一致性读时创建。

### 5.5 快照读、当前读与幻读边界【高频】

**图 9｜同一事务内的快照读与当前读**

```mermaid
sequenceDiagram
    participant A as "事务 A（RR）"
    participant DB as "InnoDB"
    participant B as "事务 B"
    A->>DB: "普通 SELECT：建立 Read View，读 1000"
    B->>DB: "UPDATE balance=800"
    B->>DB: "COMMIT"
    A->>DB: "普通 SELECT：沿用 Read View"
    DB-->>A: "旧可见版本 1000"
    A->>DB: "SELECT ... FOR UPDATE"
    DB-->>A: "锁定读取当前已提交版本 800"
    Note over A,DB: "假设没有其他事务继续持有冲突锁"
```

| 操作 | 机制 |
|---|---|
| `SELECT ...`（普通查询） | 一致性快照读，依据 Read View 判断可见性 |
| `SELECT ... FOR UPDATE` | 锁定读，获取排他锁（X 锁） |
| `SELECT ... FOR SHARE` | 锁定读，获取共享锁（S 锁）；`LOCK IN SHARE MODE` 为旧写法 |
| `UPDATE` / `DELETE` | 根据当前可更新状态访问并锁定记录 |

- **快照读**：普通 `SELECT`（不加锁），走 MVCC 读历史快照。
- **当前读**：读取最新数据并加锁。
- **幻读边界**：RR 下纯快照读不会幻读；但若事务先普通 `SELECT`（快照读），期间其他事务插入并提交新行，随后当前事务 `UPDATE`（当前读）把该行 `DB_TRX_ID` 改为当前事务 ID，再次普通 `SELECT` 就会看见这行原本不存在的数据——触发幻读。**彻底防幻读**需在事务开始时直接 `SELECT ... FOR UPDATE` 触发 **Next-Key Lock** 封锁记录与间隙。

> 不能说「RR 内所有 SQL 都只见到同一个数据版本」：普通快照读与锁定读语义不同。

### 5.6 长事务的代价

某个事务持续保持较老的 Read View，InnoDB 的 Purge 无法及时清理仍可能被读取的历史版本，导致 Undo 历史积累、Undo Log 膨胀；同时长期占用行锁引发大面积锁等待超时。**即使是只读长事务也不是零成本。**

**面试追问**：RR 到底能不能完全避免幻读？
**答**：纯快照读下，RR 通过复用 ReadView 避免幻读；但快照读与当前读混合时仍可能出现。InnoDB 在 RR 下对当前读使用 Next-Key Lock（记录锁 + 间隙锁）来防止幻影插入，所以「很大程度杜绝」幻读，而非 SQL 标准字面意义的绝对杜绝。

---

## 6. InnoDB 锁：S/X、记录锁、间隙锁、临键锁与死锁【必考】

> **本章先懂**：MVCC 主要解决普通读写不互相阻塞；锁主要解决写入冲突、锁定读，以及当前读场景下的幻影插入。锁不是简单「锁一张表」或「锁 WHERE 条件」，而是落在执行过程中访问到的索引记录和间隙上。

MVCC 不能解决所有并发问题：修改冲突、锁定读与防止插入幻影记录仍需锁。

### 6.1 锁分类

| 锁类型 | 作用 |
|---|---|
| S（共享锁） | 多事务可共享，与同一资源的 X 锁冲突 |
| X（排他锁） | 保护写入/独占访问 |
| Record Lock | 锁定索引记录 |
| Gap Lock | 阻止其他事务在受保护的索引间隙插入 |
| Next-Key Lock | Record Lock + 前面的 Gap Lock |
| Insert Intention Lock | 插入过程的间隙插入意向协调 |
| IS / IX | 表级意向锁，标识事务准备获取行级 S/X 锁 |
| Metadata Lock（MDL） | 协调表结构访问和 DDL |
| AUTO-INC Lock | 部分自增分配场景的同步机制 |

S/X 兼容矩阵：

| 已持有 / 新请求 | S | X |
|---|---|---|
| S | 兼容 | 冲突 |
| X | 冲突 | 冲突 |

> 普通 MVCC 快照读通常不需要给每条读取记录加 S 锁。

### 6.2 Record、Gap、Next-Key 的差别【高频】

**图 10｜记录锁、间隙锁、临键锁的覆盖对象**

```mermaid
flowchart TB
    A["主键有序记录：10 → 20 → 30 → 40"] --> R["Record Lock(20)<br/>锁住记录 20"]
    A --> G["Gap Lock(20,30)<br/>阻止向间隙插入 25"]
    A --> N["Next-Key Lock(20,30]<br/>锁住记录 30 和此前间隙"]
    R --> C["适合唯一索引等值命中等场景"]
    G --> D["主要协调间隙内的插入"]
    N --> E["常用于 RR 范围锁定读"]
    classDef rec fill:#dceaff,stroke:#729acb,color:#184673;
    classDef gap fill:#fff0d8,stroke:#d09e5d,color:#855319;
    classDef nk fill:#e0f4e8,stroke:#75ae8b,color:#185f3d;
    class R,C rec;
    class G,D gap;
    class N,E nk;
```

索引键 `10, 20, 30, 40`：

```text
Record(20)       ：锁索引记录 20
Gap(20,30)       ：阻止在 20 与 30 之间插入
Next-Key(20,30]  ：阻止该间隙插入，并锁记录 30
```

- 对已存在主键做**唯一索引等值命中**，往往只需记录锁。
- RR 下范围锁定读可能锁定扫描到的索引记录及相关间隙，保护范围免于幻影插入。
- 精确锁定范围取决于**实际访问路径、索引、SQL 和隔离级别**，不能直接把 WHERE 条件当成锁区间。
- Gap Lock 主要阻止插入；不同事务的 Gap Lock 不必相互冲突。

### 6.3 可复现实验：范围锁等待

```sql
CREATE TABLE lock_demo (id INT PRIMARY KEY, amount INT NOT NULL) ENGINE=InnoDB;
INSERT INTO lock_demo VALUES (10, 100), (20, 200), (30, 300);

-- 连接 A
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT * FROM lock_demo WHERE id BETWEEN 10 AND 20 FOR UPDATE;  -- 暂不提交

-- 连接 B
START TRANSACTION;
INSERT INTO lock_demo VALUES (15, 150);   -- 可能因 A 的锁定范围而等待
```

A `COMMIT` 后 B 才继续。实验完记得提交或回滚两个连接。

### 6.4 索引影响锁范围

```sql
UPDATE orders SET amount = amount + 1 WHERE tenant_id = 1001;
```

若无 `tenant_id` 合适索引，可能扫描大量索引记录，带来更大锁竞争和更长执行时间。合适索引既减少扫描量，也可能缩小锁涉及的记录和范围。

### 6.5 死锁与锁等待

**图 11｜两个事务的循环锁等待**

```mermaid
flowchart LR
    A["事务 A<br/>持有 id=10 的 X 锁"] -->|"等待 id=20"| B["事务 B<br/>持有 id=20 的 X 锁"]
    B -->|"等待 id=10"| A
    A -.-> D["InnoDB 死锁检测"]
    B -.-> D
    D --> E["选择一个事务回滚<br/>另一事务继续"]
    classDef tx fill:#e3edff,stroke:#6b92c3,color:#1b487a;
    classDef err fill:#ffe8e5,stroke:#c67b72,color:#963c35;
    class A,B tx;
    class D,E err;
```

| 异常 | 错误码 | 含义 |
|---|---|---|
| 死锁 | 1213 | InnoDB 检测到循环等待，通常回滚一个事务 |
| 锁等待超时 | 1205 | 超过锁等待阈值；默认通常只回滚当前语句 |

**生产建议**：统一多行更新顺序、缩短事务、避免事务里做慢 HTTP 调用、合理设计索引；在**确认事务已回滚后重试整个事务**，而非只重试某条 SQL。

**面试追问**：死锁一定能被检测到吗？锁等待超时和死锁的区别？
**答**：InnoDB 默认开启死锁检测（`innodb_deadlock_detect=ON`），能发现循环等待并选代价小的事务回滚；但跨分布式节点的等待、或等待非 InnoDB 资源时检测不到，只能靠超时。锁等待超时（1205）是等不到锁被超时中断，通常只回滚当前语句；死锁（1213）是被检测回滚整个事务。

---

## 7. 事务基础：ACID 与隔离级别

> **本章先懂**：Undo 负责「撤销和旧版本」，Redo 负责「崩溃恢复」，锁与 MVCC 负责「并发隔离」。Binlog 不替代 Redo：前者主要服务复制和归档，后者服务 InnoDB 崩溃恢复。

先分清三种日志，ACID 就不容易混淆：

| 日志 | 记录什么 | 主要用途 |
|---|---|---|
| Undo Log | 重建修改前版本所需的信息 | 事务回滚、MVCC 构造历史版本 |
| Redo Log | InnoDB 数据页修改的物理日志 | 崩溃后重放日志，恢复已提交事务的修改 |
| Binlog | Server 层的逻辑变更记录 | 主从复制、按时间点恢复等 |

### 7.1 单机事务 ACID 的底层实现【必考】

- **原子性（Atomicity）**：由 **Undo Log** 保障，事务失败时执行逆向操作回滚。
- **持久性（Durability）**：由 **Redo Log + WAL（预写日志）** 保障，配合 `innodb_flush_log_at_trx_commit = 1` 与 Binlog **两阶段提交（2PC）**，确保崩溃恢复后已提交事务不丢。
- **隔离性（Isolation）**：由 **锁机制**（写写互斥）和 **MVCC**（读写不冲突）共同保障。
- **一致性（Consistency）**：最终目的，由 A、I、D 机制及数据库约束、业务逻辑共同维护。

**Redo 与 Binlog 两阶段提交**：为保证 Redo Log 与 Binlog 一致，InnoDB 采用「Prepare → 写 Binlog → Commit」的内部两阶段提交；崩溃恢复时以 Binlog 为基准判断事务是否需要提交。

### 7.2 并发事务异常与四大隔离级别【必考】

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | InnoDB 实现方式 |
|---|---|---|---|---|
| 读未提交 (RU) | 可能 | 可能 | 可能 | 直接读最新记录，无 ReadView，几乎不加锁 |
| 读已提交 (RC) | 杜绝 | 可能 | 可能 | 每次快照读生成新 ReadView；写操作仅加 Record Lock |
| 可重复读 (RR，默认) | 杜绝 | 杜绝 | **很大程度杜绝** | 首次快照读复用同一 ReadView；当前读用 Next-Key Lock |
| 串行化 (Serializable) | 杜绝 | 杜绝 | 杜绝 | 所有普通 `SELECT` 隐式加 S 锁，读写彻底互斥 |

### 7.3 生产环境工程避坑

- **严禁长事务**：长事务持有最老 ReadView → Undo 无法 Purge 而膨胀，且长期占行锁。**绝不在 `@Transactional` 内部执行 RPC、发 MQ 或耗时 IO**。
- **`@Transactional` 常见失效**（详见第 8 节）：自调用绕过代理、`try-catch` 吞异常、未指定 `rollbackFor = Exception.class`、事务提交前发 MQ。

---

## 8. Spring `@Transactional` 原理与事务传播行为

> **本章先懂**：`@Transactional` 靠 Spring 代理在方法前后织入事务逻辑，所以外部 Bean 调用通常生效，同类 `this.method()` 自调用通常不生效。传播行为只回答一个问题：被调用方法遇到已有事务时，是加入、新建、挂起，还是拒绝？

先把「代理」想明白：

```text
Controller → Spring 代理对象 → 事务拦截器 → 真实 Service 方法
真实 Service 方法内部 → this.saveLog() → 直接调用真实对象，不再经过代理
```

这就是为什么事务代码本身没写错，传播行为却可能完全不生效。

### 8.1 它并不是 MySQL 事务实现本身

**图 12｜@Transactional 的 AOP 代理与数据库事务边界**

```mermaid
sequenceDiagram
    participant C as "Controller"
    participant P as "Spring AOP 代理"
    participant TM as "TransactionManager"
    participant S as "真实 Service"
    participant DB as "InnoDB"
    C->>P: "createOrder()"
    P->>TM: "getTransaction()"
    TM->>DB: "取得连接并建立事务上下文"
    P->>S: "调用目标方法"
    S->>DB: "INSERT / UPDATE（通过 Mapper）"
    DB-->>S: "SQL 执行结果"
    S-->>P: "正常返回或抛出异常"
    alt "需要回滚"
        P->>TM: "rollback()"
        TM->>DB: "ROLLBACK"
    else "允许提交"
        P->>TM: "commit()"
        TM->>DB: "COMMIT"
    end
    P-->>C: "返回结果或异常"
```

> 对加入外部事务的方法，此处的 `commit()` 不等于提交整个物理事务；最终由外层物理事务边界负责。

典型同步 JDBC 调用链：

```text
Controller → Spring AOP Proxy → TransactionInterceptor
→ PlatformTransactionManager（创建/参与/挂起事务；绑定 Connection 到当前线程；commit/rollback/清理）
→ OrderService 真实方法 → MyBatis / JDBC SQL → InnoDB
```

Spring 通过事务管理器拿 Connection，控制自动提交和事务边界；InnoDB 继续负责 MVCC、锁、Undo、Redo。

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderMapper orderMapper;
    private final InventoryMapper inventoryMapper;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        orderMapper.insert(order);
        int affected = inventoryMapper.decreaseStock(order.getProductId(), order.getQuantity());
        if (affected != 1) throw new IllegalStateException("库存不足");
    }
}
```

```sql
-- 原子条件扣减（避免先读后写的竞态）
UPDATE inventory SET stock = stock - #{qty}
WHERE product_id = #{productId} AND stock >= #{qty};
```

### 8.2 注解参数

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 10,
    readOnly = false,
    rollbackFor = Exception.class
)
public void execute() { }
```

| 参数 | 作用 | 注意 |
|---|---|---|
| `propagation` | 调用嵌套时的传播行为 | 默认 `REQUIRED` |
| `isolation` | 新事务的隔离级别 | 加入现有事务时通常沿用现有级别 |
| `timeout` | 事务超时 | 不等于强制中断全部 Java 代码 |
| `readOnly` | 只读提示 | 不是绝对写入禁令 |
| `rollbackFor` | 额外异常回滚规则 | 覆盖默认不回滚 checked exception |
| `noRollbackFor` | 指定不因某类异常回滚 | 不能强行提交已标记 rollback-only 的事务 |
| `transactionManager` | 指定事务管理器 | 多数据源系统尤其重要 |

### 8.3 七种事务传播行为【必考】

不要先背七个名词，先按「当前是否已有事务」把它们分成四组：

| 目标 | 传播行为 | 当前已有事务时 |
|---|---|---|
| 加入现有事务 | `REQUIRED`、`SUPPORTS`、`MANDATORY` | 加入；区别在于没有事务时分别创建、非事务执行、报错 |
| 独立提交一组操作 | `REQUIRES_NEW` | 挂起外部事务，开启独立物理事务 |
| 在同一事务中局部回滚 | `NESTED` | 使用保存点，不是独立事务 |
| 不在事务中执行 | `NOT_SUPPORTED`、`NEVER` | 前者挂起后非事务执行，后者直接报错 |

**图 13｜传播行为选择逻辑**

```mermaid
flowchart TD
    A["调用带 @Transactional 的内部方法"] --> B{"当前已有 Spring 事务？"}
    B -->|是| C{"传播行为"}
    B -->|否| N{"传播行为"}
    C -->|REQUIRED / SUPPORTS / MANDATORY| J["加入现有事务"]
    C -->|REQUIRES_NEW| K["挂起外部事务，创建独立事务"]
    C -->|NESTED| L["在现有事务建立 Savepoint"]
    C -->|NOT_SUPPORTED| M["挂起外部事务，非事务执行"]
    C -->|NEVER| X["抛出异常"]
    N -->|REQUIRED / REQUIRES_NEW / NESTED| T["创建新事务"]
    N -->|SUPPORTS / NOT_SUPPORTED / NEVER| U["非事务执行"]
    N -->|MANDATORY| X
    classDef tx fill:#e0f4e8,stroke:#66a987,color:#155f40;
    classDef non fill:#fff0da,stroke:#cfa063,color:#7c4d19;
    classDef fail fill:#ffe5e5,stroke:#ca7a7a,color:#972f2f;
    class J,K,L,T tx;
    class M,U non;
    class X fail;
```

| 传播行为 | 当前有事务 | 当前无事务 |
|---|---|---|
| `REQUIRED` | 加入现有物理事务 | 创建事务 |
| `REQUIRES_NEW` | 挂起原事务，创建独立物理事务 | 创建事务 |
| `NESTED` | 同一物理事务里建立保存点（需支持） | 创建事务 |
| `SUPPORTS` | 加入 | 不开启事务 |
| `NOT_SUPPORTED` | 挂起原事务，非事务执行 | 非事务执行 |
| `MANDATORY` | 必须加入 | 抛异常 |
| `NEVER` | 抛异常 | 非事务执行 |

- **REQUIRED**：若内部方法把共享事务标记 `rollback-only`，外层即便捕获异常也无法正常提交，提交时可能得 `UnexpectedRollbackException`。
- **REQUIRES_NEW**：内部提交后外部回滚不会撤销内部已提交数据；但 T1 持有的锁不会因挂起而释放，仍可能锁冲突，且多占一个连接。
- **NESTED**：同一物理事务的保存点，**不能独立提交**，外层回滚会一起撤销；需事务管理器支持 JDBC Savepoint。

### 8.4 `NOT_SUPPORTED`：外部事务「挂起」到底是什么【高频辨析】

**外部事务**指进入被调用方法时当前线程已存在的 Spring 事务（常由外层 `@Transactional` 创建，但不等于外层注解本身）。

```java
@Service @RequiredArgsConstructor
public class OrderService {
    private final OrderMapper orderMapper;
    private final LogService logService;

    @Transactional
    public void createOrder() {
        orderMapper.insertOrder();    // 属于 T1
        logService.saveLog();         // T1 暂时挂起
        orderMapper.updateOrder();    // 恢复 T1
    }
}

@Service @RequiredArgsConstructor
public class LogService {
    private final LogMapper logMapper;
    @Transactional(propagation = Propagation.NOT_SUPPORTED)
    public void saveLog() {
        logMapper.insertLog(); // 不加入 T1
    }
}
```

**图 14｜NOT_SUPPORTED 挂起与恢复事务的时序图**

```mermaid
sequenceDiagram
    participant OS as "OrderService（外层）"
    participant SP as "Spring 事务代理"
    participant DB as "MySQL / InnoDB"
    participant LS as "LogService（内层）"
    OS->>SP: "进入 @Transactional createOrder()"
    SP->>DB: "建立外部事务 T1"
    OS->>DB: "INSERT orders（属于 T1，未提交）"
    OS->>SP: "调用 NOT_SUPPORTED saveLog()"
    Note over SP,DB: "挂起 T1 的 Spring 上下文；T1 未 COMMIT，已获锁仍保留"
    SP->>LS: "在非 Spring 事务上下文执行 saveLog()"
    LS->>DB: "INSERT log（通常另一连接，自动提交）"
    DB-->>LS: "日志 INSERT 完成"
    LS-->>SP: "saveLog() 返回"
    Note over SP,DB: "恢复外部事务 T1 的上下文"
    SP-->>OS: "返回 createOrder()"
    OS->>DB: "UPDATE orders（继续属于 T1）"
    OS->>SP: "createOrder() 完成或抛异常"
    alt "外层成功"
        SP->>DB: "COMMIT T1"
    else "外层需回滚"
        SP->>DB: "ROLLBACK T1；已提交日志不随之撤销"
    end
```

**「挂起」不是 `COMMIT`，也不是 `ROLLBACK`**：它只是暂时解绑外部事务的线程上下文/资源，让被调用方法在非 Spring 事务环境执行，之后恢复原事务。外部事务原持有的 InnoDB 锁一般仍保持到提交或回滚。

| 操作 | 执行上下文 | T1 回滚的影响 |
|---|---|---|
| `insertOrder()` | T1 | 回滚 |
| `saveLog()` 中的单条 INSERT | 非 Spring 事务，通常自动提交 | 通常不被 T1 回滚 |
| `updateOrder()` | T1 | 回滚 |

**NOT_SUPPORTED vs REQUIRES_NEW**：

| 维度 | NOT_SUPPORTED | REQUIRES_NEW |
|---|---|---|
| 遇到 T1 | 挂起 T1 | 挂起 T1 |
| 是否开启内部 Spring 事务 | 否 | 是（T2） |
| 内部两条 SQL 是否原子提交 | 默认不保证 | 按内部事务规则统一提交/回滚 |
| 外部 T1 回滚 | 不撤销内部已自动提交操作 | 不撤销内部已提交的 T2 |
| 适合场景 | 允许非原子、不需业务事务的工作 | 必须独立原子提交的一组 DB 操作 |

**最易忽略的前提**：调用必须经过 Spring 代理。同类 `this.saveLog()` 自调用会绕过代理，`NOT_SUPPORTED` 根本不生效——需通过另一个 Spring Bean 的代理方法调用，或用编程式事务。

### 8.5 事务回滚、隔离与常见失效问题【必考】

**图 15｜Spring 事务方法返回时的回滚决策**

```mermaid
flowchart TD
    A["通过事务代理执行目标方法"] --> B{"目标方法是否抛出异常？"}
    B -->|否| C{"事务已被标记 rollback-only？"}
    C -->|是| R["回滚；外层提交时可能抛出 UnexpectedRollbackException"]
    C -->|否| S["按事务边界正常提交"]
    B -->|是| D{"异常命中 rollbackFor / noRollbackFor 等规则？"}
    D -->|应回滚| E["回滚当前事务作用域"]
    D -->|不应回滚| F["尝试提交当前事务作用域"]
    E --> G["向调用方继续抛出异常"]
    F --> G
    classDef green fill:#dff4e9,stroke:#66a780,color:#185d39;
    classDef red fill:#ffebea,stroke:#cc7975,color:#913b38;
    class S,F green;
    class R,E red;
```

Spring 默认行为：

- `RuntimeException` 与 `Error`：默认触发回滚。
- 普通 checked exception（如 `IOException`）：默认**不因该异常**回滚。
- `@Transactional(rollbackFor = Exception.class)`：扩大回滚异常类型。
- `noRollbackFor`：排除指定异常，但不保证已标记 rollback-only 的事务能提交。
- Spring Framework 6.2 起可配置不同的全局默认回滚策略，具体以项目版本为准。

**捕获异常不等于回滚**：若内层经代理的 REQUIRED 方法已标记共享事务 `rollback-only`，外层即使 `catch` 吞掉异常，提交时仍可能得 `UnexpectedRollbackException`。

**常见事务失效/误用**：

| 情况 | 原因与建议 |
|---|---|
| 同类 `this.method()` 调用 | 绕过事务代理；拆分到不同 Bean |
| 非 Spring 管理对象 | `new` 出的对象没有事务代理 |
| `private` / CGLIB `final` 方法 | 不能按普通类代理机制增强；优先 `public` 业务方法 |
| 新线程、`CompletableFuture` | 同步 JDBC 事务靠线程绑定，不自动跨线程传播 |
| 不同 DataSource | 事务管理器与 Mapper 资源不一致，不能默认共用事务 |
| `readOnly=true` | 只读提示，不是通用绝对禁写保障 |
| `timeout=10` | 不是第 10 秒自动杀掉任意 Java 代码 |
| 事务中调用外部 HTTP | 持锁时间长，且 HTTP 不会因 MySQL 回滚自动撤销 |
| DDL 与 DML 混用 | 某些 MySQL DDL 可能隐式提交，不能假设随本地 DML 统一回滚 |

**隔离级别设置**：`@Transactional(isolation = Isolation.READ_COMMITTED)` 仅在方法**创建新物理事务**时生效；若通过 `REQUIRED` 加入现有 RR 事务，通常沿用已有级别，不能在同一物理事务内随意切换。可用 `validateExistingTransaction` 帮助发现配置冲突。

**并发覆盖防护**：避免「先读库存再计算覆盖」的竞态，用数据库内一次完成条件判断与更新：

```sql
UPDATE inventory SET stock = stock - 1 WHERE product_id = 1001 AND stock > 0;
```

检查受影响行数决定业务成败；多表一致性由 Service 层事务统一；跨服务一致性用 Outbox、幂等与补偿，不要指望一个 JDBC 事务覆盖外部系统。

---

## 9. 高可用：读写分离一致性与主库宕机切换

> **本章先懂**：读写分离分担压力，但主从复制有延迟，所以「主库写成功」不等于「从库立刻能读到」。高可用则同时关心两个指标：RPO 表示故障时可能丢多少数据，RTO 表示需要多久恢复服务。

方案选择可以先看业务要求：

| 业务要求 | 优先考虑 |
|---|---|
| 写后必须立刻读到 | 强制读主库，或按用户短时间路由主库 |
| 大部分读取允许短暂延迟 | 读从库，配合缓存标记或业务过渡页 |
| 希望从库追到指定位点后再读 | GTID 等待，超时降级主库 |
| 主库宕机尽量不丢已确认数据 | 半同步 `AFTER_SYNC`，并处理超时退化问题 |
| 还要降低脑裂和双主风险 | MGR 等多数派方案，以及可靠的 Fencing |

### 9.1 主从同步延迟的一致性解决方案【高频】

「一主多从」中主库写入后通过 Binlog 同步至从库，网络传输与重放延迟会导致 **「写后立刻读却读不到」**。常见策略：

1. **强制走主库（Force Master）**：对写后立刻读的强一致场景，代码层用注解（如 `@MasterRoute`）或 Hint 强制读走主库。适合创建订单后立刻查详情、支付回调校验。
2. **缓存标记路由法（Cache-Based Routing）**：写提交主库后，在 Redis 写一个带短 TTL（略大于最大主从延迟，如 3~5 秒）的标记 `Key = "user_write:{userId}"`；后续读先查 Redis，有标记走主库、过期走从库。兼顾性能与强一致体验。
3. **基于 GTID 的等待机制**：主库写入成功后取得当前事务 **GTID**，读请求携带该 GTID 访问从库时先执行 `SELECT WAIT_FOR_EXECUTED_GTID_SET('gtid', timeout)`，阻塞等待从库重放完该事务再查询；超时则降级走主库。
4. **业务层异步与状态机**：提交后前端展示本地快照或引导至「处理中」页；非实时列表允许秒级延迟，直接走从库。
5. **内核层并行复制优化**（注意版本差异）：
   - MySQL 8.0.26 起 `slave_*` 参数有 `replica_*` 别名，**`replica_parallel_type` 自 8.3.0 起已 deprecated**；
   - **MySQL 8.4 起 WRITESET 并行回放已是默认行为**，通常只需 `replica_parallel_workers > 0`，不再需要显式设置 `replica_parallel_type = LOGICAL_CLOCK`；
   - 可配合 `binlog_transaction_dependency_tracking = WRITESET`（8.0 起支持）提升从库并行度。

### 9.2 主库宕机的高可用与数据零丢失（RPO = 0）【高频】

**三类核心风险**：

- **未同步 Binlog 丢失**：异步复制下主库返回 OK 后若物理断电，尚在 Page Cache 中的 Binlog 未传给从库，切主后数据永久丢失。
- **脑裂（Split-Brain）与双写冲突**：网络分区导致旧主失联但仍接收部分写入，新主同时对外服务，恢复后数据冲突。
- **切换窗口期报错与脏读**：切主期间（通常 3~15 秒）写请求报错，且从库间可能存在位点差异。

**底层防线：做到 RPO = 0**：

- **增强半同步复制（Lossless Semi-Sync）**：`rpl_semi_sync_master_wait_point = AFTER_SYNC`。Master 在 Engine 层 Prepare 并写 Binlog 后，**必须等至少一个 Slave 写入 Relay Log 并返回 ACK 才提交事务**。需合理配置超时或监控熔断，防止超时退化为异步复制。
- **强一致共识集群（MGR / Raft）**：采用 MySQL Group Replication（MGR）或云原生存算分离架构（PolarDB / Aurora），写操作经多数派认证或直接落盘三副本共享存储，天然免疫脑裂且切主秒级恢复。

**切换与防脑裂机制**：

- **最优从库选举与补齐**：高可用组件（Orchestrator / MHA / 云数据库 HA 组件）对比所有存活 Slave 的 `Executed_Gtid_Set` 与 `Retrieved_Gtid_Set`，选位点最靠前的 Slave，将其独有 Relay Log 差异补齐给其他从库后再升主。
- **严格 STONITH 隔离（Fencing）**：升主前必须通过云 API / IPMI 断电或隔离旧 Master 网络，并把旧 Master 的 `super_read_only` 设为 `ON`，杜绝脑裂双写。

**应用层与中间件的灾备兜底**：

- **连接池快速探活**：合理设置 `connectTimeout`（如 1000ms）与 `socketTimeout`（如 3000ms），配合 HikariCP 保活及时剔除半开失效连接。
- **切主窗口重试与降级**：对连接异常或只读报错（`ERROR 1290`），用本地自旋退避重试扛过切主窗口；强一致读在主库未就绪前严格 Fail-Fast，避免读脏。
- **全局幂等与对账**：切主重连易引发「请求超时但实际已在旧主提交」的悬挂问题，核心写接口必须基于 **全局唯一业务单号 + 数据库唯一索引** 保证幂等，辅以准实时对账任务兜底。

---

## 10. 分布式事务演进【高频】

> **本章先懂**：跨服务操作无法靠一个本地 JDBC 事务保证原子性。面试时先说业务允许「强一致」还是「最终一致」，再选择方案；互联网异步链路最常见的是本地消息表/事务消息 + 幂等消费 + 对账兜底。

单机 ACID 无法覆盖跨服务/跨库场景，工业界按一致性强度从强到柔演进：

1. **XA / 2PC（两阶段提交，强一致 CP）**：分 `Prepare`（锁定资源）和 `Commit` 两阶段。同步阻塞严重、锁持有时间长，极少用于高并发互联网核心链路。
2. **TCC（Try - Confirm - Cancel，柔性事务）**：业务侵入式补偿模型——`Try` 预留冻结资源，`Confirm` 确认扣减，`Cancel` 释放冻结。适合资金、账户等对中间状态隔离要求极高的核心交易（需设计防空回滚、防悬挂与幂等）。
3. **本地消息表 / 事务消息（Outbox Pattern，最终一致 AP）**：上游业务写库与写「本地消息表」放在**同一个本地 ACID 事务**中提交，通过定时轮询或 Flink/Canal CDC 监听 Binlog 投递 MQ，下游消费者基于全局唯一单号做幂等消费。工业界解耦最彻底、性价比最高。
4. **Saga 模式（长事务补偿）**：将长链路拆为多个本地短事务 $T_1, T_2, \dots, T_n$，每个正向操作对应一个逆向补偿 $C_1, C_2, \dots, C_n$，某步失败则按逆序补偿回滚。不具备隔离性，需业务层通过状态机防乱序与防悬挂。

**核心观点**：不要把一次「消息发送成功」等同于「下游业务完成」；跨系统最终一致性要靠可靠投递 + 消费幂等 + 重试 + 死信治理 + 对账兜底。

---

## 11. 生产排查：SQL 与 Spring 配置

> **本章先懂**：不要一看到接口慢就调数据库参数。依次回答四个问题：连接是否等太久？SQL 本身是否慢？是否正在等锁？是否存在长事务？定位到哪一层，再看对应指标。

**图 16｜事务慢、锁等待、慢 SQL 的初步定位路径**

```mermaid
flowchart TD
    A["出现接口延迟或数据库操作卡顿"] --> B{"先定位耗时位置"}
    B -->|获取连接慢| C["检查 HikariCP 活跃连接 / 等待队列"]
    B -->|SQL 执行慢| D["查看慢日志与 EXPLAIN ANALYZE"]
    B -->|事务迟迟不结束| E["查看 innodb_trx 和长事务"]
    D --> F{"是否有锁等待？"}
    F -->|是| G["sys.innodb_lock_waits / data_locks"]
    F -->|否| H["排查扫描行数、索引、排序、临时表与 I/O"]
    G --> I["确认阻塞事务、持锁 SQL 与事务时长"]
    E --> I
    C --> J["检查传播行为、REQUIRES_NEW 与连接池配置"]
    I --> K["缩短事务、统一锁顺序、针对性优化索引"]
    H --> K
    J --> K
    classDef diag fill:#e3ecff,stroke:#7596c5,color:#1f466d;
    classDef fix fill:#e0f4e9,stroke:#74ad89,color:#195e41;
    class C,D,E,F,G,H,I,J diag;
    class K fix;
```

### 11.1 关键参数

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'version', 'transaction_isolation', 'innodb_page_size',
  'innodb_buffer_pool_size', 'innodb_redo_log_capacity',
  'innodb_io_capacity', 'innodb_io_capacity_max',
  'sort_buffer_size', 'join_buffer_size',
  'tmp_table_size', 'temptable_max_ram', 'max_connections'
);
```

### 11.2 Buffer Pool、临时表与连接

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Innodb_buffer_pool_read_requests', 'Innodb_buffer_pool_reads',
  'Innodb_buffer_pool_pages_free', 'Created_tmp_tables',
  'Created_tmp_disk_tables', 'Sort_merge_passes',
  'Threads_connected', 'Threads_running', 'Max_used_connections'
);
```

逻辑读命中率按时间窗口估算：

```text
HitRate ≈ 1 - (窗口内 Innodb_buffer_pool_reads 增量 / 窗口内 Innodb_buffer_pool_read_requests 增量)
```

不能只看实例启动以来的累计总值；且高命中率不代表 SQL 没有扫描浪费。

### 11.3 查找耗时 SQL

```sql
SELECT
  SCHEMA_NAME, DIGEST_TEXT, COUNT_STAR,
  ROUND(AVG_TIMER_WAIT / 1000000000, 2) AS avg_ms,
  ROUND(SUM_TIMER_WAIT / 1000000000000, 2) AS total_seconds
FROM performance_schema.events_statements_summary_by_digest
WHERE DIGEST_TEXT IS NOT NULL
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

依赖 Performance Schema 对应采集功能已启用。

### 11.4 查事务与锁

```sql
-- 活跃事务（information_schema.innodb_trx 自 8.0.14 起为 deprecated 别名，仍可用）
SELECT trx_id, trx_state, trx_started, trx_wait_started, trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx ORDER BY trx_started;

-- 现代推荐：Performance Schema 锁视图
SELECT OBJECT_SCHEMA, OBJECT_NAME, INDEX_NAME, LOCK_TYPE, LOCK_MODE, LOCK_STATUS, LOCK_DATA
FROM performance_schema.data_locks;

SELECT waiting_pid, waiting_query, blocking_pid, blocking_query, wait_age_secs, locked_table, locked_index
FROM sys.innodb_lock_waits;

SHOW ENGINE INNODB STATUS;   -- 重点看 LATEST DETECTED DEADLOCK 和 History list length
```

锁信息是动态快照，抓取时机很关键。

### 11.5 观察 Spring 事务日志

```yaml
logging:
  level:
    org.springframework.transaction: TRACE
    org.springframework.jdbc.datasource: DEBUG
    org.mybatis.spring: DEBUG
```

仅在诊断时开启，避免长期大量日志。可检查当前线程事务上下文：

```java
boolean active   = TransactionSynchronizationManager.isActualTransactionActive();
boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
```

这只能证明当前存在活跃 Spring 事务上下文，**不能单独证明所有 Mapper 的数据库连接都正确加入该事务**。

---

## 12. 最佳实践、常见误区与学习路线

> **本章先懂**：面试回答不要堆术语，按「先给结论 → 再讲机制 → 举一个例子 → 补充适用边界」展开。例如回答 RR 是否解决幻读，先区分快照读与当前读，再分别解释 Read View 和 Next-Key Lock。

### 12.1 推荐调优顺序

1. 确认 SQL 是否真正耗时，或慢在连接池、网络、ORM 映射。
2. 看 `EXPLAIN ANALYZE`：扫描行数、索引、排序、回表、估计误差。
3. 优化联合索引、覆盖索引、分页、返回列。
4. 观察 Buffer Pool 命中和实际存储 I/O。
5. 观察锁等待、长事务、死锁、Undo 历史。
6. 最后针对指标审慎调整 `my.cnf`；一次只调少量变量，压测确认收益。

### 12.2 高并发场景的事务原则

- **事务短**：不在事务中做慢网络请求、等待或复杂计算。
- **更新顺序一致**：降低交叉加锁的死锁风险。
- **读写方式明确**：普通 SELECT 是 MVCC 一致性读，`FOR UPDATE` 是锁定读。
- **一组 DB 写入统一事务**：常用 `REQUIRED`。
- **独立写入用 REQUIRES_NEW 前先评估**：额外连接、锁冲突、数据一致性。
- **NOT_SUPPORTED 不等于「开一个新事务」**：只是让内部方法不参与已有事务。
- **多租户数据源先确定租户再开始事务**：事务绑定连接后再切换租户上下文，通常不能改变已有连接。
- **审计/消息可靠性**：只有数据库内同一事务的操作才天然同提交或回滚；跨系统要单独设计一致性保障。

### 12.3 常见误区速查

| 误区 | 正确认知 |
|---|---|
| 索引是一个额外的数据副本 | B+Tree 是有序查找结构；二级索引记录并非完整表行 |
| 数据页越大越快 | 大页减少页数量，但可能增加随机访问和缓存浪费 |
| 每条索引查找必有多次磁盘 I/O | 根页/内部页/叶子页可能已缓存在 Buffer Pool |
| 全局变量一定覆盖会话 | 支持 SESSION 的变量可覆盖当前连接的 GLOBAL 默认值 |
| 每张表都能单独设置 Buffer Pool | Buffer Pool 是 InnoDB 实例级共享缓存 |
| RR 事务中任何查询都只能见到同一个版本 | 普通快照读与锁定读语义不同 |
| @Transactional 意味着方法里所有动作可回滚 | 本地 DB 事务不自动回滚 HTTP、邮件、文件和其他服务 |
| 内层 REQUIRED 捕获异常后外层必然提交 | 内部可能已将共享事务标记为 rollback-only |
| REQUIRES_NEW 与 NESTED 等价 | 前者新物理事务，后者同一物理事务保存点 |
| NOT_SUPPORTED 会结束外部事务 | 只是暂时挂起并恢复，外部事务不因此提交或回滚 |
| 对内部方法直接 this 调用也能触发事务传播 | 默认 Spring AOP 代理模式下自调用会绕过事务拦截 |
| 加了索引就一定走索引 | 回表比例过高时优化器主动选择全表扫描 |

### 12.4 学习路线

```text
索引与 B+Tree
  ↓
InnoDB Page / Buffer Pool / I/O
  ↓
Optimizer / EXPLAIN ANALYZE
  ↓
MVCC / Undo / Read View
  ↓
Record / Gap / Next-Key / Deadlock
  ↓
ACID / Redo+Binlog 两阶段提交
  ↓
Spring AOP / TransactionInterceptor
  ↓
Propagation / 隔离 / 回滚 / DataSource
  ↓
读写分离 / 主库高可用 / 分布式事务（Outbox / TCC / Saga）
  ↓
多租户、异步消息、高并发事务实战
```

---

## 13. 官方参考资料

### MySQL

- [MySQL 8.4 LTS Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
- [MySQL 9.0 Innovation Reference Manual](https://dev.mysql.com/doc/refman/9.0/en/)
- [MySQL 8.4：InnoDB 参数](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html)
- [MySQL 8.4：InnoDB Page Size 与实例初始化](https://dev.mysql.com/doc/refman/8.4/en/innodb-init-startup-configuration.html)
- [MySQL 8.4：聚簇索引与二级索引](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [MySQL 8.4：Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL 8.4：InnoDB 锁](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html)
- [MySQL 8.4：Next-Key Lock 与幻读](https://dev.mysql.com/doc/refman/8.4/en/innodb-next-key-locking.html)
- [MySQL 8.4：持久化优化器统计信息](https://dev.mysql.com/doc/refman/8.4/en/innodb-persistent-stats.html)
- [MySQL 8.4：EXPLAIN](https://dev.mysql.com/doc/refman/8.4/en/using-explain.html)
- [MySQL 8.4：半同步复制](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html)
- [MySQL 8.4：Group Replication](https://dev.mysql.com/doc/refman/8.4/en/group-replication.html)

### Spring 与 MyBatis

- [Spring Framework 6.2：`@Transactional` 注解](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/annotations.html)
- [Spring Framework 6.2：事务传播行为](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/tx-propagation.html)
- [Spring Framework 6.2：事务回滚规则](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/rolling-back.html)
- [MyBatis-Spring：事务支持](https://mybatis.org/spring/transactions.html)

---

**一句话总览**：MySQL 用 B+Tree 与数据页决定「数据怎么找」，用 Buffer Pool 决定「能否少读磁盘」，用 MVCC 与锁决定「并发时看哪个版本、谁需要等待」，用 Redo + Binlog 两阶段提交保证「崩溃不丢数据」；而 Spring `@Transactional` 决定「这些数据库操作如何组成一个可提交或回滚的业务事务」。
