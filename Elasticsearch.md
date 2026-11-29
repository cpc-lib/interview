# Elasticsearch 全面面试题与答案（高级 Java 开发 / 架构师）

> 适用：高级 Java 开发、技术负责人、搜索架构师、RAG/知识库工程师。以 Elasticsearch 8.x / 9.x 为主；不同部署形态、具体小版本的行为以目标版本官方文档为准。整理日期：2026-11-02。
>
> 阅读方法：先掌握「倒排索引 → 分片 → 写入复制 → Refresh/Translog → Query/Fetch → 性能治理」主线，再练习故障场景与 RAG 专题。

## 目录

1. 基础概念（Q01–Q12）
2. Lucene 与存储底层（Q13–Q24）
3. Mapping 与分词（Q25–Q37）
4. Query DSL、相关性与聚合（Q38–Q53）
5. 分布式架构与高可用（Q54–Q68）
6. 写入流程、一致性、并发（Q69–Q80）
7. 性能优化与容量规划（Q81–Q97）
8. 运维、监控与故障排查（Q98–Q111）
9. Java / Spring Boot / MySQL 同步（Q112–Q122）
10. 向量检索与 RAG（Q123–Q134）
11. 架构场景与面试追问（Q135–Q145）
12. 可执行 DSL、Mermaid 架构图、速记与官方资料

---

## 一、基础概念（Q01–Q12）

### Q01. Elasticsearch 是什么？适用于什么场景？
**答：** Elasticsearch（ES）是基于 Apache Lucene 的分布式搜索与分析引擎，擅长全文检索、结构化条件过滤、复杂聚合、日志时序分析和向量相似度搜索。优势是索引能力与水平扩展；不适合作为需要复杂跨文档 ACID 事务、频繁多表联结的核心业务数据库。

### Q02. Elasticsearch 与 Lucene 的区别？
**答：** Lucene 是单机搜索库，提供倒排索引、分词、压缩、评分与段合并；ES 在其上提供 REST API、分片、复制、节点发现、选主、容错和集群治理。**一个 ES 主分片本质上管理一个 Lucene 索引。**

### Q03. ES 与 MySQL 的核心差异是什么？
**答：** MySQL 的 InnoDB 侧重事务、主外键关系、行级变更和通用查询；ES 侧重多条件低延迟检索、相关性打分、聚合。实践上 MySQL 存权威业务数据，ES 是可重建的搜索投影。不要因为 ES 查询快就替换交易库。

### Q04. Index、Document、Field、Shard、Segment 分别是什么？
**答：** Index 是逻辑文档集合；Document 是 JSON 文档；Field 是属性；Shard 是可分布到节点上的 Lucene 索引实例；Segment 是分片内部不可变的索引段。副本（Replica）是主分片数据的另一份可服务查询的拷贝。

### Q05. ES 是 Schema-less 吗？
**答：** 并非真正无模式。ES 有 Mapping；动态映射可根据首次文档推断类型，但可能造成类型误判、字段爆炸。生产应为关键字段定义显式 Mapping、dynamic templates 或严格限制动态字段。

### Q06. ES 为什么适合全文搜索？
**答：** 写入时将文本分词生成「词项→文档列表」的倒排索引，查询时用词项快速定位候选文档，并通过 BM25 等计算相关性；无需对每行原文逐条做子串扫描。

### Q07. ES 的查询是实时的吗？
**答：** 是**近实时（NRT）**，搜索依赖 Refresh 让新段可见。典型自管 Elastic Stack 默认周期约 1 秒，但有搜索空闲优化；Serverless 默认通常不同。按 `_id` 的实时 GET 与全文 `_search` 的可见性语义不同，不能将写成功等同于立刻可搜索。

### Q08. 什么时候不建议使用 ES？
**答：** 强事务转账、复杂多表 Join、无限制高频局部更新、要求按单点提交后全局立即一致可读的系统。ES 可以承担搜索旁路，写入事实仍应由事务数据库负责。

### Q09. ES 与 Solr 有什么异同？
**答：** 两者底层都使用 Lucene。ES 以 JSON REST API、分布式搜索与 Elastic 生态著称；Solr 也提供分布式搜索并在一些传统搜索应用中成熟。选择应基于治理生态、团队经验、功能需求、授权成本和实际基准压测，不应给出“某个产品一定更快”的结论。

### Q10. 什么是 ES 的近实时、实时 GET、最终一致搜索？
**答：** `_search` 默认等待段 Refresh 才能感知新内容；实时 `_get` 可以通过内部实时读取机制获取最新版本。多副本和故障窗口的语义还受到复制、刷新时机、读路由影响。查询一致性要说明接口和条件，而非简单称“ES 强一致/最终一致”。

### Q11. ES 8.x 与 9.x 的面试关注点？
**答：** 两个系列均需要掌握倒排索引、分片、BM25、Translog、RRF、向量搜索、Java API Client。9.x 进一步迭代向量索引、ES|QL 和客户端；具体功能、默认值及许可可能随小版本变更，不要将 7.x 旧客户端和 9.x API 混用。

### Q12. ES 数据能不能直接视为永久唯一副本？
**答：** 技术上可以存储主数据，但搜索系统常采用可重建索引设计：MySQL/事件日志保留权威事实，通过 CDC + 重建索引恢复。若 ES 真是唯一副本，必须更严格地设计快照、灾备、权限、恢复演练及容灾目标。

---

## 二、Lucene 与底层存储（Q13–Q24）

### Q13. 倒排索引是什么？与正排索引有何区别？
**答：** 正排索引是「文档→所含词项」，倒排索引是「词项→文档 ID / 位置 / 频率等」。例如文档 D1='Java 搜索'、D2='搜索 引擎'，词项“搜索”指向 D1、D2。倒排利于文本搜索，列式 doc_values 利于排序聚合。

### Q14. 倒排索引由哪些核心数据结构构成？
**答：** 典型包括 Term Dictionary、Term Index、Postings List；Posting 可含 docID、词频、位置、offset、norms 等信息（取决于字段及索引选项）。词典相关实现通常使用 FST/压缩结构，文档列表使用压缩与跳跃策略。

### Q15. 什么是 Segment？为何设计成不可变？
**答：** Segment 是 Lucene 可搜索的不可变索引段。不可变降低并发读写复杂度、利于 OS Page Cache 和结构化压缩；新增数据形成新段，更新/删除通常通过标记旧文档、生成新文档的方式体现，后台 Merge 回收碎片。

### Q16. Refresh、Flush、Merge 有什么区别？
**答：** **Refresh**：将待索引内容变为新可搜索段（不等同持久落盘）；**Flush**：执行 Lucene commit、开始新的 Translog generation，减少恢复重放；**Merge**：后台合并小段、回收已删除文档并减少段数，可能引起 CPU/IO 压力。三者不可混为一谈。

### Q17. Translog 的作用？
**答：** Translog 是事务日志，用来记录未包含在持久 Lucene commit 中的索引操作，节点崩溃后可重放恢复。默认 `index.translog.durability=request` 会在确认请求成功前同步相关事务日志；改为 `async` 增加性能余地却可能丢失故障前已确认的数据。

### Q18. 为什么刚写入的数据 `_search` 查不到？
**答：** 常见是尚未 Refresh；检查 `refresh_interval`、search-idle、别名/索引名、路由、权限和查询分析器。交互场景可使用 `refresh=wait_for` 等待适当刷新；不要为每条写入都强制 `refresh=true`，这会制造大量小段。

### Q19. Force merge 能随时执行吗？
**答：** 不建议。Force merge 很耗 IO/CPU/磁盘，特别在持续写入索引上可能产生大型段、影响回收，甚至拉高磁盘峰值。更适合已经只读、不会继续频繁修改的历史索引，并结合 ILM 时机控制。

### Q20. `_source`、倒排索引、doc_values 各负责什么？
**答：** `_source` 一般保留原始文档以便返回/重建；倒排索引用于词项命中；`doc_values` 是面向文档的列式存储，利于排序、聚合、脚本取值。关闭 `_source` 可能影响更新、重建或其他功能，须审慎评估。

### Q21. JVM Heap 与 OS Page Cache 哪个重要？
**答：** 两者都重要。Heap 负责对象、协调、聚合、缓存等；Lucene 文件读取大量依靠操作系统页缓存。盲目把全部 RAM 分配给 Heap 会压缩 Page Cache，使查询反而变慢。常见起点是 Heap 约物理内存一半、谨慎评估 GC 与压缩对象指针，实际按版本和工作负载调优。

### Q22. ES 为什么更新文档较昂贵？
**答：** Lucene Segment 不可变，更新通常是“逻辑删除旧文档 + 追加新文档”，涉及倒排、doc_values、复制、刷新与合并；频繁更新大文档、nested 对象或高维向量都可能放大写入成本。

### Q23. Deleted docs 为什么不会立即从磁盘消失？
**答：** 删除先体现在删除标记/可见性，真正物理回收往往在 Segment Merge 时完成；观察 `docs.deleted`、merge backlog 和存储趋势，避免把“删除 API 返回成功”理解为磁盘立即下降。

### Q24. FST、BKD tree、HNSW 各解决什么问题？
**答：** FST 常用于紧凑词项字典索引；BKD tree 用于数值、地理等点数据的高效范围检索；HNSW 是近似最近邻图索引，用于高维向量召回。它们服务不同的数据访问模式，不能相互代替。

### Lucene 写入与搜索可见性图

```mermaid
flowchart LR
  A[客户端写入] --> B[Primary Shard]
  B --> C[索引内存缓冲]
  B --> D[Translog]
  C --> E[Refresh]
  E --> F[可搜索 Segment]
  F --> G[后台 Merge]
  D --> H[Flush / Lucene Commit]
  H --> I[新 Translog Generation]
```

---

## 三、Mapping 与分词（Q25–Q37）

### Q25. `text` 和 `keyword` 的区别？
**答：** `text` 通常经过分析器分词，适合全文匹配；`keyword` 作为整体词项用于精确匹配、分组和排序。常见设计：`title` 为 text，同时 `title.keyword` 用于排序聚合，但长文本不应默认拿 keyword 做大规模分组。

### Q26. `match` 与 `term` 的区别？
**答：** `match` 是全文查询，查询文本经过字段分析器处理；`term` 不对输入执行相同全文分词流程，适合 keyword、ID、状态等精确词项。对 `text` 字段使用 `term` 常因分词后的 token 不匹配而返回空。

### Q27. Analyzer 包含哪些阶段？
**答：** Char Filter → Tokenizer → Token Filter。字符过滤器做预处理，Tokenizer 切词，Token Filter 做小写化、停用词、同义词等处理。索引时与查询时分析器可不同，但要保持语义可控。

### Q28. 中文分词如何选？
**答：** 先验证目标 ES 版本与分词插件兼容性；常见有 IK、SmartCN 等方案。中文搜索通常需要领域词典、同义词管理、测试集评估。拼音、同义词扩展需处理误召回，不能简单地说“装 IK 就够”。

### Q29. Normalizer 与 Analyzer 有何不同？
**答：** Normalizer 面向不分词的 keyword 规范化（如小写、字符折叠），一般不产生多个 token；Analyzer 会做分词并输出 token stream。邮箱、标签或标识符的大小写统一适合评估 normalizer。

### Q30. 什么是 Dynamic Mapping？风险有哪些？
**答：** ES 自动推断新字段类型。风险包括日期/数字误推断、同名字段类型冲突、mapping explosion、集群元数据膨胀。可选 `dynamic: strict`、`false` 或受控模板，动态 JSON 可考虑 `flattened` 以降低字段爆炸风险。

### Q31. 已建索引能修改字段类型吗？
**答：** 通常不能原地把现有字段从 keyword 改成 text 等不兼容类型。常用做法是创建新索引 → `reindex`/从数据库重建 → 校验 → 原子切换 alias → 观察 → 删除旧索引。

### Q32. `nested` 与 `object` 有什么区别？
**答：** 普通 object 数组通常展开为扁平字段，可能产生跨数组元素的错误组合匹配；nested 将数组中对象作为隐藏的独立 Lucene 文档保留元素边界，但写入、聚合和查询成本更高。

### Q33. `join` 字段能代替 MySQL Join 吗？
**答：** 不建议。Parent-child join 有性能与路由约束，适用于少量特殊一对多模型。ES 常用反规范化数据，将展示时需要的字段放入同一文档，通过异步重建处理变更。

### Q34. `index: false`、`doc_values: false` 的作用？
**答：** 前者一般禁用倒排/可搜索索引，后者禁用列存；但部分类型在有 doc_values 时仍可能被查询，行为因类型而异。是否关闭须基于“只返回、不查询/聚合”的明确需求。

### Q35. `null_value`、`ignore_above`、`ignore_malformed` 解决什么？
**答：** 分别用于给显式 null 提供可索引替代值、限制过长 keyword 索引、在允许的类型上容忍异常字段值。会影响检索完整性与 `_ignored`，应配合数据质量告警而不是隐藏上游脏数据。

### Q36. 什么是多字段 Multi-fields？
**答：** 一个逻辑字段以多种方式索引，例如 `title` 使用 text 做全文检索，`title.keyword` 使用 keyword 做排序聚合，还可为不同语言或拼音建立子字段。索引存储会增加，但能降低查询侧复杂度。

### Q37. 如何设计适用于日志和订单的字段？
**答：** 日志 `@timestamp: date`、`service: keyword`、`message: text`、`status: short/integer`；订单 `order_id/tenant_id/status: keyword`、`amount: scaled_float` 或按金额最小单位 long、`created_at: date`。金额严谨计算仍由业务数据库处理。

---

## 四、Query DSL、评分与聚合（Q38–Q53）

### Q38. `bool` 的 `must`、`filter`、`should`、`must_not` 有何不同？
**答：** `must` 必须满足且可能参与评分；`filter` 只判断匹配，不参与评分，利于复用缓存；`should` 用于可选或必需的逻辑组合，受 `minimum_should_match` 与 bool 子句上下文影响；`must_not` 排除匹配文档。

### Q39. 什么是 BM25？
**答：** 常见全文相关性模型，主要考虑词频 TF、逆文档频率 IDF、字段长度归一化。相较简单 TF-IDF，BM25 使用饱和项避免词频无限放大，支持参数 `k1` 与 `b` 等控制。

### Q40. 为什么跨分片的 `_score` 可能不完全可比？
**答：** 默认 Query Then Fetch 可能使用分片局部词项统计来评分；各分片词频分布不均时相同内容分数有差异。必要时可评估 `dfs_query_then_fetch`（增加额外统计阶段），或调整分片和排序策略。

### Q41. `query` 与 `filter` 的性能区别？
**答：** Filter 不计算相关性，某些查询结果可复用缓存；但不是所有 filter 都必然被缓存。检索词使用 `must`，租户、状态、时间段等通常放 `filter`。

### Q42. `match_phrase` 与 `match` 的差异？
**答：** `match` 查词项，按操作符与最小匹配数决定匹配程度；`match_phrase` 要求词项顺序与位置符合规则，可设置 slop 容忍距离。短语搜索更精确，也可能更贵。

### Q43. `wildcard`、`prefix`、`regexp` 有何风险？
**答：** 特别是前置通配符可能引发大量词项枚举和 CPU 消耗。对于高频前缀场景优先使用 `search_as_you_type`、edge n-gram 等有针对性的索引设计。

### Q44. `fuzzy`/模糊匹配如何工作？
**答：** 基于编辑距离的近似词项匹配，适合处理小范围拼写错误。应限制扩展数量与最大编辑距离，控制短词误匹配。中文语义模糊匹配通常不能仅靠 fuzzy 实现。

### Q45. `multi_match` 有哪些常见策略？
**答：** `best_fields` 选最佳字段得分；`most_fields` 汇总多字段；`cross_fields` 在字段间视作词组逻辑；`phrase/phrase_prefix` 更强调顺序/前缀。不同策略的评分、字段权重与分析器限制不同。

### Q46. `function_score` 与 `script_score` 的使用场景？
**答：** 可综合文本相关性与业务权重，例如新鲜度、热度、质量分。`script_score` 灵活但计算成本较高；避免每次在大候选集上执行复杂脚本，必要时先过滤候选。

### Q47. `terms` 聚合与 `composite` 聚合的区别？
**答：** `terms` 返回 Top buckets；高基数字段的精确全量遍历不适合靠一次大 `size` 实现。`composite` 可以用 `after_key` 分页迭代桶，更适合扫描所有分组。

### Q48. Cardinality 聚合为何是近似值？
**答：** 使用近似去重算法（如 HyperLogLog++）权衡内存与精度，基数较大时不是 SQL `COUNT(DISTINCT)` 的严格替代。财务结算类精确计数要选其他技术方案。

### Q49. `bucket_sort` 和 `top_hits` 会导致什么问题？
**答：** `bucket_sort` 是后置管道聚合，不能凭空补出上游未返回的 bucket；`top_hits` 每桶拉文档可能让内存与请求成本快速上升，应限制 bucket 和 hits 数，必要时改用 `top_metrics` 等更轻量能力。

### Q50. ES 如何实现高亮？
**答：** 高亮器结合查询词项、字段内容及索引信息生成片段；可使用不同 highlighter，部分场景优化需要 offsets/term vectors。高亮并非原始字符串简单 replace，分词及 HTML 转义需要关注。

### Q51. 何谓 Search Phase 的 Query / Fetch 两阶段？
**答：** Query：每个相关分片计算 TopK 命中及排序信息，协调节点合并；Fetch：从命中的分片取 `_source` 等真实文档字段。`from + size` 深分页成本高，因为各分片要处理更多候选命中。

### Q52. 深分页问题及正确方案？
**答：** 默认 `from+size` 深度受 `index.max_result_window=10000` 限制，跨分片会消耗大量内存和 CPU。用户连续翻页推荐 `search_after + PIT`；后台批处理可使用 PIT 迭代或基于场景的扫描。Scroll 不再是推荐的交互深分页方案。

### Q53. 如何避免分页重复或漏数据？
**答：** 使用稳定的总排序（包含唯一 tiebreaker），查询条件与排序在多页间保持不变，必要时使用 PIT 保持一致搜索视图。只按可能重复的时间戳或 `_score` 排序而无 tie-breaker，刷新或副本差异下可能乱序。


---

## 五、分布式架构与高可用（Q54–Q68）

### Q54. 一个 ES 集群有哪些节点角色？
**答：** 常见包括 `master`（集群元数据、选主与分片分配）、`data`（实际存储和查询）、`ingest`（写入处理管道）、`ml` 等；任何接收客户端请求的节点可担任协调节点。大规模部署常将集群管理节点与业务数据节点分离。

### Q55. Primary Shard 与 Replica Shard 的区别？
**答：** Primary 是分片复制组的写入入口；Replica 是对应的副本，可承担查询流量并在主分片故障时接管。副本不是无条件数据备份替代品：集群误删可能同步到副本，仍需快照。

### Q56. 为什么不能只部署两个 master-eligible 节点保证高可用？
**答：** 选主与提交集群状态需要投票配置的多数票，两票体系故障一个就无法获得多数。通常至少三个 master-eligible 节点，且至少两个是非 voting-only，分别放到不同故障域。**多数派依赖当前 voting configuration，而非简单按所有 data 节点数量计算。**

### Q57. ES 如何处理脑裂？
**答：** 现代 ES 使用基于投票配置的集群协调与任期机制，只有获得多数票的管理节点才能合法协调集群状态；主分片的 primary term 等机制隔离旧主。不要沿用 ES 6 时代的 `minimum_master_nodes` 配置答法。

### Q58. Shard 是如何路由的？
**答：** 文档由 `_routing`（默认来自 `_id`）选择主分片。**具体路由公式与创建索引版本有关**：新版本与旧版涉及 `number_of_routing_shards` 的逻辑不同，不可套用一个固定公式解释所有版本。自定义 routing 应同时用于写入和查询，且要考虑热租户问题。

### Q59. 5 个主分片、1 个副本，共有多少个 Shard？
**答：** 逻辑主分片数为 5，副本分片目标数为 5，因此总分片拷贝目标数为 10。若节点数量或分配策略不满足约束，实际已分配数量可能不足 10，集群呈现 yellow。

### Q60. 主分片数与副本数可以在线修改吗？
**答：** `index.number_of_replicas` 通常可动态调整；`index.number_of_shards` 是静态索引设置，不能直接在线改数字。可评估 split/shrink 或新建索引再 reindex，这些操作有特定前提。

### Q61. 主分片越多越好吗？
**答：** 不是。分片有文件句柄、Heap、线程与元数据开销；过多导致协调成本、查询 fan-out、恢复与集群状态负担升高。过少又限制并行与容量。按数据增长、索引保留周期、单分片大小、查询 QPS、节点容量压测确定。

### Q62. Replica 能提升写性能吗？
**答：** 一般不会，副本会增加写入与复制工作；副本的主要价值是容错和增加可搜索拷贝以分担读请求。提升写吞吐一般从 Bulk、刷新周期、文档结构、并发和节点 IO 入手。

### Q63. 集群健康 green、yellow、red 含义？
**答：** green：主副分片都已分配；yellow：所有主分片已分配但部分副本未分配；red：至少一个主分片未分配。yellow 不一定意味着服务不可用，但冗余不足；red 可能导致部分数据不可访问。

### Q64. 为什么一个节点配置 `replicas=1` 会是 yellow？
**答：** 同一分片的主副本一般不能放在同一个节点，单数据节点无法承载两份拷贝。开发机可评估 `replicas=0`；生产应增加容灾节点并维持所需副本数量。

### Q65. ES 故障恢复的几种路径？
**答：** 本地已有分片恢复（local recovery）、从主分片向新副本复制、分片迁移/重分配、快照恢复、跨集群复制（适用时）。恢复速度由数据量、磁盘、网络、恢复并发及集群负载共同决定。

### Q66. 什么是 Allocation Awareness 与 Forced Awareness？
**答：** 用节点属性如 `zone` 让副本跨机架/可用区分布；Forced Awareness 限制故障后在剩余区域过度堆积副本，换取更好的资源保护但可能保持 yellow。需要根据可用区故障预算设置。

### Q67. Dedicated Master 为什么不应该承担大量查询？
**答：** 大查询、聚合与索引负载会造成 CPU、Heap、GC 抖动，进而影响选主和集群状态发布。大规模生产最好隔离管理节点，保障集群协调路径稳定。

### Q68. 热点分片、热点节点是如何产生的？
**答：** 单个 routing key 高频写入、分片尺寸不均、热租户流量集中、节点硬件不一致、资源调度不平衡、请求偏向某个分片拷贝等。可用 `_cat/shards`、节点级 CPU/IO、索引统计、hot threads、查询路由日志定位。

### ES 分布式写入与查询架构

```mermaid
flowchart TD
  C[应用请求] --> CO[Coordinating Node]
  CO --> ROUTE{操作类型}
  ROUTE -->|写入| P[Primary Shard]
  P --> R1[Replica Shard A]
  P --> R2[Replica Shard B]
  ROUTE -->|查询| S1[分片拷贝 1]
  ROUTE -->|查询| S2[分片拷贝 2]
  S1 --> REDUCE[协调节点 TopK 合并 / Fetch]
  S2 --> REDUCE
  REDUCE --> RESP[客户端结果]
```

---

## 六、写入流程、一致性与并发（Q69–Q80）

### Q69. 描述一条文档完整的写入流程。
**答：** 请求进入协调节点 → 根据路由定位分片复制组 → 转发当前 Primary → 主分片检查 Mapping/操作有效性并执行索引 → 将操作并行发送给 in-sync replicas → 处理副本成功或失败/移出同步集合 → 按复制与 Translog 持久性策略回复客户端。搜索可见仍需 Refresh。

### Q70. 为什么 ES 写入可能先成功但搜索暂时查不到？
**答：** 写入确认与 Refresh 是两个阶段；默认写入成功意味着相关复制/持久性条件完成，不保证 `_search` 已经打开新段。用 `refresh=wait_for` 协调“写后立刻搜索”的产品需求，比每条 `refresh=true` 更温和。

### Q71. `wait_for_active_shards=all` 能保证所有副本已写入吗？
**答：** 不能如此简化。它是写入开始前的**活动分片数门槛**，不是操作完成后“永久拥有 N 份副本”的严格承诺。完成确认还取决于当前 in-sync copies 机制及运行中的故障处理。

### Q72. 主分片写成功、副本写失败如何处理？
**答：** 主分片需通过集群协调逻辑将无法追上已确认操作的副本从 in-sync set 移除，再确认请求；之后可能重建副本。不能简单说“副本失败也一直返回成功且数据必然一致”。

### Q73. 什么是 `_seq_no`、`_primary_term`？
**答：** `_seq_no` 标识分片操作的序列，`_primary_term` 标识主分片任期；配合 `if_seq_no` + `if_primary_term` 实现乐观并发控制（OCC），防止旧读结果覆盖新版本。

### Q74. `version`、OCC 和外部版本的差异？
**答：** 推荐用 `_seq_no`/`_primary_term` 对 ES 文档做读改写保护；外部版本号适用于源系统提供单调业务版本的特殊链路。不要用本地时间戳当可靠版本号处理跨节点并发。

### Q75. ES 的 Update 是原地更新吗？
**答：** 不是 Lucene 底层原地修改。ES Update API 可以在服务端做读-改-写，索引层体现为旧版本删除标记与新版本追加，可能发生版本冲突，应处理 `409` 或使用有限的重试策略。

### Q76. `retry_on_conflict` 什么时候有用？
**答：** 对 Update API 中可安全重试的并发冲突有帮助，但不是万能幂等保证。对于余额、库存等跨记录业务约束，必须仍由权威数据库事务控制。

### Q77. Elasticsearch 的 Bulk API 是否是原子事务？
**答：** 不是。Bulk 每个 item 可能独立成功或失败，整体 HTTP 200 不代表所有写入成功；必须检查 `errors` 和每项状态，分类重试 429/暂时性错误，记录不可重试的 Mapping/校验错误。

### Q78. 如何保证写入幂等？
**答：** 使用稳定业务 ID 作为 `_id`，对乱序事件引入单调 `version`/`updated_at`（需可靠顺序）与去重机制；按事件语义做 index/upsert/delete。重试不应生成随机 ID 导致重复文档。

### Q79. 如何处理 ES 与 MySQL 双写不一致？
**答：** 不推荐在一个事务流程中先写 MySQL 再直接调用 ES 当作原子提交。常见模式：MySQL 本地事务写业务表 + Outbox → CDC/MQ 发送 → 幂等消费者更新 ES → 延迟监控 + 补偿/全量重建。

### Q80. ES 的删除为何不等于数据立刻物理清除？
**答：** 删除先变成逻辑不可见，Merge 才可能回收段空间。保密数据清理还需考虑 `_source`、快照、备份生命周期以及系统访问控制。

### MySQL → ES 一致性设计

```mermaid
sequenceDiagram
  participant APP as Spring Boot
  participant DB as MySQL
  participant CDC as Outbox/CDC
  participant MQ as MQ
  participant CON as ES Consumer
  participant ES as Elasticsearch
  APP->>DB: 同一事务写业务数据与 Outbox
  DB-->>APP: Commit 成功
  CDC->>MQ: 投递变更事件（可重复）
  MQ->>CON: 消费事件
  CON->>CON: 检查业务版本 / 幂等
  CON->>ES: index/upsert/delete
  ES-->>CON: 逐项写入结果
  CON->>MQ: 成功才确认，失败重试或隔离
  Note over DB,ES: 定期对账 + 死信回放 + 全量重建兜底
```

---

## 七、性能优化与容量规划（Q81–Q97）

### Q81. 如何系统定位 ES 慢查询？
**答：** 先区分客户端总耗时、排队、Query、Fetch、网络与 GC；看查询日志/慢日志、`_profile`（仅定位、开销不小）、节点 CPU/Heap/GC、搜索线程池、磁盘 IO、shard fan-out。随后检查 DSL、Mapping、sort、aggregation、脚本、深分页。

### Q82. ES 查询慢最常见的原因？
**答：** 过多分片、低选择性查询、前缀通配符、复杂 nested、超大 `terms` 聚合、高基数字段 fielddata、script_score、深分页、冷数据 Page Cache 未命中、磁盘争用及热节点。

### Q83. 如何优化千万级文档检索？
**答：** 先明确 SLA（P95/P99）、QPS、索引量和过滤选择性；显式 Mapping、keyword filter、合理主分片、PIT+search_after、稳定排序、只返回必要字段、评估缓存与预热。通过真实数据分布压测，不按“千万条必须 N 分片”的口诀配置。

### Q84. Bulk 写入如何调优？
**答：** 批量大小用压测探索（按字节和条数双阈值）、控制并发和队列、处理部分失败、针对 429 指数退避与抖动；写入期间可适当调大 `refresh_interval`，必要时临时调整副本，但必须评估故障时风险与恢复顺序。

### Q85. 为什么批量越大不一定越快？
**答：** 太大产生 Heap 压力、请求解析/复制阻塞、协调节点热点、网络超时和失败重试成本。选一个能稳定达到高吞吐但不持续触发 429、GC 和 merge backlog 的批次范围。

### Q86. `refresh_interval` 调大能提升写性能吗？
**答：** 通常减少 Refresh/小段创建开销并提升批量写吞吐；代价是搜索可见性延迟增加。应按场景设定，比如批量导入可放宽，用户编辑后立即搜索可指定 `refresh=wait_for`。

### Q87. 如何选择分片数量和容量？
**答：** 取决于单节点可承载数据、恢复时间、搜索并发与保留周期。经验数值只是起点，不能代替基准测试；避免过多小分片、极大分片。日志型业务优先考虑 rollover/生命周期控制。

### Q88. `terms` 高基数聚合如何优化？
**答：** 先评估是否确实需要全量去重；限制 bucket 数，使用 composite 分页，或将精确分析转离线 OLAP；保留 keyword/doc_values，避免直接在 text 上打开 fielddata。注意聚合准确性与跨分片候选截断。

### Q89. 为什么不推荐默认排序 `script` 字段？
**答：** 脚本排序在大量候选文档上运行计算且不易复用索引结构。能在写入时预计算的排序值优先写成数值/date/keyword 并启用 doc_values；复杂业务重排放到较小候选集。

### Q90. 如何设计搜索缓存？
**答：** 结合请求缓存（特定聚合等工作负载）与 Query Cache（合适 filter bitset），了解缓存不是“所有 DSL 都缓存”，要依据缓存命中率与查询重复度决定；在网关层增加业务级短 TTL 缓存时需处理更新可见性与租户隔离。

### Q91. 为什么查询只返回 10 条仍可能很慢？
**答：** `size=10` 仅控制最终命中数，不会自动减少匹配计算、聚合、复杂评分与跨分片开销；高代价脚本或对全量数据做聚合仍可能慢。可优化 query 选择性、sort、聚合范围和候选集。

### Q92. `track_total_hits` 有什么作用？
**答：** 控制对命中总数的计算；无需精准总数时设置 `false` 或合适阈值可节约工作量。注意分页产品如果需要真实总页数，就必须明确精确计数的额外成本。

### Q93. 分片过多有什么表现？
**答：** Heap 和集群状态内存增加、搜索任务 fan-out 增多、文件句柄与小段变多、恢复变慢、查询 P99 恶化。处理方式可能是合并小索引、调整 rollover、shrink/reindex 和减少无效历史数据。

### Q94. ES OOM 的高发来源有哪些？
**答：** 大量聚合 bucket、Fielddata、复杂脚本、大请求体、映射爆炸、过多分片和协调节点负载。Circuit Breaker 可拦截部分风险，但不是彻底防止 OOM 的保险。应结合 JVM/GC、breaker 指标与请求日志溯源。

### Q95. 冷热分层能解决什么？
**答：** 让近期高 QPS 数据用性能更高的资源，历史低频数据用更经济的层级；生命周期可进行 rollover、迁移、压缩/快照与删除。需要兼顾跨冷热层查询的 P95 目标。

### Q96. 大文档、数组、nested 的性能风险？
**答：** 大 `_source` 增加网络与读取负担；深层 nested 会增加隐藏 Lucene 文档数量；单文档频繁更新可触发整体重索引。可拆分实体、抽取检索字段、限制嵌套层数与文档大小。

### Q97. 如何制定容量规划？
**答：** 以每日数据量 × 留存天数 × 实际索引膨胀因子 × 副本系数估算磁盘，再预留 segment merge、恢复和磁盘水位余量；CPU/Heap/IO 由写入峰值、查询 P99、聚合与向量计算压测决定。不要只按原始 JSON 大小估算。


---

## 八、运维、监控与故障排查（Q98–Q111）

### Q98. 集群 yellow 怎么排查？
**答：** 执行 `_cluster/health` → `_cat/shards` 定位 UNASSIGNED replica → `_cluster/allocation/explain` 解释分配阻碍；检查是否单节点却设置副本、磁盘阈值、allocation awareness、节点故障、同节点分配限制。修原因而非随意强制分配。

### Q99. 集群 red 怎么处理？
**答：** 优先识别未分配的**主分片**及业务影响；检查节点/存储是否可恢复、数据路径与快照；查看 allocation explain。避免未经确认调用 `allocate_stale_primary` 或 `allocate_empty_primary`，可能导致数据丢失。

### Q100. `cluster_block_exception` / `read_only_allow_delete` 怎么解决？
**答：** 常与磁盘 flood-stage 水位相关。先释放磁盘/扩容、确认分片健康和水位，之后再评估解除索引写入封锁；如果只清除 block 而不解决磁盘根因，很快会再次触发。

### Q101. 遇到 HTTP 429 应该怎么办？
**答：** 常是线程池或资源拥塞导致的拒绝。限制生产端并发、队列积压与 Bulk 请求规模，对可重试操作采用指数退避+抖动并保持幂等；调查 CPU、GC、索引速率、merge 和拒绝指标，不要无限重试形成流量雪崩。

### Q102. 如何排查高 CPU？
**答：** `_nodes/hot_threads`、节点 CPU、search/write 活跃线程、复杂查询/脚本、segment merge、GC；按节点、分片与请求关联。注意“CPU 高”既可能是有效繁忙，也可能是过载造成的服务劣化。

### Q103. 如何排查 Heap 常驻高水位？
**答：** 分析 GC、Heap pressure、circuit breaker、fielddata、request cache、聚合对象、分片总量、mapping explosion；必要时堆转储排查，但生产 dump 含敏感数据，应限定权限和安全存储。

### Q104. ES 磁盘增长过快的原因？
**答：** 原始数据增长、倒排/向量索引膨胀、重复写入、未按期删除的历史索引、deleted docs 待 Merge、备份/临时工作空间和大字段。看 `_cat/indices`、`_disk_usage`（如版本支持）、分片统计和生命周期状态。

### Q105. 如何做备份和灾难恢复？
**答：** 使用 Snapshot Repository 配合 SLM/定期策略；定期验证成功率、保留策略、恢复耗时和权限。副本主要用于同集群故障切换，快照用于误删与更大范围故障恢复；不应以文件系统直接复制运行中的 data 目录作为可靠备份方式。

### Q106. ILM 的阶段有哪些？
**答：** 常见 hot、warm、cold、frozen、delete 等阶段，按索引用途和许可/部署能力适配 rollover、迁移、可搜索快照与删除。时间序列日志索引可使用 Data Stream + 生命周期策略（ILM 或适用的 Data Stream Lifecycle）。

### Q107. Data Stream 与普通 Index 的区别？
**答：** Data Stream 为事件/日志类追加写入工作负载管理多个 backing indices，支持按策略 rollover。普通索引适合一般 CRUD；有历史文档更新需求时需了解数据流的更新与删除限制及指定 backing index 的处理方式。

### Q108. 为什么集群状态过大可能出问题？
**答：** 索引、分片、Mapping 字段、模板和别名太多，会增大集群状态发布与管理负担。治理措施包括减少碎片索引、限制动态字段、合理管理别名/模板与历史数据留存。

### Q109. 日志显示 `circuit_breaking_exception` 代表什么？
**答：** 某项内存估算超过 breaker 阈值，操作被拒绝以保护节点。应查具体 breaker、请求类型、聚合桶、字段和 Heap 压力，不应简单提高阈值以掩盖内存瓶颈。

### Q110. 怎样进行 ES 滚动升级？
**答：** 首先核对官方版本兼容矩阵、升级路径、插件与客户端支持，提前做快照和回滚/恢复计划，进行节点逐批重启并观察分片恢复/集群健康。涉及跨大版本还需检视索引兼容性和 breaking changes，不能只替换镜像标签。

### Q111. 运维监控中哪些指标最重要？
**答：** 集群健康、未分配分片、Heap/GC、CPU、磁盘水位、IO wait、search P95/P99、write 速率和拒绝量、refresh/merge 时长、fielddata/caches、network、ingest pipeline 失败率、snapshot 成功率及跨系统同步延迟。

### 故障诊断决策图

```mermaid
flowchart TD
  A[ES 告警] --> B{哪类告警?}
  B -->|Yellow/Red| C[health + cat shards]
  C --> D[allocation explain]
  D --> E[节点/磁盘/副本/路由修复]
  B -->|慢查询| F[查询日志 + Profile + 指标]
  F --> G[DSL/Mapping/分片/CPU/IO 调优]
  B -->|写入拒绝| H[429/线程池/Heap/Bulk]
  H --> I[限流 + 退避 + 资源治理]
  B -->|磁盘封锁| J[watermark + 索引生命周期]
  J --> K[扩容/删除合法历史索引/解除阻塞]
```

---

## 九、Java、Spring Boot、MySQL 同步（Q112–Q122）

### Q112. Java 项目现在推荐使用哪个 ES 客户端？
**答：** 使用官方 **Elasticsearch Java API Client**（`co.elastic.clients:elasticsearch-java`）或匹配版本的 Spring Data Elasticsearch；旧 Java High Level REST Client 已弃用。9.x Java Client 的默认 HTTP 实现已转向基于 HttpClient 5 的 `Rest5Client`，注意与部署版本兼容。

### Q113. Spring Boot 怎样集成 ES？
**答：** 可用 Spring Data Elasticsearch 提供 Repository/Operations，也可注入官方 `ElasticsearchClient` 自己构造 DSL。复杂检索、聚合、向量查询与性能敏感的业务建议保留对原生 Query DSL 的控制，版本组合必须核对 Boot/Spring Data/ES 兼容矩阵。

### Q114. Repository 与原生 Java API Client 怎么选？
**答：** Repository 适合常规文档 CRUD；原生 Client 适合复杂 DSL、原生 ES 特性、Bulk、PIT/search_after、聚合与向量检索。大型系统可混用，但不宜把所有查询直接埋在 Controller。

### Q115. Java Bulk 处理必须检查什么？
**答：** `response.errors()` 和每个 `BulkResponseItem` 的失败原因；HTTP 200 不等于整批成功。稳定业务 ID、失败分类、指数退避、死信、指标告警、幂等补偿是生产必需。

### Q116. ES 查询服务超时如何设置？
**答：** 分别设置连接超时、客户端请求/响应超时、ES 查询超时与业务端到端 Deadline；评估连接池、熔断、隔离和降级。超时之后如果客户端重试写入，必须有幂等机制，避免创建重复文档。

### Q117. 如何实现 MySQL 全量 + 增量同步？
**答：** 首先确定全量快照边界（binlog 位点/GTID 或一致性快照），全量导入指定版本索引，CDC 从边界回放变更；通过版本号/顺序保证不被旧事件覆盖，逐项校验数量/校验和/业务抽样后原子切换 Alias。

### Q118. CDC 消费重放会导致数据错乱吗？
**答：** 可能：事件乱序、重复、跨分区顺序变化、删除事件延迟。使用业务主键一致分区、单调版本或可靠事件序号、幂等写入、删除墓碑/防复活策略、定期对账来控制风险。

### Q119. ES 索引升级如何零停机？
**答：** `docs_v1` 仍由读别名访问 → 构建 `docs_v2` → 全量及增量追平 → 数据验证 → 单次 `_aliases` 请求移除旧别名并添加新别名 → 保留旧索引回滚窗口。切换操作本身原子，但双写/CDC 追平边界仍需业务设计。

### Q120. 如何设计 ES 多租户隔离？
**答：** 可选每租户独立 Index、共享 Index + `tenant_id` filter、按租户分组索引。综合租户数、规模、隔离等级与分片开销选择。**只依赖前端传入 tenant_id 不是安全隔离**；必须在后端权限层强制注入租户条件，敏感场景增加 DLS/FLS（需核对功能授权）或物理隔离。

### Q121. 用 Redis 缓存 ES 查询结果应该注意什么？
**答：** 必须将租户 ID、权限视图、DSL 版本、分页条件等纳入缓存键；设置 TTL/失效策略并监控命中率。搜索的近实时特性不等于上层缓存可以永久保留旧结果。

### Q122. ES 与 MySQL 的排序/分页结果为什么可能不同？
**答：** 排序字段、NULL/缺失值、分析器、字符串排序规则、数据同步延迟、PIT 视图、ES score 与 MySQL collation 的语义不同。跨数据源的一致体验需统一业务排序键及同步水位。

### Java API Client：搜索与 Bulk 示例

```java
// 假设依赖与连接已配置，esClient 为注入的 ElasticsearchClient。
// Product 是业务 POJO，sku 是稳定的业务主键。
SearchResponse<Product> result = esClient.search(s -> s
    .index("products")
    .query(q -> q.match(m -> m.field("name").query("Java")))
    .size(20), Product.class);

BulkRequest.Builder bulk = new BulkRequest.Builder();
for (Product product : products) {
    bulk.operations(op -> op.index(i -> i
        .index("products")
        .id(product.getSku())
        .document(product)));
}
BulkResponse response = esClient.bulk(bulk.build());
if (response.errors()) {
    response.items().stream()
        .filter(item -> item.error() != null)
        .forEach(item -> log.error("ES item failed id={} error={}",
                item.id(), item.error().reason()));
    // 生产中还需按具体错误分类、幂等重试、死信与持久补偿。
}
```

---

## 十、向量检索与 RAG（Q123–Q134）

### Q123. 向量检索与关键词检索本质区别？
**答：** 关键词检索通过倒排词项精确/词法匹配，优势是专有名词、数字、代码和可解释过滤；向量检索用 embedding 向量距离发现语义相近文档，能覆盖表达方式变化，但也可能误召回。RAG 常使用两者互补。

### Q124. `dense_vector` 是什么？
**答：** ES 用于保存稠密向量的字段类型，可以做近似 kNN，也可用 `script_score` 在过滤后的候选集做精确评分。维度、元素类型、相似度与索引选项应与模型约束一致；默认索引机制会随版本发生变化。

### Q125. HNSW 为什么搜索快，缺点是什么？
**答：** HNSW 使用多层小世界近邻图，搜索时从高层逐步逼近候选，通常不用暴力扫描所有向量。代价是建图时间、额外内存/存储、近似召回误差和更新成本；需平衡延迟、召回与资源。

### Q126. `k`、`num_candidates` 如何调优？
**答：** `k` 表示期望返回的近邻数量（具体请求语义按版本校验）；`num_candidates` 控制每分片候选探索规模，增大可能改善召回但增加计算与延迟。必须用真实相关性标注集比较 Recall@K、MRR/nDCG、P95 和资源消耗。

### Q127. Cosine、Dot Product、L2 如何选择？
**答：** 取决于 embedding 模型训练目标、是否归一化、ES 字段配置和版本的相似度语义。单位向量时 cosine 与 dot product 的排序往往相近，未归一化时会不同。不能简单认为余弦永远最好。

### Q128. BM25 + kNN 如何做混合检索？
**答：** 两路检索分别获取词法与语义排序，使用 Reciprocal Rank Fusion（RRF）等方法融合；随后可按 tenant/ACL 约束、领域规则和 rerank 重排。RRF 不要求 BM25 分数与向量分数在一个尺度。

### Q129. RRF 的基本公式是什么？
**答：** 典型形式 `score(d) = Σ_i 1/(rank_constant + rank_i(d))`，其中 `rank_i` 是文档在第 i 条召回列表中的排名，不出现在列表的文档不贡献该路分数。`rank_constant` 和各列表候选窗口影响结果，需在离线标注集上调参。

### Q130. 为什么在 RAG 中不能只用向量搜索？
**答：** ID、订单号、异常码、函数名、版本号等精确标识容易被语义向量弱化；BM25/keyword 更擅长严格命中。混合召回 + 元数据过滤 + 重排通常更稳健。

### Q131. Rerank 与向量召回的区别？
**答：** 召回追求高覆盖率和低延迟，在大库中找出几十/几百条候选；Rerank（如 cross-encoder）对 Query-Document 对重新打分，通常更精准但昂贵，适合处理小候选集。应监控召回不足与重排误判，而不只测最终答案。

### Q132. 多租户 RAG 过滤放在哪里？
**答：** 必须在检索链路的**召回/查询阶段**执行后端授权过滤，不能只在模型生成前删除文本；候选结果、分数、缓存、日志、引用来源都应隔离 tenant/ACL。自定义 routing 是效率策略，不能代替权限检查。

### Q133. RAG 的检索质量如何评估？
**答：** 离线：Recall@K、Precision@K、MRR、nDCG、Hit Rate；在线：检索 P95、超时率、无结果率、人工反馈与回答引用正确率。要区分检索失败、rerank 失败、Prompt 失败和模型幻觉。

### Q134. ES 与 Milvus 可以怎样协同？
**答：** Milvus 专注向量召回；ES 可承担 BM25、keyword 与复杂 metadata 检索。应用层聚合两路 TopK 进行 RRF/加权融合，再重排、去重、权限校验与引用追踪。也可以用 ES 自身的向量能力进行一体化部署，取决于运维成本、规模与压测指标。

### RAG 混合检索架构

```mermaid
flowchart TD
  Q[用户问题] --> AUTH[租户与 ACL 校验]
  AUTH --> EMB[Embedding]
  AUTH --> BM[ES BM25 / 精确词项]
  EMB --> VS[向量召回: ES dense_vector 或 Milvus]
  BM --> FUSE[RRF / 结果融合]
  VS --> FUSE
  FUSE --> DEDUP[去重与权限再次校验]
  DEDUP --> RR[Reranker]
  RR --> CTX[TopK 上下文 + 引用元数据]
  CTX --> LLM[LLM 生成答案]
  LLM --> OUT[回答 + Citation]
```


---

## 十一、架构场景与面试追问（Q135–Q145）

### Q135. 1000 万订单、多条件搜索，如何设计 ES？
**答：** 先明确搜索条件、筛选分布、数据增速、QPS/P99；MySQL 为主库，ES 维护订单搜索文档，订单 ID/租户 ID/状态使用 keyword，时间使用 date，金额使用数字型。CDC 幂等同步；有限主分片、1+ 副本（按故障域）、负载压测；对账与完整重建是必备能力。

### Q136. 1 亿条日志如何检索并降低成本？
**答：** 使用 Data Stream、按时间 rollover、生命周期冷热分层与合理保留期；将 `service/level/trace_id` 映射为 keyword，`message` 做全文检索；控制动态字段、聚合基数、索引周期和快照。观察每日写入峰值与冷热查询分布来决定硬件。

### Q137. 大促活动搜索 QPS 突增 10 倍如何处理？
**答：** 流量预测 + 热查询缓存 + API 限流 + 保护协调节点 + 检查 Query/Fetch 延迟 + 动态伸缩读副本/数据节点（视存储与平台能力）+ 预加载热索引。对低优先级复杂聚合降级，控制客户端重试放大。

### Q138. 线上查询 P99 从 100ms 飙到 3s，如何按顺序排查？
**答：** ①确认是服务端还是网络端延迟；②定位特定 DSL、索引、分片或节点；③查 CPU、GC、IO、search queue、rejections；④对比索引增量/Segment Merge/部署变更；⑤在测试环境用 Profile/慢日志复现；⑥修复热点、查询或容量并回归 P95/P99。

### Q139. ES 数据突然少了 5%，怎么定位？
**答：** 先确认查询过滤/别名/PIT/权限及统计口径，排查 CDC 事件丢失、Bulk 部分失败、Mapping 拒收、乱序删除、索引切换和数据生命周期误删；用业务主键区间对账，修复消费后进行差异回补。

### Q140. 单一大租户占 80% 数据，如何避免影响其他租户？
**答：** 不能简单固定 `routing=tenant_id`，否则大租户集中单分片。可对大租户单独 Index、按数据规模分片、对租户路由分区或按业务对象 hash 分散；配合资源配额与查询限流。中小租户共享索引以减少分片总数。

### Q141. 如何设计允许搜索但对同步延迟严格告警的知识库？
**答：** 异步摄取 Parser→Chunk→Embedding→索引，维持每份文档 `PENDING/RUNNING/READY/FAILED` 状态；只有经过校验且索引搜索可见的版本才能标记 READY；错误保留原因并支持重试，监控消费积压、向量维度错误和索引延迟。

### Q142. 为什么向量 RAG 检索命中率很高，回答质量依旧很差？
**答：** 可能是 Chunk 边界破坏上下文、召回包含过时版本、reranker 排错、Prompt 把无关内容当事实、引用映射断裂。用 Recall@K + rerank nDCG + citation accuracy + answer faithfulness 分层定位，防止把所有问题归因于 embedding。

### Q143. 需要严格数据隔离的 SaaS 如何选索引架构？
**答：** 高隔离需求考虑独立索引或独立集群与凭据/角色；大量小租户可共享索引但必须强制 tenant filter 和 ACL。查询 API、聚合、自动补全、缓存、日志和导出均需测试越权路径，避免只校验文档主查询。

### Q144. 如果 ES 集群不可用，业务如何降级？
**答：** 将搜索与核心交易解耦；交易仍写 MySQL，用户搜索显示可解释降级或使用有限的数据库备用查询；写侧事件通过 Outbox/MQ 缓冲，ES 恢复后补偿重建；不能让 ES 故障反向阻塞核心事务提交。

### Q145. 架构师如何证明自己的 ES 方案是合理的？
**答：** 提供压测证据（数据规模、真实关键词分布、并发、P50/P95/P99、索引吞吐、失败率、Heap、CPU、IO）、故障演练、恢复时间、数据一致性对账、成本模型与容量曲线。没有实测指标的“最佳分片数/最佳批次大小”不是可靠结论。

---

## 十二、可执行 DSL 与运维命令速查

> 以下 DSL 主要针对自建 Elasticsearch 8.x / 9.x 的常规 REST API；在 Kibana Dev Tools 中逐条执行。新建索引使用演示名 `interview_docs`，不要在生产误执行删除或覆盖。

### 1. 显式 Mapping，创建索引

```http
PUT /interview_docs
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "refresh_interval": "1s"
  },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "tenant_id": { "type": "keyword" },
      "doc_id": { "type": "keyword" },
      "title": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
      },
      "content": { "type": "text" },
      "status": { "type": "keyword" },
      "created_at": { "type": "date" }
    }
  }
}
```

### 2. 插入演示文档并等待搜索可见

```http
PUT /interview_docs/_doc/tenant-a-001?refresh=wait_for
{
  "tenant_id": "tenant-a",
  "doc_id": "001",
  "title": "Elasticsearch 倒排索引入门",
  "content": "Lucene 使用倒排索引完成全文搜索",
  "status": "published",
  "created_at": "2026-11-02T08:00:00Z"
}
```

### 3. Bool 组合 + 租户与状态过滤

```http
GET /interview_docs/_search
{
  "size": 20,
  "query": {
    "bool": {
      "must": [
        { "match": { "content": "倒排索引" } }
      ],
      "filter": [
        { "term": { "tenant_id": "tenant-a" } },
        { "term": { "status": "published" } },
        { "range": { "created_at": { "gte": "2026-01-01" } } }
      ]
    }
  }
}
```

### 4. 聚合查询（Top 状态）

```http
GET /interview_docs/_search
{
  "size": 0,
  "query": { "term": { "tenant_id": "tenant-a" } },
  "aggs": {
    "by_status": {
      "terms": { "field": "status", "size": 10 }
    }
  }
}
```

### 5. 使用 PIT + search_after 进行稳定分页

```http
POST /interview_docs/_pit?keep_alive=1m
```

把上一步响应返回的 `id` 填进下面的 `<PIT_ID>`；从上一页最后一条 hit 读取 `sort` 数组并放进下一页的 `search_after`。PIT 会加入 tiebreaker，实际排序值以服务器响应为准。

```http
GET /_search
{
  "size": 100,
  "pit": { "id": "<PIT_ID>", "keep_alive": "1m" },
  "query": { "term": { "tenant_id": "tenant-a" } },
  "sort": [ { "created_at": "asc" } ],
  "track_total_hits": false
}
```

> 后续页使用最新 PIT ID 和上一页最后 hit 的 `sort` 数组；全部完成后使用 `DELETE /_pit` 清理 PIT。不要设置 `from` 做深分页。

### 6. 原子切换读别名

```http
POST /_aliases
{
  "actions": [
    { "remove": { "index": "docs_v1", "alias": "docs_read" } },
    { "add": { "index": "docs_v2", "alias": "docs_read" } }
  ]
}
```

> 仅在 `docs_v1`、`docs_v2` 已存在且全量+增量追平后执行。切换命令的原子性不代表同步过程天然无丢数据窗口。

### 7. 集群与分片诊断命令

```http
GET /_cluster/health?pretty
GET /_cat/nodes?v
GET /_cat/indices?v&s=store.size:desc
GET /_cat/shards?v
GET /_cat/thread_pool/search,write?v
GET /_nodes/stats/jvm,indices,thread_pool,fs
GET /_nodes/hot_threads
GET /_cluster/pending_tasks
GET /_cluster/allocation/explain
```

> `_cluster/allocation/explain` 无请求体时可解释某个未分配分片；如需特定分片，可传 index/shard/primary。某些 CAT 字段和线程池名称因版本变化，必要时查本版本 API。

### 8. Profile API（诊断时短期开启）

```http
GET /interview_docs/_search
{
  "profile": true,
  "query": { "match": { "title": "搜索引擎" } }
}
```

### 9. 最小向量字段映射（3 维演示，不代表生产 embedding 维度）

```http
PUT /interview_vectors
{
  "mappings": {
    "properties": {
      "tenant_id": { "type": "keyword" },
      "content": { "type": "text" },
      "embedding": {
        "type": "dense_vector",
        "dims": 3,
        "similarity": "cosine",
        "index": true
      }
    }
  }
}

PUT /interview_vectors/_doc/1?refresh=wait_for
{
  "tenant_id": "tenant-a",
  "content": "倒排索引介绍",
  "embedding": [0.1, 0.2, 0.3]
}

GET /interview_vectors/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.1, 0.2, 0.3],
    "k": 5,
    "num_candidates": 20,
    "filter": { "term": { "tenant_id": "tenant-a" } }
  }
}
```

> 演示向量仅用于说明 API，不具备真实语义；生产请使用相同模型计算查询和文档 embedding，核对目标版本索引类型、维度与过滤语义。对最新 9.x 的融合检索，可优先参考官方 RRF Retriever / hybrid search 文档。

### 10. 高级面试口诀（正确前提下速记）

| 问题 | 10 秒回答 |
|---|---|
| ES 为什么搜索快？ | 倒排索引 + Lucene 段结构 + 分布式并行 + Page Cache |
| 写入为何搜索不到？ | Refresh 尚未使新段可见 |
| Flush 与 Refresh？ | Flush 是提交与新日志代，Refresh 是搜索可见 |
| Merge 为什么重要？ | 合并 Segment、回收删除标记，代价为 IO/CPU |
| text/keyword？ | 全文分词 vs 精确词项/排序聚合 |
| replica 的价值？ | 高可用和读扩展，通常不是写加速 |
| yellow/red？ | 缺副本 vs 缺主分片 |
| ES 写入一致性？ | Primary + in-sync 副本复制 + Translog 持久性 |
| 深分页？ | search_after + PIT |
| Bulk 事务？ | 不是；检查逐项失败并幂等重试 |
| MySQL 如何同步？ | Outbox/CDC + MQ + 版本幂等 + 对账补偿 |
| RAG 为什么 Hybrid？ | BM25 精确词项 + 向量语义互补 + RRF + Rerank |
| ES 为什么 OOM？ | 聚合/fielddata/映射/分片/Heap/脚本过载 |
| 如何做 ES 高可用？ | 多故障域 + 主副本 + 多数派管理节点 + 快照演练 |

### 11. 重点追问：面试官最希望听到哪些“边界”？

1. ES 的 Refresh 提供的是搜索可见性，而不是事务持久化的同义词。
2. 默认 `request` Translog 持久化不等于跨地域灾备；副本不等于快照。
3. ES primary-backup 复制与集群多数派选主是两回事；`wait_for_active_shards` 也不是永久写入副本数承诺。
4. Bulk 返回 HTTP 200 仍可能有单项失败。
5. `search_after` 最好配合 PIT 和稳定排序；不靠提高 `max_result_window` 蛮力解决深分页。
6. 多租户权限不能仅靠 routing、前端条件或后置 LLM 过滤来实现。
7. 分片数、Heap 大小、Bulk 批次、RRF 参数、向量 `num_candidates` 都需要实测，而非死记配置数值。
8. 新版 ES 的向量默认索引、Java Client、部分路由行为、生命周期及日志查询能力会随版本更新。

---

## 十三、参考资料（官方文档）

- [Elastic 产品版本与发布说明](https://www.elastic.co/docs/release-notes/elasticsearch)
- [Lucene 与 ES Near Real-time Search](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search)
- [Reading and Writing Documents / 主副本写入模型](https://www.elastic.co/docs/deploy-manage/distributed-architecture/reading-and-writing-documents)
- [Translog settings / durability](https://www.elastic.co/docs/reference/elasticsearch/index-settings/translog)
- [Shard Voting Configurations](https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation/modules-discovery-voting)
- [Index Settings / Shards / Refresh](https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules)
- [Doc Values](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/doc-values)
- [Pagination / search_after / PIT](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results)
- [Cluster health troubleshooting](https://www.elastic.co/docs/troubleshoot/elasticsearch/red-yellow-cluster-status)
- [Profile Search Requests](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-profile)
- [Dense Vector Field](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector)
- [Hybrid Search / RRF](https://www.elastic.co/docs/solutions/search/hybrid-search)
- [Official Java API Client](https://www.elastic.co/docs/reference/elasticsearch/clients/java)
- [Java Bulk API](https://www.elastic.co/docs/reference/elasticsearch/clients/java/usage/indexing-bulk)
- [Spring Data Elasticsearch 兼容矩阵](https://docs.spring.io/spring-data/elasticsearch/reference/6.2/elasticsearch/versions.html)

> **学习建议**：先能不看资料讲清「写入→搜索可见→副本复制→失败恢复」四条链，再练习用 Dev Tools 做 Mapping、Bool DSL、PIT 分页、集群故障诊断，最后把 CDC 一致性与 RAG 混合检索作为架构题准备。
