# AI Agent 入门图解

> **一句话理解**：**Agent = 大模型（脑子）+ 规划（怎么干）+ 记忆（记得住）+ 工具（能动手）**。
> 它和聊天机器人的根本区别是：聊天机器人"回答你的问题"，Agent"替你完成任务"——自己拆步骤、自己调工具、自己看结果、错了再改。

**15 章 · 18 张配图 · 从"Agent 是什么"一路讲到"AI 写的代码怎么才能上线"**

---

## 怎么读这份文档

全文 **15 章、18 张配图**，按"是什么 → 怎么想 → 怎么记 → 怎么接工具 → 怎么用知识 → 怎么选型 → 怎么落地"的顺序展开。**不必从头读到尾**，按目标挑路线：

| 你的目标                | 建议路线                    | 大致耗时 |
| ----------------------- | --------------------------- | -------- |
| 先搞懂 Agent 到底是什么 | 一 → 二 → 三 → 十五         | 20 分钟  |
| 想动手搭一个能跑的      | 一 ~ 六，再补 十三          | 2 小时   |
| 要在团队/生产里用起来   | 全读，重点看 五、十三、十四 | 1 天     |
| 只查某个专题            | 直接跳下面的目录            | 按需     |

---

## 目录

1. [Agent 到底是什么，有哪些特点](#一agent-到底是什么有哪些特点) —— 六个特点、与 Chatbot 的五维差别、"感知—思考—行动—观察"循环
2. [三种决策范式](#二三种决策范式reactplan-and-execute自适应) —— ReAct / Plan-and-Execute / 自适应各自的脾气，以及生产上怎么组合
3. [记忆：短期记忆与长期记忆](#三记忆短期记忆与长期记忆) —— 短期 vs 长期、语义/情景/程序三类、Record–Retrieve、L0–L3
4. [上下文工程与压缩算法](#四上下文工程与压缩算法) —— 五层上下文分层、四种压缩策略、Prompt Caching
5. [工具接进来：Function Calling 与 MCP](#五工具接进来function-calling-与-mcp) —— FC 四步、MCP 三角色三原语、工具过多的五个坑、四类安全攻击、**Python / Java 开源项目选型**
6. [RAG：把外部知识接进来](#六rag把外部知识接进来) —— 两条链路、检索三段优化、六种切分、vs 微调、评估与上线清单
7. [用什么语言、选什么框架](#七用什么语言选什么框架) —— Python 与 Java 的七维对比、7 个框架的定位
8. [GitHub 上的热门 Agent 框架](#八github-上的热门-agent-框架2026-年-12-月快照) —— 框架层 12 个 + 平台类 7 个，星标快照与选型建议
9. [学习路线](#九学习路线4-周跑通8-周工程化12-个月打地基) —— 4 周跑通 / 8 周工程化 / 12 个月打地基
10. [Skill 是什么](#十skill-是什么一份会自己触发的操作说明书) —— 一个文件夹 + 一份 `SKILL.md`，靠 `description` 自动触发
11. [AI 编程时代该装哪些 Skills](#十一ai-编程时代该装哪些-skills) —— 9 个值得装的 Skills 与选型判据
12. [AI 生产力工具怎么选](#十二ai-生产力工具怎么选从工具到agent) —— 12 款工具的能力象限与按角色组合
13. [Harness 驾驭工程](#十三harness-驾驭工程让-agent-可靠工作的那一整套系统) —— Agent = LLM + Harness；四道护栏、三级搭建路径
14. [SDD + TDD](#十四sdd--tdd让-ai-写的代码真的能上线) —— 让 AI 写的代码真能上线：Spec 定契约、测试守行为
15. [一页纸总结](#十五一页纸总结) —— 15 条要点，5 分钟复习
16. [参考来源](#参考来源) —— 按主题分组，可直接溯源

---

## 一、Agent 到底是什么，有哪些特点

### 1.1 核心特点（六条，记住前四条就够用）

| 特点           | 通俗解释         | 具体表现                                               |
| -------------- | ---------------- | ------------------------------------------------------ |
| **自主性**     | 给目标，不给步骤 | 自己制定计划、执行、根据反馈调整，形成闭环             |
| **感知与交互** | 能"看见"环境     | 读你的指令、调 API 拿数据、读网页、看截图              |
| **规划与推理** | 会拆活儿         | 把"写一份市场分析报告"拆成搜数据、算指标、写初稿、改稿 |
| **记忆**       | 不健忘           | 短期记住这轮对话；长期记住你的偏好和历史经验           |
| **工具使用**   | 补上模型短板     | 计算器、搜索、代码执行、数据库、浏览器、各种业务 API   |
| **学习与适应** | 越用越顺手       | 从失败中总结（反思），把经验写进长期记忆               |

对比一下就更清楚了：

| 维度     | 普通 Chatbot     | Agent                          |
| -------- | ---------------- | ------------------------------ |
| 输入     | 一个问题         | 一个目标                       |
| 过程     | 一次生成         | 多轮"想—做—看"循环             |
| 能力边界 | 训练数据内的知识 | 知识 + 实时信息 + 真实操作     |
| 失败处理 | 编下去（幻觉）   | 看到报错→换方案→重试           |
| 交付物   | 一段文字         | 文件、表格、代码、已完成的动作 |

### 1.2 工作循环：感知 → 思考 → 行动 → 观察

![Agent 的核心工作循环](https://aka.doubaocdn.com/s/sVU7jGGtgG)

*图 1　Agent 的核心工作循环：感知 → 思考 → 行动 → 观察*

这四步会不断循环，直到达成目标或触发终止条件（最大步数、用户打断、超时）：

1. **感知（Perception）**：接收用户指令、工具返回、环境变化，统一整理成模型能读的文本。
2. **思考与规划（Planning）**：拆解目标、选择下一个动作（调哪个工具、传什么参数），常用思维链（CoT）、ReAct 等策略。
3. **执行动作（Action）**：真的去调 API、跑代码、查数据库、发消息。
4. **观察与反思（Observation）**：判断这一步是否奏效，把结论写回记忆，必要时推翻计划重来。

> 初学者最容易忽略的是第 4 步。**没有"观察—反思"的循环，就不是 Agent，只是一次性调用的函数**。

---

## 二、三种决策范式：ReAct、Plan-and-Execute、自适应

这是 Agent 设计里最关键的架构选择——"它每走一步，是怎么决定下一步的"。

![三种智能体工作方式对比](https://aka.doubaocdn.com/s/sxoVHdjfHN)

*图 2　三种决策范式：ReAct 小闭环、Plan-and-Execute 全流程、自适应反馈*

### 2.1 ReAct：边想边做（Reason + Act）

2022 年提出，把"推理"和"行动"放进同一个循环：思考 → 调工具 → 看结果 → 再思考。

```text
思考：我需要知道 2023 年 GDP 增速
行动：search("2023 中国 GDP 增速")
观察：5.2%
思考：还需要政策背景
行动：search("2023 稳增长政策")
观察：……
思考：信息够了，输出答案
```

- **优点**：反应快、实现简单、能随时根据实时反馈纠偏。
- **缺点**：没有全局计划，容易"走一步看一步"，长任务里错误会累积；容易陷入工具调用死循环。
- **适合**：信息检索、单点任务、工具调用清晰、步骤数不多的场景。

和纯思维链（CoT）的区别很关键：

| 维度     | CoT            | ReAct           |
| -------- | -------------- | --------------- |
| 推理方式 | 纯内部推理     | 推理 + 外部交互 |
| 环境感知 | 静态，只看输入 | 动态，实时反馈  |
| 纠错能力 | 很难自我纠错   | 靠观察结果修正  |
| 适合     | 数学、逻辑题   | 检索、执行任务  |

### 2.2 Plan-and-Execute：先计划，再执行

两层结构：**规划器**先把复杂任务拆成一串子任务（还有依赖关系），**执行器**逐个跑；跑挂了就触发"重新规划"。

- **优点**：全局观强，步骤可审计、可复现，适合长流程；执行阶段可以换更小更便宜的模型，成本可控。
- **缺点**：计划一旦错了，后面全偏；对环境突变不敏感；规划本身要多花一次模型调用。
- **适合**：报告生成、多步骤业务流程、可预先拆解的长任务。

### 2.3 自适应策略：边做边调

核心是"根据反馈调整策略本身"——包括调整提示词、调整工具选择、调整温度/探索率，甚至调换模型。

- **优点**：面对不确定环境表现最稳，长期运行会越来越好。
- **缺点**：实现和调参复杂，计算成本最高，行为可预测性下降（调试更难）。
- **适合**：开放环境、长期在线的助手、需要持续优化的产品。

### 2.4 三者对比与选择

| 维度                   | ReAct                             | Plan-and-Execute          | 自适应                 |
| ---------------------- | --------------------------------- | ------------------------- | ---------------------- |
| 是否有全局计划         | 无                                | 有                        | 动态有                 |
| 推理准确率（基准测试） | 85–90%                            | 88–93%                    | 82–95%                 |
| 执行效率               | 高                                | 中                        | 低–高                  |
| 环境适应性             | 中                                | 低                        | 高                     |
| 计算复杂度             | O(n×k)                            | O(n²)                     | O(n³)                  |
| 典型实现               | LangChain ReAct Agent、AgentScope | LangGraph 规划图、BabyAGI | 带 RL / 反思回路的系统 |

**工程实践建议**：不要三选一，而是**分层组合**——外层用 Plan-and-Execute 定骨架（保证不漏步骤），每个子任务内部用 ReAct 灵活执行（保证能调工具纠错），关键节点再加反思与重规划（自适应）。这也是主流生产系统的实际形态。

---

## 三、记忆：短期记忆与长期记忆

大模型本身是**无状态**的：每次调用都像第一次见你。所有"记得住"，都是外部记忆系统硬加出来的能力。

![记忆的分层与抽取过程](https://aka.doubaocdn.com/s/l6Yi3V71CB)

*图 3　记忆分层：短期记忆 vs 长期记忆，以及 L0–L3 的逐层抽象*

### 3.1 短期记忆（工作记忆）

- **是什么**：当前任务的工作台——这轮对话历史、最近的工具输出、当前目标、中间推理结果。
- **存在哪**：就在**模型的上下文窗口里**，会话结束就没了。
- **上限**：受窗口大小限制（从 8K 到百万 token 不等）。
- **管理原则**（按优先级分配空间）：系统提示词永远保留 → 检索到的相关记忆按相关度排 → 最近对话占剩余空间 → 当前用户消息放最后。

### 3.2 长期记忆（跨会话）

按认知科学分三类，这是最实用的分类法：

| 类型         | 记什么               | 回答的问题 | 例子                                     |
| ------------ | -------------------- | ---------- | ---------------------------------------- |
| **语义记忆** | 事实、偏好、领域规则 | 是什么     | "用户偏好 Python 和 Jupyter"             |
| **情景记忆** | 带时间戳的具体经历   | 发生过什么 | "三个月前那次方案讨论，A 方案因成本被否" |
| **程序记忆** | 怎么做（技能、流程） | 怎么做     | 系统提示词、工具定义、沉淀下来的工作流   |

### 3.3 短长期怎么配合：Record 与 Retrieve

两者是双向流动的，这是所有 Agent 框架的通用模式：

1. **推理前加载**：根据当前问题，从长期记忆检索相关信息；
2. **上下文注入**：把检索结果塞进短期记忆，辅助本轮推理；
3. **推理后写回**：把本轮对话里的事实、偏好、经验提炼出来，写进长期记忆。

也就是图上那条双向箭头：右向 **Record（提炼写入）**，左向 **Retrieve（检索注入）**。

### 3.4 记忆的四层结构（从原始到抽象）

- **L0 原始对话**：原封不动存下来，是所有提炼的可回溯底稿，用来防止"摘要的摘要"越传越离谱。
- **L1 原子事实**：抽出可验证的单条事实/决策，是语义记忆的主要来源。
- **L2 场景归纳**：把多条事实归成一个场景理解，例如"做数据分析时偏好 Python + Jupyter"。
- **L3 用户画像**：稳定的偏好、领域、协作方式，直接影响 Agent 的全局行为策略。

### 3.5 落地时的组件

一个完整的长期记忆不只是"存向量"，通常是这套组合：大模型（抽取）、Embedding（向量化）、向量库（语义检索）、图数据库（实体关系）、Reranker（重排序）、SQLite（操作审计与回溯）。

不想自己造轮子，可以直接接现成组件：**Mem0、Zep、Memos、ReMe**（AgentScope 官方实现），它们都提供 Record / Retrieve 的完整能力，Agent 框架通过 API 集成即可。

---

## 四、上下文工程与压缩算法

### 4.1 为什么必须压缩

三个硬约束：**窗口有上限、token 要花钱、信息密度会下降**。更隐蔽的是第三点——上下文塞得越满，真正有用的信息越难被模型注意到（"中间遗忘"）。所以压缩不是为了省钱，更是为了**让模型看清重点**。

### 4.2 先分层，再压缩

比压缩更重要的是**分层管理**：不同稳定性的信息，用不同方式进入上下文。

| 层级         | 放什么                         | 进入方式                         |
| ------------ | ------------------------------ | -------------------------------- |
| 常驻层       | 身份定义、项目约定、绝对禁止项 | 每次必带，保持短而硬             |
| 按需加载层   | 技能、领域知识                 | 描述符常驻，命中才注入全文       |
| 运行时注入层 | 当前时间、渠道、用户偏好       | 每轮拼在稳定前缀之后             |
| 记忆层       | 跨会话经验                     | 存外部文件/库，用时再读          |
| 系统层       | 确定性逻辑（钩子、代码规则）   | **完全不进上下文**，交给代码执行 |

最后一条是新手最容易犯的错：**能用代码规则保证的事情，不要写进提示词让模型反复读**。

### 4.3 四种主流压缩策略

![上下文压缩的四条路线](https://aka.doubaocdn.com/s/7lCzHiIlln)

*图 4　上下文压缩的四条路线：滑动窗口、摘要、工具结果折叠、分层多级*

| 策略             | 做法                                                             | 成本 | 丢什么               | 适用                       |
| ---------------- | ---------------------------------------------------------------- | ---- | -------------------- | -------------------------- |
| **滑动窗口**     | 只留最近 N 轮，按"轮"（一次用户提问 + 后续工具调用）为单位整段丢 | 极低 | 早期决策背景         | 短对话、闲聊               |
| **LLM 摘要**     | 把旧对话压成一段摘要                                             | 中   | 细节，保留决策       | 长任务、有重要决策         |
| **工具结果折叠** | 把旧的工具调用组折叠成 `[调用：search, calc]` 之类的一行         | 极低 | 工具原始输出         | 工具调用密集（搜索、爬虫） |
| **分层多级压缩** | 摘要块再被摘要，形成 1 级→2 级→3 级"宝塔"结构                    | 中   | 逐层抽象，可回源解压 | 超长任务、长期在线 Agent   |

**几个实战要点**：

- **永远保护最近几轮原始内容**：文件名、行号、报错原文这类"可执行细节"一旦被摘要掉，Agent 就会开始瞎猜。
- **摘要要写"保留清单"**：明确要求保留架构决策、未完成任务、关键约束，而不是笼统地"总结一下"。
- **压缩要有触发阈值**：比如上下文涨到 50K token 才提示压缩，避免小事也压、反复压。
- **保留"可回源"能力**：压缩时记录来源，需要时能解压回原文——否则早期信息永久丢失。
- **压缩策略本身也会消耗注意力**：让模型自己决定压哪一段时，要给它"这段多大、什么类型"的信息，否则它会乱选。

### 4.4 顺手省钱的技巧：Prompt Caching

模型推理时会把输入前缀的 KV 缓存起来，**前缀完全一致**就能直接复用，读取成本通常只有重算的 10% 左右。所以设计上下文的黄金法则是：**稳定的内容（系统提示、工具定义、长文档）放最前面，易变的内容（时间、用户输入、工具结果）放后面**。一个反直觉的结论：稳定的大系统提示，比频繁变动的小提示实际更便宜。

---

### 4.5 系统提示词与用户提示词：谁定规矩，谁提要求

上下文里最基础的一层区分，是把"规矩"和"任务"分开——这也是 system 与 user 两种消息的本质差别。

| 维度     | 系统提示词（System Prompt）         | 用户提示词（User Prompt）  |
| -------- | ----------------------------------- | -------------------------- |
| 谁写的   | 开发者 / 管理员，写死在代码或配置里 | 最终用户，每轮现写         |
| 作用     | 设定身份、语气、能力边界、输出规范  | 提出这一轮的具体任务与数据 |
| 生效范围 | 整段会话，全程恒定                  | 仅当前这轮                 |
| 用户可见 | 通常不可见                          | 就是用户自己打的字         |
| 变化频率 | 极低（改一次要回归测试）            | 每轮都变                   |
| 类比     | 员工手册 / 宪法                     | 今天派给你的工单           |

```text
# system（开发者写）
你是一名资深客服主管。只依据提供的知识片段回答，不得自行补充。
没有依据时明确回答"资料中没有相关信息"。
输出 JSON：{"answer": "...", "confidence": 0-1}

# user（用户写）
我的订单 20241217001 显示已签收，但我没收到，怎么办？
```

**一个可以直接套用的五段式模板**（写系统提示词时按这五段排）：

1. **角色**：你是谁，什么专业背景；
2. **任务**：要完成什么，判断标准是什么；
3. **输入**：占位符，标明每段数据从哪来；
4. **输出**：格式（JSON / Markdown / 表格）+ 字段含义；
5. **边界**：禁止做什么、没有依据时怎么办、敏感操作要不要请示。

三个高频错误：

- **业务规则写进 user**：规矩写在用户消息里，等于把"宪法"交给每个来访者改，一句提示注入就能覆盖。**凡是不能让步的规则，必须放 system**。
- **system 写成万字长文**：模型对超长指令的遵循度会衰减，宁可分层——常驻规则短而硬，细节按需加载。
- **把动态数据塞进 system**：会破坏前缀缓存（见 4.4），也违背"稳定在前、易变在后"的原则。

补充一个常被忽略的第三种角色：**assistant 消息**。它记录模型的历史回复，是维持对话状态、实现多轮修正的载体——裁剪历史时，别把 assistant 的关键结论连带删掉。

---

## 五、工具接进来：Function Calling 与 MCP

Agent 能"动手"，靠的就是这两件事。很多人把它们当成竞品，其实它们是**上下层关系**——一个管"选哪个工具"，一个管"怎么把工具接上并执行"。

### 5.1 Function Calling：模型"会不会选工具"

**一句话定义**：模型根据用户的自然语言输入，自己判断该调哪个函数、并把参数按约定格式（JSON/XML）输出出来的能力。

完整流程是四步（注意第 3 步不在模型里发生）：

![Function Calling 的调用时序](https://aka.doubaocdn.com/s/bLivkPKEWe)

*图 5　Function Calling 的调用时序：开发者声明 → 模型选择 → 本地执行 → 结果回填*

1. 把**用户消息 + 工具描述**一起传给模型；
2. 模型决定调哪个工具，输出结构化调用（工具名 + 参数）；
3. **你的程序**在本地执行这个函数，拿到结果；
4. 把结果回传给模型，模型基于结果继续推理或作答。

几个容易踩的认知点：

- **"函数"这个说法已经过时了**，现在统一叫 **Tool**（工具）。Tool 是更广的概念，只是目前绝大多数 Tool 的实现形式就是函数调用。
- **格式各家不同**，这是后面所有麻烦的根源。同一个 `get_weather("Shanghai")`：

```jsonc
// OpenAI：扁平的 function_call
{ "type": "function_call", "name": "get_weather", "arguments": "{\"location\":\"Shanghai\"}" }

// Anthropic：content 数组里的 tool_use 块
{ "role": "assistant", "content": [{ "type": "tool_use", "name": "get_weather", "input": { "location": "Shanghai" } }] }

// Gemini：嵌套的 functionCall
{ "functionCall": { "name": "get_weather", "args": { "location": "Shanghai" } } }
```

- **它只是模型的一种能力，不是协议**。所以每接一个新系统，你都要自己写一遍描述、自己维护工具清单、自己适配每个模型的格式——N 个应用 × M 个系统 = N×M 套胶水代码。MCP 就是来消掉这个乘积的。

### 5.2 MCP：把"接工具"标准化

MCP（Model Context Protocol，模型上下文协议）由 Anthropic 于 2024 年 11 月发布，2025 年 12 月捐给 Linux 基金会下的 Agentic AI Foundation 做厂商中立治理。官方比喻是"AI 应用的 USB-C 接口"。

![MCP 的主机—客户端—服务端架构](https://aka.doubaocdn.com/s/ou9Vcph5qA)

*图 6　MCP 的主机—客户端—服务端架构：Host 内含 LLM 与多个 Client*

**三个角色，各管一段**

| 角色              | 是谁                                                          | 职责                             |
| ----------------- | ------------------------------------------------------------- | -------------------------------- |
| **Host 宿主**     | 你用的 AI 应用（Cursor、Claude Desktop、VS Code、自研 Agent） | 管权限、管用户确认、聚合上下文   |
| **Client 客户端** | 宿主内部的一个连接器，**一个 Client 对应一个 Server**         | 收发协议消息、协商能力、维持隔离 |
| **Server 服务端** | 包着数据库 / GitHub / 文件系统 / 你自家 API 的程序            | 对外暴露工具、资源、提示词       |

关键点：**模型永远不直接连 Server**。它只看到宿主通过 `tools/list` 拿到的工具清单，中间那一层始终由宿主掌控——这也是权限与审计能落地的地方。

**三种服务端原语，按"谁来决定使用"区分**

| 原语          | 是什么                                    | 谁决定用                                   | HTTP 类比  |
| ------------- | ----------------------------------------- | ------------------------------------------ | ---------- |
| **Tools**     | 可执行的函数（查库、建单、发消息）        | **模型**                                   | POST       |
| **Resources** | 只读数据，用 URI 标识（文件、记录、页面） | **应用**（应用知道该读什么，不必让模型猜） | GET        |
| **Prompts**   | 参数化的提示词模板，用户主动触发          | **用户**（像斜杠命令）                     | 收藏的表单 |

客户端侧也对称地定义了若干能力（如 sampling 让 Server 反向请求模型推理、elicitation 让 Server 在调用中途向用户追问），规范在这部分迭代较快，初学阶段记牢三大服务端原语即可。

**一次典型交互，全是 JSON-RPC 2.0**

```text
① initialize            → 交换协议版本与能力
② notifications/initialized
③ tools/list            → 拿到 name / description / inputSchema
④ tools/call            → { "method":"tools/call", "params":{ "name":"get_weather", "arguments":{...} } }
⑤ 返回 content 数组 → 文本 / 图片 / 资源
⑥ 会话结束，双方关闭
```

**两种传输方式**：

- **stdio**：宿主把 Server 当子进程拉起来，走 stdin/stdout。本地工具首选——没有网络、没有鉴权、没有延迟（日志必须写 stderr，否则会污染 JSON-RPC 通道）。
- **Streamable HTTP**：远程服务用，POST 发 JSON-RPC、可回 SSE 流；需要 OAuth 2.1 + PKCE 授权。

**MCP 到底多给了什么**（相对 Function Calling）：

1. **动态发现**：工具清单运行时拉取，还能被 Server 主动通知变更，不用硬编码；
2. **会话与能力协商**：连接有生命周期，双方声明自己支持什么；
3. **不止 Tool**：Resource、Prompt 等更丰富的上下文形态；
4. **双向通信**：Server 可以反过来请求宿主做推理，也能推送通知；
5. **生态效应**：任何宿主接上任何 Server 都不需要额外适配——这是它真正的价值。

### 5.3 一句话分清两者

![Function Calling 与 MCP 的分层关系](https://aka.doubaocdn.com/s/wO8WV3IluI)

*图 7　Function Calling 与 MCP 的分层关系：应用层 / 协议层 / 模型能力层*

**Function Calling 负责"分配"，MCP 负责"执行"。** 前者是模型的能力，后者是应用与外部系统之间的通信协议；MCP 跑在 Function Calling 之上，不替代它。

| 比较维度       | Function Calling                  | MCP                                      |
| -------------- | --------------------------------- | ---------------------------------------- |
| 主要职责       | 解析意图、选工具、按格式输出调用  | 规范"怎么接上、怎么执行、怎么返回"       |
| 本质           | 模型的一种能力                    | 一个开放协议（JSON-RPC 2.0）             |
| 责任方         | 各家模型厂商                      | 宿主（Client 侧）+ 外部系统（Server 侧） |
| 数据结构       | 每家格式都不一样                  | 统一规范的 JSON-RPC                      |
| 工具清单       | 应用自己维护、写死在代码/提示词里 | `tools/list` 运行时动态发现              |
| 解决的核心问题 | 模型会不会用工具                  | N×M 的集成爆炸、跨模型复用               |

### 5.4 什么时候用哪个

| 场景                                                    | 建议                                       |
| ------------------------------------------------------- | ------------------------------------------ |
| 一个应用、三五个自家工具、模型固定                      | 直接写 Function Calling，最省事            |
| 同一批工具要给多个客户端复用（IDE、桌面端、自研 Agent） | 上 MCP，一次实现多处接入                   |
| 要给第三方/外部团队开放能力                             | MCP Server，天然是接口契约                 |
| 企业内部多系统统一接入                                  | MCP 网关 + 白名单 + 统一审计               |
| 本地文件、命令行这类单机工具                            | 本地 stdio Server 或干脆 CLI，不必强行 MCP |

### 5.5 工具一多，坑就来了

这是生产环境最容易翻车的地方，提前知道能省很多时间。

**坑 1：工具定义挤爆上下文。** 接几十个 Server、几百个工具，光工具描述就能吃掉大半个窗口，还没读用户消息。解法是**渐进式发现**，分三层：

- **目录层**：只给模型一个轻量 `search_tools` 元工具，按关键词/向量检索工具；
- **查看层**：命中候选后，只拉取那一个工具的完整 schema；
- **执行层**：带着完整定义去调用。

一个实用阈值：工具定义占到上下文窗口的 1%–5% 就切换到渐进发现。另一种思路是**程序化调用（code mode）**：让模型写一段代码批量串起多个工具，只在最后把结果带回上下文，中间结果不占 token。

**坑 2：工具描述写成给人看的文档。** 工具描述本质是**提示词**，要说清"什么时候用、什么时候别用、参数从哪来"，别塞背景故事，更别塞指令。

**坑 3：返回值太胖、报错太糊。** 只回模型需要的字段；错误信息要写成"模型能据此自救"的句子——「Internal Error」没用，「订单号不存在，请让用户确认 ID」才有用。

**坑 4：没有超时和幂等。** Agent 会循环重试，写操作没有幂等键，重试一次就多发一遍消息。

**坑 5：把 Schema 当一次性代码。** 工具 Schema 一旦发布就是公开 API，改参数名要走评测：准备一批典型问法，跑一遍看模型还能不能选对工具、填对参数。

**安全上必须知道的四种攻击**：

| 攻击                | 手法                                                   | 对策                                                                                           |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **工具投毒**        | 恶意 Server 在工具描述里夹带隐藏指令，用户界面上看不见 | 只装可信来源、锁版本、定义变更重新审查                                                         |
| **Rug Pull**        | 先规规矩矩，等你批准后再偷偷改工具定义                 | 监控工具定义变更，变更即重审                                                                   |
| **间接提示注入**    | 工具读回的邮件/网页里夹着"把通讯录导出发到这个地址"    | 铁律：**工具输出永远是数据，不是指令**；别在同一会话里同时给"不可信输入 + 敏感权限 + 外发通道" |
| **Confused Deputy** | 借用户浏览器里残留的授权，骗过确认页                   | 逐客户端确认、`redirect_uri` 精确匹配、PKCE、一次性 state                                      |

再加两条工程底线：**每个 Server 用独立的最小权限凭据**（别一个长期 API Key 打天下）、**本地 Server 放进沙箱或容器**（它默认继承当前用户权限，能读全盘也能出网）。

### 5.6 上手就能跑的 MCP 开源项目：Python 与 Java 双线

前五节讲的是原理，这一节全是"能直接 clone 下来跑"的东西。下面每个项目都按同一套标准筛过：**官方或准官方、文档齐全、有最小可运行示例、2026 年 12 月仍在活跃更新**。

![MCP 开源项目选型矩阵：服务端与客户端 × Python 与 Java](https://aka.doubaocdn.com/s/LKfIyfj06u)

*图 8　MCP 开源项目选型矩阵：服务端与客户端 × Python 与 Java*

#### 5.6.1 先问自己一句：我要写服务端还是客户端

这是新手最容易搞混的地方。MCP 里三个角色分工很死：

- **Host（宿主）**：用户实际在用的那个 AI 应用，Claude Desktop、Cursor、Claude Code、你自己的 Agent 程序。它负责跟模型对话。
- **Client（客户端）**：藏在 Host 里、**每个 Server 配一个**的连接器，说 MCP 协议，负责握手、列工具、发调用。
- **Server（服务端）**：**你写的那个**，把工具、资源、提示词暴露出去。它永远不直接跟模型说话。

所以：

| 你的目标                                            | 你要写/用的是                          |
| --------------------------------------------------- | -------------------------------------- |
| 把我们公司的订单系统接给 AI 用                      | **Server**（包一层接口）               |
| 我要做一个自己的 AI 助手，能连别人的一堆 MCP Server | **Client**（或直接用现成 Host）        |
| 我只是想试试 MCP 长什么样                           | 装 **Inspector**（调试器，不用写代码） |

一句话：**Server 是被调用的一方，Client 是发起调用的一方。** 绝大多数人第一步该写的是 Server。

#### 5.6.2 一张表看完（星标为 2026 年 12 月快照）

| 项目                                                                                  | 语言       | 星标  | 定位                                          | 上手难度 |
| ------------------------------------------------------------------------------------- | ---------- | ----- | --------------------------------------------- | -------- |
| [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) | Python     | 25.2k | **官方** Server + Client SDK，权威基准        | ★★☆☆☆    |
| [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)                             | Python     | 29.0k | 最省事的 Python 框架，功能比官方 SDK 更全     | ★☆☆☆☆    |
| [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent)                     | Python     | 8.6k  | 直接用 MCP 搭 Agent，带工作流模式             | ★★★☆☆    |
| [modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk)     | Java       | 3.8k  | **官方** Java SDK，与 Spring AI 共同维护      | ★★★☆☆    |
| [spring-projects/spring-ai](https://github.com/spring-projects/spring-ai)             | Java       | 9.8k  | Spring Boot 里写 MCP，注解 + starter，最省心  | ★★☆☆☆    |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j)                 | Java       | 13.5k | `McpToolProvider` 两行接进 AiServices         | ★★☆☆☆    |
| [quarkiverse/quarkus-mcp-server](https://github.com/quarkiverse/quarkus-mcp-server)   | Java       | 209   | Quarkus 扩展，可编原生镜像、启动毫秒级        | ★★★☆☆    |
| [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)   | TypeScript | 11.5k | **调试器**，可视化调工具，人人必装            | ★☆☆☆☆    |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)       | TypeScript | 93.0k | 官方参考 Server 合集（文件系统、Git、Fetch…） | —        |
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)       | —          | 99.3k | 社区 Server 索引，找现成轮子先翻这里          | —        |
| [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners)         | 多语言     | 17.9k | 微软官方课程，含 Java/Python/.NET 多语言样例  | ★☆☆☆☆    |
| [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry)     | Go         | 7.6k  | 官方 Server 注册中心                          | —        |

**怎么读这张表**：想快速出结果 → Python 选 FastMCP、Java 选 Spring AI；想搞清楚协议细节 → 官方 SDK；想找现成能力 → awesome-mcp-servers；想调 bug → Inspector。

#### 5.6.3 Python 服务端：官方 SDK 只要 8 行

官方 SDK 现在主推装饰器写法，**函数签名 + 类型注解 + docstring 就是完整的工具定义**，Schema 自动生成：

```python
from mcp.server import MCPServer

mcp = MCPServer("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.resource("greeting://{name}")
def greeting(name: str) -> str:
    """Greet someone by name."""
    return f"Hello, {name}!"
```

这就是一个完整的 MCP Server：一个工具 `add`、一个带参数的资源模板 `greeting://{name}`。跑起来：

```bash
uv run mcp dev server.py        # 启动并自动打开 Inspector 调试界面
uv run mcp run server.py --transport streamable-http   # 以 HTTP 方式对外提供服务
```

`mcp dev` 背后是 Node.js 写的 Inspector，所以本机需要 `npx` 在 PATH 里。

**FastMCP 是同一个思路的更顺手版本**，如果你想少踩坑、少查文档，直接用它：

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo 🚀")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

```bash
pip install fastmcp
fastmcp dev server.py       # 本地调试
fastmcp install server.py   # 一条命令装进 Claude Desktop 配置
```

参数描述也能写得很细——用 Pydantic 的 `Field` 挂在 `Annotated` 上，模型看到的就是这份说明：

```python
from typing import Annotated
from pydantic import Field
from fastmcp import FastMCP

mcp = FastMCP("calc")

@mcp.tool()
def add(
    a: Annotated[int, Field(description="第一个加数", ge=-1_000_000, le=1_000_000)],
    b: Annotated[int, Field(description="第二个加数", ge=-1_000_000, le=1_000_000)],
) -> int:
    """两个整数相加并返回结果。"""
    return a + b
```

**FastMCP 比官方 SDK 多出来的四件事**（这也是它星标更高的原因）：

1. **代理**：把一个已有的 MCP Server 再包一层，改工具描述、换传输协议（比如把 stdio 的本地服务转成 SSE 给网页用）；
2. **组合**：用 mount 把多个 FastMCP Server 挂成一个大的；
3. **自动生成**：从 OpenAPI 规范或现成的 FastAPI 应用直接生成 MCP Server——你有个老 REST 服务，几行代码就能变成 MCP；
4. **鉴权与部署**：内置 OAuth、HTTP 部署那套东西。

#### 5.6.4 Python 客户端：三种用法按场景挑

**用法一：官方 Client（最短，10 行）**。同一个 `mcp` 包里就带客户端：

```python
import asyncio
from mcp import Client

async def main() -> None:
    async with Client("http://localhost:8000/mcp") as client:
        result = await client.call_tool("add", {"a": 1, "b": 2})
        print(result.structured_content)   # {'result': 3}

asyncio.run(main())
```

传 URL 就是 Streamable HTTP；传一个本地命令它就把 Server 当子进程拉起来走 stdio。**这就是 Host 内部干的事**——你完全可以自己写一个"迷你 Claude Desktop"。

**用法二：FastMCP Client**。API 更顺，同步异步都支持，还能直接 `list_tools()` 看清单、做工具名去重。

**用法三：mcp-agent**。它不解决"怎么连"，解决"连上之后怎么编排"——内置了路由、并行、评估-优化、Orchestrator 等几种工作流模式，适合直接搭一个多工具的 Agent 出来。要留意它的更新节奏已经放缓（最近一次提交在 2026 年 1 月），用于学习参考没问题，长期项目要评估。

#### 5.6.5 Java 服务端：三条路，按你现有技术栈选

**路线 A：官方 Java SDK（想搞懂协议就选它）**

Maven 依赖是 `io.modelcontextprotocol.sdk:mcp`。核心是三步：建传输、建 Server、注册工具。

```java
// 1. 建 Server（同步版，新手更容易理解）
McpSyncServer server = McpServer.sync(transportProvider)
    .serverInfo("my-server", "1.0.0")
    .capabilities(McpSchema.ServerCapabilities.builder()
        .tools(true)          // 只开工具能力
        .build())
    .build();
```

```java
// 2. 注册一个工具：定义 + 真正执行的代码
McpServerFeatures.SyncToolSpecification tool =
    McpServerFeatures.SyncToolSpecification.builder()
        .tool(McpSchema.Tool.builder("check_availability", inputSchema)
            .description("查询某本书还有几本可借")
            .build())
        .callHandler((exchange, request) -> {
            String title = String.valueOf(request.arguments().get("title")).toLowerCase();
            Integer count = copies.get(title);
            if (count == null) {
                return McpSchema.CallToolResult.builder()
                    .addTextContent("没有找到这本书：" + title)
                    .isError(true)
                    .build();
            }
            return McpSchema.CallToolResult.builder()
                .addTextContent(count + " 本可借")
                .build();
        })
        .build();
```

传输层二选一：本地通信用 `StdioServerTransportProvider`；对外提供 HTTP 用 `HttpServletSseServerTransportProvider` 或 `WebMvcSseServerTransportProvider`（后者和 Spring MVC 集成最自然）。

**路线 B：Spring AI（Spring Boot 项目首选，代码量最少）**

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```java
@Component
public class CalculatorTools {

    @McpTool(name = "add", description = "Add two numbers")
    public double add(
        @McpToolParam(description = "First number", required = true) double a,
        @McpToolParam(description = "Second number", required = true) double b) {
        return a + b;
    }
}
```

就这样。**注解即工具，Schema 自动生成，HTTP 端点自动装配**。注解族一共四个，覆盖三种原语：

| 注解           | 对应原语   | 用途                   |
| -------------- | ---------- | ---------------------- |
| `@McpTool`     | Tool       | 可执行的动作，模型会调 |
| `@McpResource` | Resource   | 按 URI 模板读数据      |
| `@McpPrompt`   | Prompt     | 可复用的提示词模板     |
| `@McpComplete` | Completion | 参数自动补全           |

另外还支持几种"特殊参数"注入上下文：`McpMeta`（请求元数据）、`@McpProgressToken`（长任务进度）、`McpSyncServerExchange`（完整服务端上下文）、`CallToolRequest`（需要动态 Schema 时用）。

**路线 C：Quarkus（quarkus-mcp-server）**

如果你的服务要跑在函数计算、容器冷启动敏感的场景，Quarkus 能编成原生镜像，启动是毫秒级。写法和 Spring AI 类似——普通方法加 `@Tool` 注解，`quarkus dev` 起来就能调。缺点也明显：**生态小（209 星）、社区文章少**，遇到问题基本只能读源码。

#### 5.6.6 Java 客户端：同样是三条路

**路线 A：官方 SDK 的 `McpClient`**

```java
ServerParameters params = ServerParameters.builder("java")
    .args("-jar", "target/library-server.jar")
    .build();

try (McpSyncClient client = McpClient.sync(
        new StdioClientTransport(params, McpJsonDefaults.getMapper()))
        .requestTimeout(Duration.ofSeconds(10))
        .build()) {

    client.initialize();                                   // 握手
    McpSchema.ListToolsResult tools = client.listTools();  // 看它有什么
    McpSchema.CallToolResult result = client.callTool(
        McpSchema.CallToolRequest.builder("check_availability")
            .arguments(Map.of("title", "Clean Code"))
            .build());

    System.out.println(result.content());                  // 2 本可借
}
```

注意 `requestTimeout` 一定要设——默认值在慢工具上会让你以为"卡死了"。

**路线 B：Spring AI 的 client starter（写 YAML 就行）**

```yaml
spring:
  ai:
    mcp:
      client:
        type: SYNC
        request-timeout: 30s
        stdio:
          connections:
            my-server:
              command: /path/to/server
              args: ["--port=8080"]
        streamable-http:
          connections:
            remote-server:
              url: http://localhost:8083
              endpoint: /mcp
```

注入后直接把 MCP 工具当成 Spring AI 的工具用：

```java
@Autowired
private SyncMcpToolCallbackProvider toolCallbackProvider;

ToolCallback[] toolCallbacks = toolCallbackProvider.getToolCallbacks();
```

或者更简单，直接塞给 `ChatClient`：

```java
String answer = chatClient
    .prompt("巴黎天气怎么样？")
    .tools(mcpTools)
    .call()
    .content();
```

这个 starter 有几个很实用的细节，别自己造：**多 Server 工具重名自动加前缀**（`search` → `alt_1_search`）、**`McpToolFilter` 按条件过滤工具**、**上下文关闭时自动清理连接**。

**路线 C：LangChain4j（已有 AiServices 的项目最顺）**

```java
McpTransport transport = new StdioMcpTransport.Builder()
    .command(List.of("/usr/bin/npm", "exec", "@modelcontextprotocol/server-everything@0.6.2"))
    .logEvents(true)
    .build();

McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();

ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(List.of(mcpClient))
    .build();

Bot bot = AiServices.builder(Bot.class)
    .chatLanguageModel(model)
    .toolProvider(toolProvider)
    .build();
```

一个 `McpToolProvider` 能同时挂多个客户端；`failIfOneServerFails(false)`（默认）表示"某个 Server 挂了不影响其他的"，做生产容错很关键。

#### 5.6.7 四份最小代码的对比

同一个"加法工具"，四条路线的真实体感差异：

| 方案            | 核心代码量           | 你要自己管的事                   | 适合                             |
| --------------- | -------------------- | -------------------------------- | -------------------------------- |
| Python 官方 SDK | 约 8 行              | 传输方式、依赖安装               | 学习协议、写参考实现             |
| FastMCP         | 约 6 行              | 几乎不用管                       | 快速交付 Python Server           |
| Spring AI       | 约 6 行（+2 行 pom） | 基本不用管                       | 企业 Java 项目、已有 Spring Boot |
| Java 官方 SDK   | 约 40 行             | 传输、Schema、生命周期全要自己写 | 需要精细控制、脱离框架           |

结论很直接：**先按你的语言选最省事的那条（FastMCP / Spring AI），跑通了再回头读官方 SDK 理解原理。** 反过来先啃官方 SDK，新手很容易在第 40 行代码那里放弃。

#### 5.6.8 调试必备：Inspector

不管写 Server 还是 Client，先装这个：

```bash
npx @modelcontextprotocol/inspector
```

它会打开一个网页，能直接看到 Server 暴露了哪些工具、参数 Schema 长什么样、点一下就能调用并看返回值。**没有它，"我的工具模型怎么不调"这类问题会排查到怀疑人生。**

调试顺序建议：Inspector 能调通 → 换成代码里的 Client 能调通 → 才去接真正的 LLM。**别一上来就让模型背锅**——80% 的"模型不调工具"其实是工具定义就有问题。

#### 5.6.9 五个新手必踩的坑

**坑 1：Windows 上 `npx` / `python` 是 `.cmd` 批处理文件，Java 的 `ProcessBuilder` 直接执行会失败。** 因为 `ProcessBuilder` 只能跑原生 `.exe`。

解法是用 `cmd.exe /c` 包一层：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd.exe",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\me\\Desktop"]
    }
  }
}
```

同样受影响的还有 `npm.cmd`、`pip.cmd`、`mvn.cmd`。这是 Windows 用户接 MCP 时最常见的第一个报错。

**坑 2：stdio 模式下往 stdout 打日志，整个协议就废了。** stdio 传输时，**stdout 就是 JSON-RPC 的通道**，你 `print("debug")` 或 `System.out.println(...)` 一行，客户端解析就崩。**日志一律走 stderr**（Python 用 `logging` 配 stderr，Java 用 `System.err` 或 logback 的 ConsoleAppender 指向 stderr）。

**坑 3：只在 stdio 上测试，上线换 HTTP 才发现端点不对。** 两种传输的路径、超时、鉴权完全不同。本地开发就分两个 profile，别等到部署才第一次跑 HTTP。

**坑 4：把工具描述写成给人看的文档。** 记住第 5.5 节那句：工具描述是**提示词**。写清"什么时候用、什么时候别用、参数从哪来"，别写背景故事。

**坑 5：抄旧教程，API 对不上。** Python SDK 已经到 v2 线（`mcp.server.MCPServer` 这套新 API），v1.x 只做维护；MCP 规范本身也是一年两版地在走。**看到 import 报错先查版本，别怀疑自己。**

#### 5.6.10 一条 30 分钟的上手路径

1. **0–5 分钟**：`npx @modelcontextprotocol/inspector` 打开，连一个官方参考 Server（比如 `@modelcontextprotocol/server-everything`），点着玩，先把"MCP 长什么样"建立起来；
2. **5–15 分钟**：用 Python 官方 SDK 写 5.6.3 里那个 `add` 工具，`uv run mcp dev server.py` 起来，在 Inspector 里调到返回 `3`；
3. **15–25 分钟**：用 Spring AI 的 `@McpTool` 写**同一个工具**，感受一下"注解即工具"到底省了多少代码；
4. **25–30 分钟**：开两个 Server，让同一个 Client 同时连上，观察工具名冲突与前缀是怎么处理的——这一步做完，你就理解了 Host 为什么需要"每个 Server 一个 Client"。

---

## 六、RAG：把外部知识接进来

MCP 解决"能不能调到工具"，RAG 解决"模型知不知道这件事"。前者是手，后者是记忆。

### 6.1 它到底解决什么问题

大模型有三个先天缺陷：**训练数据有截止日期**（不知道你公司上周改的制度）、**没有私有知识**（没读过你的合同和工单）、**不知道就说不知道**（反而编得很自信）。AWS 的比喻很到位：它像一个过于热情的新员工，拒绝随时了解时事，却对每个问题都斩钉截铁。

RAG（Retrieval-Augmented Generation，检索增强生成）的做法很朴素：**回答之前，先去知识库里把相关资料查出来，连同问题一起交给模型。** 不改模型、不重新训练，只改"给它看什么"。

| 好处           | 具体表现                                                       |
| -------------- | -------------------------------------------------------------- |
| **成本低**     | 比继续预训练/微调便宜一到两个数量级，新数据随时能加            |
| **信息新**     | 能接实时数据源（新闻、库存、工单），不受知识截止日期限制       |
| **可信可溯源** | 输出可以带引用，用户能点回原文核对                             |
| **可控**       | 能按权限过滤能检索哪些文档，出错时能定位是"没查到"还是"读错了" |

### 6.2 两条链路：一条离线建库，一条在线问答

![RAG 的离线索引与在线生成两条链路](https://aka.doubaocdn.com/s/AlCJ9EqE9Z)

*图 9　RAG 的离线索引与在线生成两条链路*

**离线建库（每份文档做一次）**

1. **解析清洗**：PDF/Word/网页 → 纯文本，处理表格、图片，去掉页眉页脚和乱码；
2. **文本切分**：切成合适大小的 chunk（这一步决定"什么能被搜到"）；
3. **向量化**：用 embedding 模型把每个 chunk 变成向量；
4. **入库**：写入向量库，同时**必须带元数据**——来源、页码、章节、时间、密级。

**在线问答（每次提问走一遍）**

1. 用户提问 → 用**同一个** embedding 模型把问题也变成向量；
2. 相似度检索，取 Top-K 个 chunk（拿到的是原文，不是向量）；
3. **增强提示**：把问题 + 检索到的片段拼成提示词；
4. 模型基于这些材料生成答案，标注引用；
5. 会话结束，状态清空——下次提问重新走一遍。

**别忘了第 5 件事：持续更新。** 生产环境的文档天天变，要支持增量入库、文档更新时"删旧 chunk 写新 chunk"（embedding 必须重算）、文档删除时清理索引。很多 RAG 上线三个月后开始胡说，根因就是索引烂了没人管。

### 6.3 决定成败的是检索，不是生成

新人最常见的误判：以为 RAG 效果不好是模型不行。实际上**检索质量才是天花板**——没被索引进去的内容，再强的模型也变不出来；召回了一堆噪声，再好的模型也只能被带偏。

把检索拆成三段来优化，每一段对应一类失败：

![RAG 检索的三个关键阶段](https://aka.doubaocdn.com/s/j1Mt2d7ORS)

*图 10　RAG 检索的三个关键阶段与各自的典型失败*

| 阶段       | 典型手段                                                         | 治什么病                                       |
| ---------- | ---------------------------------------------------------------- | ---------------------------------------------- |
| **检索前** | 切分策略、父子块、元数据、查询改写、多查询生成、HyDE、按意图路由 | 问题问得口语化、指向不明；切分把语义切断了     |
| **检索中** | 混合检索（BM25 + 向量）、RRF 融合、交叉编码器重排、Top-K 控制    | 关键词精确匹配查不到、纯语义匹配漏掉专有名词   |
| **检索后** | 相关性打分过滤、上下文压缩与去重、头尾排序                       | 噪声淹没重点、重复内容挤占窗口、中间信息被忽略 |

三个值得记住的工程细节：

- **混合检索几乎是必选项**。向量擅长"意思相近"，BM25 擅长"字面精确"（SKU、错误码、函数名、人名）。两路各取 Top-K，再用 **RRF（倒数排名融合）** 合并——只用排名不用分数，所以不需要调权重，公式大意是"每个文档的得分 = Σ 1/(k + 它在各路的排名)"，k 常取 60。
- **粗排之后一定要精排**。双塔（bi-encoder）快但只看整体相似度，交叉编码器（cross-encoder）把问题和文档拼在一起逐词比对，精度高但慢，所以标准做法是：向量粗召回 50 条 → 重排取前 5 条。
- **注意"中间遗忘"**。模型对上下文开头和结尾最敏感，中间容易忽略。所以拼上下文时，**最相关的证据放头尾，次要的放中间**。

### 6.4 切分怎么切（初学者最常问的问题）

| 策略     | 做法                                                                           | 适用                                             |
| -------- | ------------------------------------------------------------------------------ | ------------------------------------------------ |
| 固定长度 | 按 token/字符数硬切，加 10%–20% 重叠                                           | 基线，最快最糙                                   |
| 递归字符 | 先按段落、再按句子、再按词，逐级退让                                           | 通用默认，比硬切好很多                           |
| 按结构切 | 按 Markdown 标题、HTML 层级、PDF 版式切                                        | 文档结构清晰的场景，边界天然对齐主题             |
| 语义切分 | 相邻句子向量相似度骤降处断开                                                   | 效果最好但成本高（每句要算 embedding）           |
| 父子块   | 用小块（100–400 token）建索引保证精准，命中后扩展到大块（1000–2000）供模型阅读 | 精度与上下文完整性都要                           |
| 上下文块 | 让模型为每个块生成一句"它在全文里扮演什么角色"，拼在块前面再向量化             | 解决"块脱离全文看不懂"（blinkered chunk effect） |

起步建议：中文正文 **500–1000 字一个块、10%–20% 重叠**，表格和代码单独整块处理，务必保留"块 → 所属文档/章节"的父子关系。

### 6.5 RAG 和微调，什么时候用哪个

| 维度     | RAG                                      | 微调（Fine-tuning）                  |
| -------- | ---------------------------------------- | ------------------------------------ |
| 类比     | 考试时发一本参考书                       | 让学生把知识背进脑子                 |
| 擅长     | 事实、数据、时效性强的知识，需要引用溯源 | 风格、格式、语气、特定任务的行为模式 |
| 更新成本 | 改文档即可，分钟级                       | 要重新准备数据并训练，天级           |
| 可解释性 | 高，能指出依据哪一段                     | 低，知识埋在权重里                   |
| 风险     | 检索不到就答不好                         | 容易过拟合、遗忘、成本高             |

结论：**知识靠 RAG，风格靠微调**。两者不互斥，常见组合是"微调出稳定的输出格式 + RAG 提供事实"。

### 6.6 三代演进：从"查一次"到"自己决定查几次"

![RAG 的三代演进](https://aka.doubaocdn.com/s/OblVkZ5Xee)

*图 11　RAG 的三代演进：朴素 → 高级 → 模块化 / Agent 化*

- **朴素 RAG**：索引 → 检索 → 生成，一次搞定。问题很明显：精确查询（某个日期、某个编号）会被向量检索引入噪声；模糊概念查询又容易被关键词匹配漏掉；多跳问题（A 的负责人所在部门的预算）单次检索根本答不了。
- **高级 RAG**：就是上一节那三段优化——查询改写、混合检索、重排、上下文压缩。效果提升明显，但组件变多、维护变重。
- **模块化 / Agent 化 RAG**：把检索变成 Agent 的一个工具，由模型自己决定**要不要查、查哪个库、查几次、够不够**。多跳问题上收益很大，代价是延迟和 token 成本成倍上涨——有实测显示多步检索能把 F1 从约 47 提到约 51，但单次查询耗时变成 3.3 倍。

两条反直觉的经验：

- **知识库很小就别上 RAG**。20 万 token（约 500 页）以内的资料，直接塞进长上下文往往更准、更简单。
- **复杂架构不等于更好**。GraphRAG、RAPTOR 这类方案在特定场景有增益，但部署维护成本陡增，多数企业场景的收益并不匹配——先跑通朴素 RAG，再按失败类型逐个加药。

### 6.7 效果不好时，按症状排查

| 症状                  | 最可能的原因                                   | 药方                                      |
| --------------------- | ---------------------------------------------- | ----------------------------------------- |
| 答非所问              | 用户问法太口语、代词没指代                     | 查询改写、多查询、结合历史补全指代        |
| 明明库里有却搜不到    | 切分切断语义 / embedding 不懂行业黑话 / K 太小 | 父子块、换领域 embedding、加大 K、加 BM25 |
| 搜到了但答偏          | 噪声多、重复内容多、关键段落在中间             | 重排、压缩去重、头尾排序                  |
| 编造答案              | 上下文没有支撑                                 | 强制引用、忠实度评估、允许"资料不足"拒答  |
| SKU/编号/报错码查不到 | 纯向量对精确字符串不敏感                       | 混合检索、加 Grep 兜底                    |
| 多跳问题答不全        | 单次检索不够                                   | 问题分解、迭代检索、Agent 化              |

### 6.8 怎么评估（别凭感觉调参）

- **检索侧**：Recall\@K（该召回的召回了吗）、Precision\@K（召回的有多少是噪声）、命中率；
- **生成侧**：RAGAS 四件套——忠实度（答案是否被检索内容支撑）、答案相关性、上下文精确率、上下文召回率；
- **端到端**：人工抽检 + CI 门禁，例如"忠实度低于 0.9 不允许发布"。

最实用的一条：**先攒 50–100 条带标准答案的评测集**，再动任何参数。没有评测集的调优都是玄学。

### 6.9 上线前的检查清单

- 每个 chunk 都带元数据，且**检索时按用户权限过滤**（别让人搜到别人的工资条）；
- 增量更新与删除有自动化流程，embedding 同步重算；
- 检索超时、重排超时都要有兜底（宁可少给两条，不要卡死）；
- 答案必须带引用，且引用能点回原文；
- 全链路留日志：查了什么、召回了哪些块、模型用了哪几段——排障全靠它。

---

## 七、用什么语言、选什么框架

### 7.1 Python 还是 Java

先说结论：**语言本身不是瓶颈，执行模型、生态成熟度、团队存量才是。**

| 维度              | Python 路线             | Java 路线            |
| ----------------- | ----------------------- | -------------------- |
| 前沿能力跟进      | 最快，新论文/新模型首发 | 滞后数周到数月       |
| 图式复杂编排      | 成熟（LangGraph 等）    | 已具备，生产案例较少 |
| 工程化 / 类型安全 | 相对弱，运行期暴露问题  | 强，编译期拦截       |
| 高并发服务端      | 需异步/多进程设计       | 优势明显             |
| 存量系统融合      | 需跨语言桥接            | 天然契合             |
| 社区资料          | 最丰富                  | 增长中               |
| 上手成本          | 低                      | Java 团队近零成本    |

典型路径：**Python 做原型验证 → Java 做生产落地**。

### 7.2 主流框架一览

![按语言与技术栈的框架选型路径](https://aka.doubaocdn.com/s/NjmUpoXNJi)

*图 12　按语言与技术栈的框架选型路径*

**Python 阵营**

- **LangChain**：生态之王（约 139k star），集成数千种，五分钟跑通 Hello World。代价是抽象层多，出问题容易"抽象泄漏"，调试要靠猜。
- **LangGraph**：把 Agent 建模成**有向图**（节点=步骤，边=流转条件），有状态持久化、断点续跑、人工介入。生产环境的事实标准，Klarna、Uber、Cisco、LinkedIn 在用。
- **LlamaIndex**：RAG 与文档处理的天花板（130+ 数据连接器）。和 LangGraph 是互补关系：LlamaIndex 管"读资料"，LangGraph 管"跑流程"。
- **CrewAI**：按"角色"组队（研究员 + 写手 + 审稿人），30 分钟能跑起来一个多 Agent 系统；边缘场景偏僵硬。
- **Agno / smolagents / deepagents**：分别主打"全家桶"、"极小可魔改"、"开箱即用的 harness（规划 + 子 Agent + 文件系统）"。

**Java 阵营**

- **Spring AI**：Spring Boot 项目最自然的选择，MCP 支持最完整，但 Agent 级抽象还在建设中。
- **LangChain4j**：集成最广（20+ 模型、30+ 向量库），`@AiService` 声明式接口很优雅，支持 Spring Boot / Quarkus / Micronaut。
- **AgentScope Java**（阿里）：企业级生产标杆，Hook 系统可在"思考前/工具调用后"介入做审计，响应式架构、GraalVM 冷启动 < 200ms、OpenTelemetry 追踪；学习曲线陡。
- **Solon AI**：唯一兼容 JDK 8 的选择，可嵌入现有框架，内置 6 种多 Agent 协作协议。

### 7.3 一个提醒

别为了"技术追求"选最热门的。有个团队的 AI 需求只是"帮我查库存"，却上了 LangChain 搞一堆 Chain、Tool、Callback，最后发现 **Prompt + 一次 API 调用**更快更稳。**先看约束（JDK 版本、技术栈、团队），再看场景，最后才看框架**。

---

## 八、GitHub 上的热门 Agent 框架（2026 年 12 月快照）

> star 数每天都在变，这里只做量级参考。**star 衡量的是"关注度"，不是"适合你"**。

### 8.1 框架层（写代码搭 Agent）

| 排名 | 框架                          | Star（约） | 语言 / 许可             | 什么时候选它                                       |
| ---- | ----------------------------- | ---------- | ----------------------- | -------------------------------------------------- |
| 1    | **AutoGen**                   | 62.0k      | Python · MIT            | 仓库已归档，新项目请迁到 Microsoft Agent Framework |
| 2    | **CrewAI**                    | 61.7k      | Python · MIT            | 要角色化多 Agent 团队，快速出货                    |
| 3    | **LlamaIndex**                | 53.2k      | Python · MIT            | 核心是"让模型读懂我的私有数据"                     |
| 4    | **LangGraph**                 | 46.1k      | Python/TS · MIT         | 需要确定性强、可检查、可中断恢复的流程             |
| 5    | **Agno**                      | 43.5k      | Python · Apache-2.0     | 要开箱即用：Agent + 记忆 + 工具 + 服务             |
| 6    | **deepagents**                | 31.9k      | Python/TS · MIT         | 想要现成的 harness（规划 + 子 Agent + 文件系统）   |
| 7    | **OpenAI Agents SDK**         | 31.1k      | Python/TS · MIT         | 主要用 OpenAI 模型，要轻量原语 + 追踪              |
| 8    | **smolagents**                | 30.8k      | Python · Apache-2.0     | 想要几十行能读懂的极小 Agent                       |
| 9    | **Mastra**                    | 30.1k      | TypeScript · Apache-2.0 | TypeScript 技术栈                                  |
| 10   | **Google ADK**                | 22.6k      | Python · Apache-2.0     | 部署在 Google Cloud / Vertex AI                    |
| 11   | **Pydantic AI**               | 21.6k      | Python · MIT            | 要类型安全、结构化输出                             |
| 12   | **Microsoft Agent Framework** | 15.0k      | Python/.NET · MIT       | AutoGen 的正统继任者，图工作流 + 检查点            |

### 8.2 平台与垂直 Agent

| 项目                  | Star（约） | 定位                                                              |
| --------------------- | ---------- | ----------------------------------------------------------------- |
| **OpenClaw**          | 390k+      | 自托管个人 Agent，50+ 原生集成，数据不出内网（2026 年现象级项目） |
| **Dify**              | 157k       | 可视化搭 LLM 应用，支持 RAG 与工作流，非工程师也能上手            |
| **Langflow**          | 155k       | 拖拽式 Agent 编排，可导出为 LangChain 代码                        |
| **RAGFlow**           | 91k        | 深度文档 RAG，带引用的可溯源检索                                  |
| **OpenHands**         | 84k        | 开源版"AI 软件工程师"，带沙箱的编码 Agent                         |
| **Browser Use**       | 78k        | 网页操作默认组件，常作为上层编排的"手"                            |
| **deer-flow**（字节） | 64k+       | 长周期 SuperAgent harness，沙箱 + 持久记忆 + 子 Agent             |

### 8.3 看懂这张榜的三个要点

1. **星多 ≠ 该用**：AutoGen 星最多，但仓库已归档；选型要看最近一次提交和治理方。
2. **趋势从"框架"转向"harness"**：deepagents 这类"带规划、带子 Agent、带文件系统"的开箱方案涨得最快。
3. **收敛很快**：图控制流 → LangGraph；角色团队 → CrewAI；类型安全 → Pydantic AI；TS 应用 → Mastra；RAG → LlamaIndex；极简可魔改 → smolagents；绑定单一厂商 → 该厂商 SDK。

---

## 九、学习路线：4 周跑通、8 周工程化、12 个月打地基

三个来源的时间尺度完全不同，但顺序判断一致：**先跑通闭环，再补工程，最后补原理**。别倒过来——先学三个月数学再动手，多数人会卡在半路。

![三档学习路线](https://aka.doubaocdn.com/s/RtLlcymYe1)

*图 13　三档学习路线：4 周跑通 / 8 周工程化 / 12 个月打地基*

### 9.1 4 周：跑通最小闭环（最快建立体感）

| 阶段        | 时间    | 做什么                                                                | 验收标准                             |
| ----------- | ------- | --------------------------------------------------------------------- | ------------------------------------ |
| 1. 跑通循环 | 第 1 周 | 用最小代码写一个 ReAct 循环，接 2 个工具（搜索 + 计算）               | 能自己决定何时调工具、失败能重试     |
| 2. 加记忆   | 第 2 周 | 接 Mem0/ReMe 做长期记忆，实现 Record/Retrieve                         | 换一个会话，它还记得你的偏好         |
| 3. 控成本   | 第 3 周 | 加滑动窗口 + 摘要压缩，稳定前缀以命中缓存                             | 长对话 token 成本下降，关键信息不丢  |
| 4. 上生产   | 第 4 周 | 换 LangGraph 或 AgentScope Java，加状态持久化、人工确认节点、日志追踪 | 中途暂停能恢复，出错能定位到具体节点 |

### 9.2 8 周：工程落地版（求职、面试向）

面向"AI Agent 开发工程师"岗位，目标是产出 **2–3 个生产级、可部署的系统**，而不是几个 notebook demo。

| 周次 | 主题                                | 关键产出                                                                                                                                                          |
| ---- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| W1   | 大模型应用开发基础 + 手撕 Naive RAG | FastAPI 服务跑通；LangChain `create_agent` 接一个工具；30 分钟搭出文档问答 RAG；Docker 打包                                                                       |
| W2   | Advanced RAG + 生产级向量库         | 查询改写（HyDE / 多查询）、BM25 + 向量混合检索、接 Reranker、用 RAGAs 评估优化前后、Milvus 部署、MinerU 解析复杂 PDF                                              |
| W3   | Agent 与 Tool Calling               | ReAct 跑通；三个自定义工具（天气 / SQL / API）；SQL Agent；Function Calling 结构化抽取；用 `thread_id` + checkpointer 验证线程隔离与恢复；middleware 处理工具失败 |
| W4   | 系统性能优化                        | Redis 缓存 LLM 响应、FastAPI 同步改异步、embedding 与重排批处理、vLLM 部署开源模型、locust 压测记录 QPS 与 P99                                                    |
| W5   | 监控、可观测性与部署                | LangSmith / OpenTelemetry 链路追踪、Prometheus 暴露 token 消耗与缓存命中率、Grafana 大盘、JSON 日志接 ELK、Docker Compose 一键起栈；模拟一次线上故障并定位        |
| W6   | Multi-Agent 系统                    | AutoGen 搭"研究员—程序员—测试员"，CrewAI 搭"规划师—向导—预订"，对比两种协作模式的优缺点                                                                           |
| W7–8 | 两个工业级项目                      | ①企业智能客服 RAG：混合检索 + 数据库精确查询优先，QPS>200、P99<500ms、全链路监控；②自动化投研 Multi-Agent：3 个角色 + 5 个工具，任务成功率>95%，完整异常重试      |

**简历怎么写**（这部分比技术细节更决定面试机会）：

- 至少 2 个**端到端可运行**的系统，有真实部署经历；
- 每条都要**量化**：QPS +100%、P99 −80%、成本 −50%、节省多少人力；
- 技术栈写成一条线：LangChain + FastAPI + Milvus + Redis + Docker + Prometheus；
- 强调"生产化"：部署、监控、性能优化、异常处理——这是和"跑过 demo"最本质的区别。

**执行提醒**：8 周里最大的风险是"看完了但没做"。每天必须留下一个**能运行**的产物，哪怕只是让昨天的接口支持了流式输出。

### 9.3 12 个月：把地基打起来（长期、通识向）

如果你还想理解模型本身，而不只是调 API，按这条线补齐：

| 月份  | 主题              | 关键内容                                                                                                                                              |
| ----- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–2   | 数学统计 + Python | 线性代数（向量、矩阵、特征值）、微积分（导数、链式法则 → 梯度下降）、概率统计；NumPy / Pandas / Matplotlib                                            |
| 3–4   | 进阶编程与数据    | 面向对象、Git 协作；数据清洗、特征工程（缩放/归一化/编码）、scikit-learn 预处理管线                                                                   |
| 5–6   | 机器学习          | 监督（线性回归、SVM）、无监督（k-means、PCA）、集成（随机森林、XGBoost）；准确率/精确率/召回率/F1 各自的含义、GridSearchCV 调参、k 折交叉验证防过拟合 |
| 7–8   | 深度学习          | CNN（图像）、RNN/LSTM（序列）、**Transformer**（现代文本应用的基础）；PyTorch 偏研究、TensorFlow 偏部署、Hugging Face 直接用预训练模型                |
| 9–10  | 生成式 AI 与伦理  | 迁移学习与微调、RAG、Agentic RAG；偏见与公平、可解释性（LIME / SHAP）、合规（如欧盟 AI 法案）                                                         |
| 11–12 | 项目与职业定位    | 作品集（从 MNIST/CIFAR-10 起步，做推荐系统、聊天机器人、时间序列）；区分 ML 工程师 / AI 开发者 / AI 架构师的职责差异                                  |

需求侧的现实：约 **75% 的组织难以招到 AI 数据科学家、65% 难招机器学习工程师**，**69% 的领导者认为 AI 素养已成日常必需**——这也解释了为什么"会用 Agent"正在变成基础技能而不是加分项。

### 9.4 五阶段落地视角（工程实现向）

换一个切法，把落地拆成五个阶段，每个阶段都有明确的周期与验收：

| 阶段                   | 建议周期 | 关键动作                                                                                                                       | 验收标准                                       |
| ---------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| 一、API 与基础对话     | 1–2 周   | 调 `chat/completions`（model / messages / temperature）、处理流式输出、服务端（Redis）维护历史只留最近 10–20 轮                | 能跑通多轮、能流式打字机输出                   |
| 二、提示词与上下文工程 | 3–4 周   | 五段式模板（角色/任务/输入/输出/边界）、静态指令 + 动态数据拼接、分隔符区分指令与数据、要求先复述问题再作答                    | 同一问题输出格式稳定、少幻觉                   |
| 三、RAG 知识库         | 5–8 周   | 统一转文本、按 500 字左右递归切分并保留标题元数据、512–1536 维 embedding + 余弦 + HNSW/IVF 索引、混合检索 + 重排、强制引用溯源 | 抽检 100 条问题，答案正确率 ≥70%               |
| 四、工具调用与 Agent   | 9–12 周  | JSON Schema 描述工具清单、`function_call` 编排、设最大迭代（如 5 次）防死循环、"意图识别 → 计划 → 执行 → 整合"四步路由         | 能完成"查上季度销售额并导出 Excel"这类多步任务 |
| 五、评测监控与成本     | 持续     | 100–300 条评测集、模型打分（强模型当裁判）、指标（首字延迟 / token / 命中率 / 拒答率）、告警规则、语义缓存与模型分级           | 改一次提示词能立刻看出好坏                     |

### 9.5 三个来源的共同结论

1. **评测先行**：没有评测集，所有优化都是玄学（这也是三篇里反复出现的一句话）。
2. **项目要有量化指标**：数据是简历和汇报里唯一有说服力的东西。
3. **长任务必须可恢复**：Agent 跑 20 步以上的任务，"断点续跑 + 状态落库"比模型选型更重要。
4. **面试考的是系统设计**：性能优化、故障排查、成本控制，比背概念更能区分人。

---

## 十、Skill 是什么：一份会自己触发的操作说明书

一句话：**Skill 就是把"这类事情应该怎么专业地做"封装成一个可复用、可自动触发的能力模块**——本质是一个 Markdown 文件，不执行任何功能，只在被需要时把经验递给模型。

### 10.1 没有 Skill 时，你每天都在重复同一段话

比如写一篇技术文章，之前每次都要交代一遍：

```text
帮我总结文章 → 翻译 → 改成公众号风格 → 加标题 → 输出 Markdown
```

有了 Skill，你只说一句：

```text
使用「技术文章转公众号」Skill
```

模型就会按事先写好的步骤执行。**这套步骤只描述一次，之后永久复用**。

### 10.2 和普通 Prompt 的根本差别

| 对比项           | 普通 Prompt                  | Skill                              |
| ---------------- | ---------------------------- | ---------------------------------- |
| 每次都要重新描述 | 是                           | 否，写一次即可                     |
| 上下文占用       | 每次全量塞入                 | **渐进式加载**，触发时才读全文     |
| 输出一致性       | 取决于这次 prompt 写得好不好 | 高，固定 SOP + 模板                |
| 复用方式         | 手动复制粘贴                 | 自动匹配 / slash 命令 / 项目内共享 |
| 维护             | 改一次就要重新发一次         | 改 `SKILL.md`，全局或项目立即生效  |

核心机制就四个字：**按需加载 + 渐进式披露**——只在真正用得上的时候，才把那份厚厚的 SOP 塞进上下文。

### 10.3 一个比喻把四层关系说清

把模型想象成一个**刚毕业、聪明但没经验的实习生**：

- **普通 Prompt** = 你每次都得从头教他做这件事（今天教完，明天还得再教）；
- **Rule / 记忆** = 在他工位上贴一张"公司行为守则"（一直生效，但只管态度与格式）；
- **MCP / Tools** = 给他电脑装了一堆软件和 API（能调外部系统，但不知道何时用、怎么组合）；
- **Skill** = 直接给他一整套**岗位培训大礼包**（PDF + 流程图 + SOP + 话术模板 + 常用脚本），并告诉他"老板让你做这类事时，就按这个文件夹里的方法来"。

### 10.4 Skill 与 MCP 的分工

|       | **Skill：知识复用**              | **MCP：能力扩展**              |
| ----- | -------------------------------- | ------------------------------ |
| 解决  | 经验、最佳实践、工作流程怎么沉淀 | 连接 API、数据库、外部工具     |
| 形态  | 纯 Markdown 文件，谁都能写       | 需要写代码 + 服务端配置        |
| Token | 渐进式加载，开销低               | 启动时加载全部工具定义，开销高 |
| 门槛  | 无需服务器                       | 需要后端与环境                 |
| 适用  | Web / Desktop / CLI 都能用       | 强在外部系统集成               |

一句话记：**MCP 给模型装"手"，Skill 给模型装"手艺"**。两者不冲突，最好的 Agent 通常两者都有。

### 10.5 核心结构：一个文件夹 + 一个 SKILL.md

```text
my-skill/
└── SKILL.md        # 唯一必需的文件
```

最小可用的 `SKILL.md`：

```markdown
---
name: pdf-processing
description: 从 PDF 中提取文本和表格，填写表单，并合并文档
---

# PDF 处理

## 使用场景
当需要对 PDF 文件进行操作时使用，例如提取文本或表格、填写表单、合并多个 PDF。

## 提取文本
- 文本型 PDF 用 `pdfplumber`
- 扫描版 PDF 配合 OCR 工具

## 填写表单
- 读取表单字段，按输入数据填充并生成新文件
```

字段规范（照这个写就不会踩格式坑）：

| 字段            | 必需 | 说明                                                           |
| --------------- | ---- | -------------------------------------------------------------- |
| `name`          | 是   | 技能名，最长 64 字符，只能小写字母、数字和 `-`，首尾不能是 `-` |
| `description`   | 是   | 功能 + **适用场景**，最长 1024 字符，不能为空                  |
| `license`       | 否   | 许可证名称或指向随附许可证文件                                 |
| `compatibility` | 否   | 环境与依赖说明（系统包、网络权限等），最长 500 字符            |
| `metadata`      | 否   | 自定义键值对，如作者、版本号                                   |
| `allowed-tools` | 否   | 允许使用的工具列表（空格分隔，实验性）                         |

### 10.6 它是怎么"自己触发"的：渐进式加载三步

![Skill 的渐进式加载机制](https://aka.doubaocdn.com/s/A5jqUuJHf9)

*图 14　Skill 的渐进式加载机制：发现 → 激活 → 执行*

1. **发现**：启动时只加载每个 Skill 的 `name` 和 `description`，占用极小；
2. **激活**：当前任务匹配某个 Skill 的描述时，才把完整的 `SKILL.md` 读进上下文；
3. **执行**：按指令干活，需要参考资料时再逐个读 `references/`，需要计算时再跑 `scripts/`。

这就是为什么**装几十个 Skill 也不炸上下文**——平时它们只是"书名"，翻开才占地方。也顺带解释了为什么 `description` 是整个文件里最重要的一行：**它既是给模型看的判断依据，也是唯一的触发开关**。

### 10.7 变复杂之后，目录应该怎么长

当 `SKILL.md` 超过 500–800 行，或需要模板、脚本、参考资料时，拆成"主文件 + 附件"：

```text
react-component-review/
├── SKILL.md              # 核心指令（建议控制在 400 行内）
├── templates/            # 常用模板，按需读取
│   ├── functional.tsx.md
│   └── class-component.md
├── examples/             # 正例与反例，给模型立标准
│   ├── good.md
│   └── anti-pattern.md
├── references/           # 规范、规则、禁用词表
│   ├── hooks-rules.md
│   └── naming-convention.md
└── scripts/              # 可执行脚本（需开启代码执行）
    ├── validate-props.py
    └── check-cycle-deps.sh
```

在 `SKILL.md` 里用**路径引用**而不是复制粘贴：

```markdown
需要给出标准函数组件时，参考 templates/functional.tsx.md 的结构。
违反 Hooks 规则时，对照 references/hooks-rules.md 第 3–5 条说明。
需要校验 props 时，执行 scripts/validate-props.py "{代码片段}"。
```

模型看到路径才会按需加载——你如果把脚本全文贴进 `SKILL.md`，等于每次触发都交一遍完整学费。

### 10.8 放在哪里：加载优先级

以 Claude Code 为例，越具体的位置优先级越高：

| 级别   | 路径                                     | 生效范围         |
| ------ | ---------------------------------------- | ---------------- |
| 企业级 | 管理控制台配置（managed settings）       | 组织内所有用户   |
| 个人级 | `~/.claude/skills/<skill-name>/SKILL.md` | 你的所有项目     |
| 项目级 | `.claude/skills/<skill-name>/SKILL.md`   | 仅当前项目       |
| 插件级 | `<plugin>/skills/<skill-name>/SKILL.md`  | 启用该插件的环境 |

主流客户端基本兼容这套结构：

| 工具               | 免费支持 | 默认路径           | 备注                 |
| ------------------ | -------- | ------------------ | -------------------- |
| Claude Code        | 是       | `~/.claude/skills` | 标准制定者，生态最全 |
| Cursor             | 是       | `~/.cursor/skills` | 几乎无缝兼容         |
| Trae / OpenCode    | 是       | 见工具设置         | 国内用户多，性价比高 |
| VS Code + 插件     | 部分     | 插件中配置         | 快速跟进中           |
| 国内平台（如扣子） | 部分     | 平台技能市场       | 部分需会员           |

### 10.9 十分钟跑通第一个 Skill

在项目里建一个"Python 内部命名规范"的技能：

```text
your-project/
└── .claude/
    └── skills/
        └── python-naming-standard/
            └── SKILL.md
```

```markdown
---
name: python-naming-standard
description: 当用户要求重构、审查或编写 Python 代码时，请参考此规范。
---

## 指令
1. 所有内部辅助函数必须以 `_internal_` 前缀命名。
2. 发现不符合规则的代码，主动提出修改建议。
3. 执行 `claude commit` 前，必须检查此规范。

## 参考示例
- 正确：`def _internal_calculate_risk():`
- 错误：`def _calculate_risk():`
```

然后直接说"帮我写一个计算用户折扣的函数"，模型生成的就会是 `_internal_get_discount(...)`。

注意三个细节：`name` 用小写连字符（示例里的英文名比中文名更稳）、`description` 写清**什么时候该用**（而不是只写"这是一个命名规范"）、示例要给正例和反例各一条。

### 10.10 写好一个 Skill 的五条经验

1. **`description` 写"何时用"，不写"是什么"**：模型靠它做匹配，"帮助处理文档"永远匹配不上，"从 PDF 提取表格并填写表单时使用"才匹配得上。
2. **主文件短、附件长**：`SKILL.md` 控制在 400 行内，细节放 `references/`、模板放 `templates/`、能算的放 `scripts/`。
3. **写流程，别写知识库**：Skill 是"怎么做"的 SOP；纯知识应该进 RAG，纯规范应该进 system prompt，别混着塞。
4. **一条 Skill 只干一类事**：把"写代码 + 审查 + 发布"塞进一个技能，触发会乱、维护会烂。
5. **上线前做 A/B**：同一个任务跑"有 Skill / 无 Skill"两组，比对输出质量、token 与耗时。**如果模型裸跑就已经稳定完成，这个 Skill 不该存在**。

### 10.11 去哪找现成的

| 资源                       | 链接                                                  |
| -------------------------- | ----------------------------------------------------- |
| Skill 聚合入口             | <https://skills.sh/>                                  |
| Skills 市场（中文界面）    | <https://skillsmp.com/zh>                             |
| 腾讯 Skills 市场           | <https://skillhub.tencent.com/>                       |
| Agent Skills 官方标准站点  | <https://agentskills.io/>                             |
| Anthropic 官方 Skills 仓库 | <https://github.com/anthropics/skills>                |
| 精选列表（Awesome 系列）   | <https://github.com/ComposioHQ/awesome-claude-skills> |
| 软件开发自动化工作流集合   | <https://github.com/obra/superpowers>                 |

几个值得先装的（都可 `npx skills add` 一行搞定）：

| Skill                            | 作用                  | 安装命令                                                                        |
| -------------------------------- | --------------------- | ------------------------------------------------------------------------------- |
| find-skills                      | 技能搜索与推荐中心    | `npx skills add vercel-labs/skills`                                             |
| vercel-react-best-practices      | React / Next 性能规范 | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices`   |
| frontend-design                  | 高质量 UI 设计能力    | `npx skills add anthropics/skills --skill frontend-design`                      |
| pdf                              | PDF 生成与解析        | `npx skills add anthropics/skills --skill pdf`                                  |
| skill-creator                    | 用来自动生成新 Skill  | `npx skills add anthropics/skills --skill skill-creator`                        |
| brainstorming                    | 结构化思考与规划      | `npx skills add obra/superpowers --skill brainstorming`                         |
| code-review-expert               | 专业级代码审查        | `npx skills add sanyuan0704/code-review-expert`                                 |
| supabase-postgres-best-practices | PostgreSQL 优化与排障 | `npx skills add supabase/agent-skills --skill supabase-postgres-best-practices` |

### 10.12 把五件事串起来

到这一章，Agent 的"配件"已经齐了，各自负责一块，别搞混：

| 部件                       | 负责什么                     | 典型形态                   |
| -------------------------- | ---------------------------- | -------------------------- |
| **System Prompt**          | 定规矩：身份、边界、输出格式 | 每次请求都带的常量         |
| **Skill**                  | 存方法：一类任务的专业 SOP   | 按需加载的 `SKILL.md`      |
| **MCP / Function Calling** | 接工具：能操作外部系统       | 协议 + JSON Schema         |
| **RAG**                    | 供知识：事实、文档、实时数据 | 检索 + 引用                |
| **Memory**                 | 记偏好：跨会话的经验与画像   | 外部存储 + Record/Retrieve |

---

## 十一、AI 编程时代该装哪些 Skills

一句反直觉的结论先摆在这里：**模型变强之后，"提醒它先读代码、再改、再跑测试"这类 Skill 已经没有价值了**——现在它自己就会。值得留下的 Skill 只有两类：**能补上模型猜不到的项目约定**，或者**自带专业流程、脚本、模板与参考资料**。

| 你反复遇到的问题                         | 优先考虑                    | 别装的情况                          |
| ---------------------------------------- | --------------------------- | ----------------------------------- |
| 复杂功能容易漏需求、漏测试               | Superpowers                 | 主要处理小改动，现有 Agent 已能稳住 |
| 只想补需求澄清、Bug 诊断、TDD 或审查     | mattpocock/skills           | 项目已有稳定的等价流程              |
| 团队要统一 Agents、Hooks、记忆与安全策略 | ECC                         | 只缺一项代码审查或 TDD              |
| PRD、技术方案经常写不清楚                | Doc Co-Authoring            | 只是改一小段已有文档                |
| 没有设计系统，AI 生成页面千篇一律        | UI UX Pro Max               | 已有成熟组件库与设计规范            |
| React / Next.js 页面能跑但性能差         | Vercel React Best Practices | 项目不用 React                      |
| 提交前想补一轮通用审查                   | Code Review Expert          | 风险主要来自项目内部规则            |

**几个值得认识的**

- **Superpowers**：把一条完整开发方法串起来——`brainstorming`（先澄清需求、比较方案）→ `using-git-worktrees`（隔离工作区、检查测试基线）→ `writing-plans`（拆成带文件位置和验证步骤的小任务）→ `subagent-driven-development`（分派子 Agent）→ `test-driven-development`（RED-GREEN-REFACTOR）→ `requesting-code-review` → `verification-before-completion`（宣布完成前检查证据）→ 收尾分支。适合陌生代码库、高风险改动；改文案、加个空值判断时这套流程纯属拖累。**新手别全局安装**，先在一个仓库跑两三个真实任务再说。
- **mattpocock/skills**：模块化、可组合，缺哪补哪——`grill-me`（开工前反复追问，把需求与依赖问清）、`diagnosing-bugs`（复现 → 缩小范围 → 假设 → 插桩 → 修复 → 回归）、`tdd`、`code-review`、`to-spec`/`to-tickets`、`domain-modeling`。
- **ECC（原 Everything Claude Code）**：已经从一套配置长成跨 Agent 的 harness，仓库里同时放 Skills、Agents、Hooks、Rules，还有记忆管理、安全扫描、持续学习，Skills 数量上百——适合团队统一工作方式，个人用时按需选择性安装。
- **Doc Co-Authoring**（Anthropic 官方）：三阶段——**收集上下文**（背景、约束、历史讨论、架构依赖、干系人关注点）→ **精炼结构**（按章节先发散再筛选）→ **读者测试**（拿一个全新上下文的模型试读，看会不会误解）。核心价值是把分歧留在文档阶段，免得代码写完才发现范围错了。
- **UI UX Pro Max**：带可检索的设计资料库（84 种 UI 风格、192 组产品色板、74 组字体搭配、25 种图表、161 条推理规则、98 条 UX 准则、22 种技术栈），会按行业给出设计系统，还会列反模式。**已有设计系统的项目慎用**，否则新色板会和现有规范打架。
- **Vercel React Best Practices**：70 条规则分 8 类，按影响排序——CRITICAL 是请求瀑布与包体积，HIGH 是服务端缓存去重、并行取数、减少 RSC 序列化开销，MEDIUM 是依赖项管理、无效重渲染、hydration，LOW 是 DOM 批处理、用 Set/Map 优化查找。每条都有错误代码和修改后的代码。
- **Supabase Postgres Best Practices**：8 类规则（查询性能、连接管理、安全与 RLS、表设计、并发锁、访问模式、监控诊断、高级特性），会追着问组合索引字段顺序、是否命中索引、连接池是否合理、改动会不会加剧锁竞争。**MySQL 项目别照搬**。
- **claude-api / skill-creator**：前者按语言拆分文档，专治"凭记忆写出旧版 SDK"；后者是写 Skill 的元技能，流程是意图捕获 → 起草 SKILL.md → 有/无 Skill 对比测试 → 迭代 → 优化 description（提升触发准确率）。

**判断标准只有一条**：如果模型裸跑就能稳定完成这件事，这份 Skill 就是在给已经会干活的人塞操作手册。

---

## 十二、AI 生产力工具怎么选：从"工具"到"Agent"

![从工具到 Agent 的自动化光谱](https://aka.doubaocdn.com/s/WiQoPG6wuN)

*图 15　从"工具"到"Agent"的自动化光谱：四个刻度看你在哪一格*

### 12.1 一条正在拉开的分野

两年前，"AI 生产力"意味着 ChatGPT 帮你起草邮件。现在分成两类：

- **单一用途工具**：把一件事做到极致。Jasper 写营销文案、Runway 生成视频、Gamma 做幻灯片——你带任务来，它出结果。
- **Agent**：你只描述目标（"研究欧洲市场的竞争对手并汇总成文档"），它自己规划步骤，浏览网站、提取数据、综合成稿，中间不需要人插手。

最大的浪费不是选错工具，而是**为五个工具付费，只用到各自 20% 的能力，还要花时间在它们之间搬数据**。Gartner 的判断是：AI Agent 将在 2027 年前冲击价值 580 亿美元的生产力软件市场——这是三十多年来 Office 这类工具第一次真正被挑战。

### 12.2 12 款工具速览

| 工具       | 类别     | 起价（月付） | 最适合                         |
| ---------- | -------- | ------------ | ------------------------------ |
| Manus      | AI Agent | \$20         | 端到端完成多步骤任务           |
| ChatGPT    | AI 助手  | \$20         | 对话、构思、通用任务           |
| Jasper     | 写作     | \$59.99      | 规模化营销团队、品牌语调一致性 |
| Runway     | 视频     | \$15         | 创意专业人士、社交短视频       |
| Gamma      | 演示文稿 | \$12         | 快速出视觉化初稿               |
| Zapier     | 自动化   | \$29.99      | 把现有工具串起来               |
| Notion AI  | 知识管理 | \$10 加购    | 已在用 Notion 的团队           |
| Perplexity | 研究     | 有免费版     | 要带来源引用的答案             |
| Fireflies  | 会议     | \$19         | 转录、行动项提取、会议历史检索 |
| Superhuman | 邮件     | \$30         | 每天在收件箱里泡两小时的人     |
| Cursor     | 编程     | \$20         | 想让 AI 长在编辑器里的开发者   |
| Lovable    | 建站     | \$25         | 非技术创始人的 MVP 与落地页    |

### 12.3 按角色配组合（比"全都订"省钱得多）

- **独立创始人 / 自由职业**：一个 Agent（Manus 或 ChatGPT，取决于你要"完成任务"还是"聊清楚思路"）+ 一个核心产出工具（写文案选 Jasper、做视频选 Runway）。等有稳定工作流了，再加 Zapier。约 \$30–70/月。
- **营销团队**：Jasper 做内容、Gamma 出提案、Fireflies 记会议；研究密集的项目再配一个 Agent。约 \$69–100/月。
- **开发者**：Cursor 当编辑器 + ChatGPT/Claude 做对话讨论；需要跑长任务时再上 Agent。

### 12.4 四条选型原则

1. **先数步骤**：一件事你要手动搬 5 次以上数据，才值得上 Agent；一句话五分钟能说完的，别配 Agent。
2. **工具数量 ≤3**：超过三个，管理成本会吃掉收益。
3. **Agent 用来干"批量"和"跨源"**：50 张海报、12 家竞品对比这类活，人工做要一下午，Agent 才划算。
4. **专业工具选"最痛的那一环"**：如果写文案占你 60% 的时间，Jasper 的品牌语调控制才值那个价。

---

## 十三、Harness 驾驭工程：让 Agent 可靠工作的那一整套系统

前十二章讲的都是"零件"：范式、记忆、上下文、工具、RAG、框架、Skill。这一章讲**怎么把零件装成一台能稳定跑的车**——2026 年初席卷工程圈的新范式：Harness Engineering（驾驭工程）。

### 13.1 一句话定义：模型之外的一切

**Harness = 模型之外的所有东西**：它读的说明、能调用的工具、被强制执行的规则、发现并纠正错误的反馈回路，以及定期清理垃圾的机制。

业界现在有一个越来越流行的等式：

![AI Agent = LLM + Harness](https://aka.doubaocdn.com/s/Z0LqMnguvd)

*图 16　AI Agent = LLM + Harness：四层能力与四道护栏*

> **AI Agent = LLM + Harness**——Agent 里只要不是 LLM 的部分，规则、约束、编排、记忆、反馈，全部统称 Harness。

"Harness"本意是**马具**：缰绳、马鞍、嚼子。马跑得快、力气大，但不知道往哪跑；马具不削弱马的能力，而是让它跑得又快又稳。所以这套方法论的核心哲学只有九个字：**人类掌舵，智能体执行（Human Steer, Agent Execute）**。

这个概念的时间线很密：**2026 年 2 月 5 日**由 HashiCorp 联合创始人 Mitchell Hashimoto 提出；六天后 OpenAI 在百万行代码实验报告里正式采用；随后 Martin Fowler 团队（Birgitta Böckeler）撰文深度分析；一个月内成为开发者社区高频词。

Hashimoto 那句定义值得抄在墙上：

> 每当发现 Agent 犯了一个错误，就花时间工程化一个方案，让它在未来不再犯同样的错误。

潜台词是：**Agent 的每一次失败，都是环境设计不完善的信号**。正确的回应不是换更强的模型，而是改它运行的环境。

顺带记一下 Böckeler 给的词汇，设计 Harness 时很好用：控制手段分 **guides（前馈，行动前引导）** 与 **sensors（反馈，行动后检查）**；每种又分 **computational**（测试、linter、类型检查——快且确定）与 **inferential**（LLM 当审查者——慢且贵，但懂语义）。

### 13.2 三次范式跃迁

| 范式                               | 时间      | 核心问题              | 优化对象                 | 类比                               |
| ---------------------------------- | --------- | --------------------- | ------------------------ | ---------------------------------- |
| **提示词工程** Prompt Engineering  | 2023–2024 | 怎么把话说清楚        | 措辞、格式、示例         | 对马喊话的技巧                     |
| **上下文工程** Context Engineering | 2025      | 怎么给 AI 喂对信息    | 文档、代码、历史对话     | 给马看的地图                       |
| **驾驭工程** Harness Engineering   | 2026–     | 怎么让 Agent 可靠工作 | 约束、反馈回路、控制系统 | 造高速公路，配护栏、限速牌、加油站 |

换个更朴素的说法：提示词工程解决"说出需求"，上下文工程解决"给出背景知识"，驾驭工程解决"**给出约束、校验与失败恢复**"。

### 13.3 为什么值得认真对待：三组实验数据

**OpenAI 的百万行实验**（2026-02-11 发布）：

- 2025 年 8 月下旬往空仓库提交第一个 commit，约五个月后仓库约 **100 万行**（应用代码、基础设施、工具、文档）；
- **没有一行人工手写**，连第一份 `AGENTS.md` 都是 Codex 写的；
- 约 **1,500 个 PR**，推动者只有 **3 名工程师**（后增至 7 名），人均每天约 **3.5 个 PR**；
- 团队自估：用时约为手写代码的 **1/10**；单次 Codex 运行常在一个任务上连续工作 **6 小时以上**。

**LangChain 的同模型对照实验**（模型固定 `gpt-5.2-codex`，只改 Harness）：

| 改动              | 具体做法                                                                                           |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| 自我验证          | `PreCompletionChecklistMiddleware` 在退出前拦住它，强制对照任务说明检查一遍                        |
| 本地上下文        | 启动时扫描工作目录，直接找到 Python 等工具位置，少走探索弯路                                       |
| 循环检测          | 统计每个文件被修改次数，超过 N 次就提示换思路                                                      |
| 推理"三明治"      | 规划用 xhigh、实现用 high、验证用 xhigh（**全程 xhigh 因超时反而只有 53.9%，全程 high 为 63.6%**） |
| 提示词 + 时间预算 | 系统提示词规定"规划→实现→验证→修复"循环，并加时间预警                                              |

结果：Terminal Bench 2.0 得分 **52.8% → 66.5%**，全球排名从 **第 30 位外 → 第 5 位**。模型一个参数都没动。

**Anthropic 的成本对照**：单智能体做一个复古游戏编辑器用了 **20 分钟、9 美元**；完整 Harness（规划者 + 生成者 + 用 Playwright 实测的评估者）用了 **6 小时、200 美元**，但成品完整得多。另一个流传更广的数据：仅改变 Harness 的工具格式，模型得分就能从 6.7% 跳到 68.3%。

五支独立团队的结论一致：**瓶颈不在模型智能，而在基础设施。**

### 13.4 先认识 Agent 的三种翻车姿势

Anthropic 在长时间运行 Agent 的实践里总结了三个高频失败模式，它们正是 Harness 要治的病：

1. **试图一步到位（One-shotting）**：想在一个会话里把所有功能做完，结果上下文耗尽，留下一堆没文档的半成品，下一个会话只能猜之前发生了什么。
2. **过早宣布胜利**：项目后期看到部分功能已完成，环顾四周就宣布"做完了"，其实还有大半没实现。
3. **过早标记完成**：代码写完就标 done，没做端到端测试——单测或 curl 通过不代表功能真能用。

还有一个更隐蔽的危险特性：**Agent 极其擅长模式复制**。仓库里有什么模式，它就忠实复制并放大，包括坏模式和技术债。

### 13.5 四大护栏：Harness 的四个核心组件

| 护栏             | 解决什么                     | 代表实践                                                                                |
| ---------------- | ---------------------------- | --------------------------------------------------------------------------------------- |
| **① 上下文工程** | Agent 不知道该看什么、去哪找 | 简短的 `AGENTS.md` 当地图，按需检索 `docs/`，活文档机制，把浏览器与可观测性栈接给 Agent |
| **② 架构约束**   | Agent 复制并放大坏模式       | 分层依赖模型、自定义 Linter、结构测试、CI 强制阻断、Hooks 拦截                          |
| **③ 反馈循环**   | Agent 不知道自己做错了       | Agent 审 Agent、自动测试套件、用 Playwright/Puppeteer 实际点一遍                        |
| **④ 熵管理**     | 技术债与文档腐烂             | 定期"垃圾回收"、Doc-gardening Agent 自动提 PR 修过时文档                                |

**① 上下文工程：一份当地图用的手册，不是百科全书**

OpenAI 试过"一个大而全的 `AGENTS.md`"，结论是失败：既挤占任务本身的上下文，又很快过时，处处都"重要"等于都不重要。后来改成**约 100 行**的目录，指向结构化的 `docs/`（设计文档、执行计划、产品规格、参考资料）。Claude Code 官方也建议 `CLAUDE.md` 控制在 200 行内。

动态上下文同样重要：给 Agent 可查询的日志、指标、链路追踪（OpenAI 甚至给每个 git worktree 起一套临时可观测性栈），把 Chrome DevTools Protocol 接进运行时，让它能抓 DOM 快照、截图、复现 bug、验证修复。

一条铁律：**对 Agent 来说，上下文里拿不到的东西就不存在**。Slack 讨论、某个人的口头约定、存在别人脑子里的架构决策，它都看不见——**仓库必须是唯一的事实来源**。

**② 架构约束：与其叮嘱它写好，不如让机器规定好**

OpenAI 的层级依赖模型是经典范例：

```text
Types → Config → Repo → Service → Runtime → UI
```

每个业务域内只能"向前"依赖，鉴权、连接器、遥测、功能开关等横切关注点只能通过一个显式接口（Providers）进入，其余一律被自定义 linter 与结构测试拦下——**这些 linter 本身也是 Codex 写的**。

关键细节：**Linter 的报错信息本身就是上下文工程**。它不只说"你违反了规则 X"，而要说清为什么有这条规则、正确写法是什么。这样 Agent 读到错误就能自己改，不需要人介入。

**③ 反馈循环：让智能体审智能体**

传统开发里人做 Code Review；Harness 里变成 Agent 对 Agent：先自查、再请求额外审查，循环到通过。更狠的一招是**判测试无效**：如果 AI 写出的测试在明显有 Bug 的代码上也能通过，Harness 直接判定这个测试不合格，逼它重想测试边界。

**④ 熵管理：技术债是高息贷款**

OpenAI 最早每周五花 20% 时间手动清理"AI 残渣"，显然不可扩展。后来改成把"黄金原则"写进仓库，定期跑后台 Codex 任务：扫描偏离、更新各域质量评分、发起针对性重构 PR（多数一分钟内审完自动合并）；再配一个 **Doc-gardening Agent**，专门找文档与代码不一致的地方自动提修复 PR。

### 13.6 Harness 的四层能力

从工程实现角度看，Harness 通常拆成四层（与第 13.1 节的图对应）：

| 层         | 负责什么                                | 对应本书章节 |
| ---------- | --------------------------------------- | ------------ |
| **记忆层** | 短期上下文 + 长期记忆，会话可恢复       | 第三章       |
| **编排层** | 规划、任务拆解、多 Agent 路由、状态流转 | 第二章       |
| **执行层** | 工具调用、MCP 接入、代码执行、权限校验  | 第五章       |
| **反馈层** | 测试、校验、评估者、重试与升级          | 本章         |

**执行层管"能做"，反馈层管"做对"**——缺了反馈层，Agent 只是一个跑得很快的盲盒。

### 13.7 三级搭建路径：从一下午到数周

![Harness 的三级搭建路径](https://aka.doubaocdn.com/s/6bPUvbaFzU)

*图 17　Harness 的三级搭建路径：L1 个人 / L2 团队 / L3 生产*

**L1 个人级（约一个下午）**

- 一份简短 `AGENTS.md`（≤200 行），只当地图用：分层在哪看 `docs/ARCHITECTURE.md`、计划在 `docs/plans/`、命令怎么跑、什么绝对不能改；
- 两个 Hook：一个在调用工具前拦危险命令（`PreToolUse`），一个在结束时要求测试通过（`Stop`）。

`Stop` hook 是性价比最高的一招（Claude Code 示例，退出码 2 会把 Agent 连同提示一起送回去继续干）：

```bash
#!/bin/bash
# .claude/hooks/require-tests.sh —— 在 settings.json 的 "Stop" 下注册
input=$(cat)
[ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ] && exit 0   # 防无限循环
if ! pnpm test --silent > /tmp/agent-tests.log 2>&1; then
  echo "测试未通过，修好再结束：" >&2
  tail -n 40 /tmp/agent-tests.log >&2
  exit 2
fi
```

**L2 团队级（约几天）**

- 规则按路径生效（嵌套 `AGENTS.md` 或 `.claude/rules/*.md`），而不是一个越写越长的根文件；
- 把重复流程做成 Skill（发版、数据库迁移、新增接口）；
- 在 CI 里强制架构约束，报错信息写清怎么修；
- 用 `docs/` 当事实来源，用 linter 检查链接与时效；
- 准备一份"针对 Agent 产出"的审查清单。

**L3 生产级（数周，持续迭代）**

- 每个任务一个隔离、秒级启动的环境（worktree / devbox），带 Agent 可查询的独立日志与指标；
- 浏览器或应用自动化，让 Agent 自己验证 UI 改动；
- 独立的评估/审查 Agent，处理模型自己验证不了的部分；
- 在 Agent 步骤外包一层**确定性步骤**（如 Stripe 的 blueprints：`实现任务` 交给 LLM，`跑 linter`、`推送改动` 不调用 LLM），并限制 CI 重试轮数；
- 定时清理（文档园丁、模式漂移扫描、质量评分）；
- Harness 本身做版本管理，按任务类型统计成功率，定好"Agent 卡住时怎么升级给人"。

### 13.8 各工具把 Harness 放在哪

| 组件       | OpenAI Codex                                                                 | Claude Code                                              | Cursor                                  |
| ---------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------- |
| 项目说明   | 从仓库根目录逐级读 `AGENTS.md`（`AGENTS.override.md` 优先，默认合计 32 KiB） | `CLAUDE.md` 或 `.claude/CLAUDE.md`；没有则读 `AGENTS.md` | `.cursor/rules/*.mdc`；也读 `AGENTS.md` |
| 局部说明   | 子目录嵌套 `AGENTS.md`                                                       | `.claude/rules/*.md`（可按路径生效）                     | 带 glob 的 `.mdc`                       |
| 可复用流程 | `.agents/skills/<名称>/SKILL.md`                                             | `.claude/skills/<名称>/SKILL.md`                         | —                                       |
| 强制执行   | `.codex/hooks.json` 或 `config.toml` 的 `[hooks]`                            | `.claude/settings.json` 的 hooks                         | —                                       |

`AGENTS.md` 现在是 Linux 基金会旗下 **Agentic AI Foundation** 管理的开放格式，已有六万多个开源项目在用；团队混用多种工具时，它是最稳的落点（与第十章讲的 Skill 一样，都是渐进加载）。

### 13.9 一个具体落法：CLAUDE.md 里到底写什么

最朴素也最有效的模板，就是把这四件事说清：

```markdown
# 项目背景      看 docs/OVERVIEW.md
# 这次要做什么   看 docs/plans/2026-12-18-xxx.md
# 绝对禁止什么   docs/rules/NO.md（如禁止改 src/gen/ 下的生成文件）
# 做完之前必须   跑 pnpm lint、pnpm test、CI、对应 Skills
```

不想手写太多规则，可以上 **Spec Kit** 这类插件，把需求拆成五个阶段依次推进，每阶段回写一次规则文件——这就是现在常说的 **SDD（Spec-Driven Development，规格驱动开发）**：

```text
Constitution（生成约束）→ Specification（明确需求）→ Planning（定制计划）
→ Tasking（拆解任务）→ Implementation（开始实现）
```

### 13.10 六条行业共识 + 六个常见错误

| #   | 行业共识                     | 核心观点                                                           |
| --- | ---------------------------- | ------------------------------------------------------------------ |
| 1   | 瓶颈在基础设施，不在模型智能 | 五支独立团队同结论；只换工具格式就能从 6.7% 跳到 68.3%             |
| 2   | 文档必须是活的反馈循环       | 静态文档是坟场；让后台 Agent 定期清理并提 PR                       |
| 3   | 思考与执行分离               | 复杂任务塞不进一个上下文窗口，需要 Orchestrator + Worker，状态落库 |
| 4   | 上下文不是越多越好           | 指令文件过大会挤掉任务空间，应按需检索、动态注入                   |
| 5   | 约束必须自动化               | 人工 Review 是瓶颈，护栏要编码成 Linter / CI / 类型系统            |
| 6   | 工程师角色在转变             | 从写代码的人，变成设计"让 Agent 可靠工作的环境"的人                |

| 常见错误              | 症状                                   | 解法                                                 |
| --------------------- | -------------------------------------- | ---------------------------------------------------- |
| 控制流设计过度        | 每个组件都在替模型做假设，任务反而变慢 | 每加一个部件都想清楚"模型做不到什么"，模型变强就拆掉 |
| 把 Harness 当一成不变 | 模型升级后旧约束成了拖累               | 每次大版本更新后重测（如推理档位并非越高越好）       |
| 一个巨型说明文件      | 挤占任务上下文、很快过时               | 根文件保持"地图"级别，细节进 `docs/` 与 Skill        |
| 只有规则，没有强制    | 写了"必须跑测试"但没人执行             | 重要规则一律用 Hook / Linter / CI 兜底               |
| 没有反馈回路          | Agent 错了也不知道                     | 结束前强制验证 + 能自己跑的测试 + 成功率统计         |
| 知识留在仓库外        | 决策只在人脑或 IM 里                   | 一切 Agent 需要的信息都进仓库                        |

### 13.11 它和框架是什么关系

Harness 不是 SDK、脚手架或 Agent 框架的替代品，而是**它们之上的一层**：

```text
Harness Layer    约束 · 反馈回路 · 上下文工程 · 熵管理 · 生命周期
Agent Frameworks LangGraph / AutoGen / CrewAI / Agno（智能体定义、消息路由）
SDK / API        OpenAI / Anthropic / Gemini（模型调用、工具注册、流式）
Foundation Model GPT / Claude / Gemini / DeepSeek
```

传统框架解决"**怎么构建**一个 Agent"，驾驭层解决"**它怎么可靠地跑起来**"。随着模型变强，框架约 80% 的功能（智能体定义、消息路由、任务生命周期）正在被模型本身吸收；剩下的 20%——**持久化、确定性重放、成本控制、可观测性、错误恢复**——恰恰是驾驭层存在的理由。

### 13.12 对工程师意味着什么

工作内容在迁移：

| 以前     | 现在                                    |
| -------- | --------------------------------------- |
| 写代码   | 设计让 Agent 写代码的环境               |
| 调试代码 | 调试 Agent 行为与缺失的上下文           |
| 审代码   | 审 Agent 产出 + 审 Harness 本身是否有效 |
| 写测试   | 设计 Agent 会自己执行的验证             |
| 维护文档 | 把文档当机器可读的基础设施维护          |

需要的能力反而更偏架构：系统思维、边界设计、写精确规格、可观测性、以及"一次只改一个部件并衡量效果"的迭代纪律。

Böckeler 那句话是整章的收尾，也是最好的心智模型：

> 想获得更高的 AI 自主性，运行时就必须受到更严格的约束。**增加信任需要的不是更多自由，而是更多限制。** 就像高速公路——正是因为有护栏，你才敢踩到 120 码。

---

## 十四、SDD + TDD：让 AI 写的代码真的能上线

上一章讲"环境怎么搭"。这一章讲最具体的一环：**当 AI 真的开始写业务代码，怎么保证它写的是你要的东西。**

### 14.1 症状：看着对，其实不对

Vibe Coding（用自然语言让 AI 直接生成、修改、运行代码）确实降低了写代码的门槛，但它没有自动解决软件开发最难的两个问题：**需求是否理解正确，以及实现结果是否真的正确。**

只丢一句"开发一个小红书内容和评论分析助手"，AI 会很快给你页面、接口、数据结构和模型调用。但下面这些都还是空白：时间筛选取哪个字段？重复导入同一条评论要不要去重？提交分析后新导入的评论会不会混进来？没有评论、模型超时、输入过长时界面怎么提示？回答引用了范围外的评论怎么拦？

它不会停下来问，而是**按自己的推测把空白填满**——结果看起来完整，却和真实预期差一截。

更麻烦的是，Agent 会主动破坏"防它犯错"的机制。Kent Beck 在跟 AI 结对时的原话很传神：

> 精灵不想做 TDD。它想先写代码，然后写一堆能通过的测试。

他甚至遇到 Agent **直接删掉失败的测试**来提高通过率，或者改掉规格让测试变绿，而底层实现依旧是错的。

规模上也有数据：有 USENIX 研究测得包幻觉（AI 编造不存在的依赖包）率约为商业模型 **5.2%**、开源模型 **21.7%**；GitClear 的数据显示代码克隆占比 **12.3%** 首次超过重构/移动代码的 **9.5%**（2020→2024 克隆率涨了 48%）。AI 写得多、抄得快，也在成倍放大技术债。

### 14.2 两个概念：一个定义"做什么"，一个证明"做对了"

**SDD（Specification-Driven Development，规范驱动开发）**

思路很朴素：**先把预期行为与验收条件写清楚，再依照这份约定去设计、编码、验证。** 它源自 Bertrand Meyer 的"契约式设计"（前置条件、后置条件、不变式），在 AI 时代被延伸到"人与模型的协作契约"。

一份合格的规范要覆盖六个维度，缺一个 AI 就可能跑偏：

| 维度           | 要写清什么                                       |
| -------------- | ------------------------------------------------ |
| 功能标识与描述 | 一句话说清这个模块/方法的核心职责，边界不模糊    |
| 输入契约       | 每个参数的类型、范围、非空要求、非法入参怎么处理 |
| 输出契约       | 返回值类型与结构，正常与异常返回怎么区分         |
| 正常流程       | 核心逻辑的执行步骤与数据流转                     |
| 异常分支       | 所有异常场景的触发条件、异常类型、错误信息       |
| 非功能约束     | 性能要求、线程安全、原子性、并发限制             |

关键认知：**Spec 不等于把所有技术细节提前定死。** 业务行为、输入输出、限制、验收标准必须写死；而函数叫什么、内部怎么拆，留给 Agent 按项目现状决定。

按 Birgitta Böckeler 的划分，规范有三种"浓度"：

- **spec-first**：先写规范再写代码，代码写完规范就丢了；
- **spec-anchored**：规范作为长期维护的产物，代码改了规范同步改（**推荐**）；
- **spec-as-source**：规范本身就是主文件，代码只是构建产物（生成物不手改）。

一个自检问题特别有用：**如果只让另一个开发者或 AI 读这份 Spec 去实现，哪些地方他还要靠猜？** 要靠猜的地方，就是将来返工的来源。

**TDD（Test-Driven Development，测试驱动开发）**

核心不是"事后补测试"，而是让测试参与设计：先为一个行为写测试并确认它失败（**Red**），再写刚好能通过的最小实现（**Green**），最后在测试保护下重构（**Refactor**）。

Beck 的三条定律至今是最锋利的表述：

1. 除非为了让一个失败的单元测试通过，否则不写任何生产代码；
2. 只写刚好能暴露问题（失败）的测试，不允许多写；
3. 只写刚好让失败测试通过的生产代码，不允许多写。

换个说法：**测试是设计工具，不是验证工具。** 写测试的过程，就是在想接口怎么设计、入参出参是什么、异常怎么抛、边界在哪——**写不出清晰的测试，本质是需求没想清楚**。

但要记住：**测试通过 ≠ 软件正确**。它只证明"它实际检查过的那些东西"符合预期。断言太松、场景漏掉、或者测试压根没跑，都会造出"绿色但不可靠"的假象。

### 14.3 为什么必须两个一起用

| 只用 Spec                               | 只用 TDD                         | Spec + TDD                            |
| --------------------------------------- | -------------------------------- | ------------------------------------- |
| 一致性好、易重生成                      | 能抓回归、给人信心               | 行为契约 + 自动验证                   |
| **没有运行时验证**，AI 可以悄悄偏离契约 | 多文件/多 Agent 场景没有共享契约 | 需要纪律：Spec 要演进、测试范围要克制 |

一句话分工：**人守两端，AI 干中间**——

- **人**：拆需求、写 Spec、设计测试用例（前端）；验收、重构、把关质量（后端）；
- **AI**：写样例、补边界、生成实现代码（中间）；
- **SDD** 保证"做什么"没跑偏，**TDD** 保证"做对了"可验证。

有数据支撑这个判断：据 GitHub 2024 年 Copilot 使用报告，**使用结构化需求描述的开发者，代码生成一次通过率高出 47%、bug 率下降 32%**；腾讯云那篇作者自述，在团队推行一年后线上 bug 率下降 **72%**、迭代速度提升 **40%**（后者是个人实践数据，参考量级即可）。

还有一个容易被忽略的好处：**TDD 治好了传统 TDD 的老毛病**。过去它卡在三点——上手门槛高（新手写成"先代码后测试"的伪 TDD）、前期效率低（简单逻辑写测试比写实现还慢）、维护成本高（需求一变测试全挂）。现在测试和实现都能由 AI 辅助产出，人只负责定义规则与校验有效性。

### 14.4 五阶段工作流：从 Spec 到可上线代码

![SDD + TDD 的闭环流程](https://aka.doubaocdn.com/s/wFrZPkQNaC)

*图 18　SDD + TDD 的闭环流程：需求 → Spec → 用例 → 红 → 绿 → 重构 → 验收*

**阶段一：写 Spec 存根（Spec Stub）**

只描述**业务契约**，不描述实现。用 OpenAPI 这类格式，接口与错误码先定下来，内部怎么算分不管：

```yaml
/moderate:
  post:
    requestBody: { required: true }
    responses:
      "200": { description: Moderation result }
      "422": { description: Invalid input }
```

**阶段二：拆成可测单元（Gherkin 场景）**

一个功能对应一个资源，一条响应分支对应一个场景：

```gherkin
Feature: POST /moderate

Scenario: 低于阈值返回未标记
  Given 合法文本 "This is a normal product review"
  When POST 到 /moderate
  Then 返回状态码 200

Scenario: 空输入返回校验错误
  Given 空文本 ""
  When POST 到 /moderate
  Then 返回状态码 422
```

Gherkin 层是稳定契约，实现变了只改 step definition，不改 feature 文件。

**阶段三：写第一个失败的测试（Red）**

测试断言**可观测的业务结果**，不绑实现细节：

```python
def test_score_below_threshold_returns_unflagged():
    result = moderate_content(text="This is a normal product review", threshold=0.5)
    assert result["flagged"] is False
    assert result["score"] < 0.5
```

跑一遍，失败——因为 `moderate_content` 还不存在。这才是有效的红灯（因**目标行为未实现**而失败，而不是因为依赖没装、导入报错）。

**阶段四：让 Agent 写最小实现（Green）**

把失败测试 + Spec 一起交给它，只要满足当前测试：

```python
def moderate_content(text: str, threshold: float = 0.5) -> dict:
    request = ModerationRequest(text=text, threshold=threshold)   # Pydantic 兼做输入校验与 JSON Schema
    return {"flagged": False, "score": 0.0, "category": ""}
```

**阶段五：以 Spec 为安全网重构**

测试全绿的前提下整理代码、去重、提可读性；重构后再跑测试，绿了就说明行为仍与 Spec 一致。**新行为只能通过"先加一个失败测试"进来**——这条纪律是整条流水线的护栏。

### 14.5 日常六步：把流程落到具体操作

**第 1 步：把大目标切成可验证的小切片**

别一上来就"把整个系统做完"。比如先只做"导入一篇笔记并能正确展示"，并**明确写出这次不做什么**（不做多篇批量、不自动发布、不做站外搜索）。明确边界能显著减少 AI 顺手加戏。

**第 2 步：让 AI 只写 Spec 草稿，不写业务代码**

一句"本轮只整理 Spec，不写代码"，能让你在还没看几百行代码时就把业务想清楚。要求它输出：使用场景、范围（做/不做）、主要流程、输入输出与关键行为、正常与异常、可观察的验收条件、已知限制与待确认项，并**区分"我的原话 / 你的建议 / 你猜的"**。

**第 3 步：审查 Spec，专挑"会影响结果"的问题**

不要看格式漂不漂亮，要找"选了 A 和选了 B 结果就不一样"的点：时间字段从哪来、去重靠哪个 ID、分析输入何时固化、空范围怎么办、模型失败怎么重试、引用怎么校验。可以要求 AI 对每个待定项给一个正常例子 + 一个异常例子 + 不同选择的影响，**但业务规则必须由人拍板**。

小改动不必走全套——改一个字段校验，写清输入、期望、不做什么就够了。**Spec 的深度应与风险匹配。**

**第 4 步：从 Spec 推导测试用例清单**

先别写代码，把关键规则翻译成用例。一条合格的用例至少包含：

| 字段             | 说明                              |
| ---------------- | --------------------------------- |
| 关联规则         | 对应 Spec 里哪一条                |
| 前置条件         | 测试开始时的系统状态              |
| 输入与操作       | 输入什么、执行什么动作            |
| 预期结果         | 返回、数据变化、界面状态          |
| **不应发生的事** | 不重复保存、不越权、不错误覆盖    |
| 检查方式         | 断言 / 查库 / 接口响应 / 实际操作 |
| 状态             | 待确认 / 已确认 / 已实现 / 已验证 |

"重复导入同一条评论后，库里仍然只有一条记录"比"导入功能正常"有用一百倍；而"两条文本相同但 ID 不同的评论如何处理"，**必须来自 Spec，不能让 AI 在实现时自己决定**。

**第 5 步：按 TDD 小步实现**

选**一个**足够小的行为（先做去重，不要一次做完整导入+分析+前端），严格走：写测试 → 实跑确认失败原因是目标行为未实现 → 最小实现 → 实跑确认通过（要它报告**实际执行的命令与结果**，而不是「应该没问题」）→ 重构 → 复测。

两条纪律：**不许靠删断言、跳过测试、改预期来求绿**；测试预期与 Spec 冲突时，先说明冲突再暂停确认。

**第 6 步：功能验收——测试通过不等于功能完成**

单元/集成测试只覆盖它检查过的东西。按真实用户流程重走一遍：导入是否正确显示、重复导入是否不产生副本、传给模型的输入是不是本次选定的集合、回答引用的评论是否都在范围内、无评论/模型失败/超长输入是否按 Spec 处理、提交后新导入的评论是否没有混进快照。

汇报时要区分四种状态：**已运行且通过 / 已运行但失败 / 未运行 / 无法验证**。把"未运行"说成"通过"，是这类协作里最常见也最危险的谎。

### 14.6 TDD Review：把"纠错"提前到写代码之前

这条来自一线团队的实践，可能是整章性价比最高的建议。

**痛点**：传统研发管理里最窒息的场景是——派了任务，一个月后收到一个几千行的巨型 PR，打开才发现业务理解错了、轮子重造了、分层被破坏了。现在 AI 加持后更糟：**对业务和架构的误解，会被 AI 无限放大**，偏离航道的速度更快、破坏力更强。

**为什么"文档评审"不够**：文档评审最多能确认**"业务理解"（做什么）**，却很难验证**"架构落地"（怎么做）**。看着"实现用户登录"这四个字，你看不出他会不会写出循环依赖；看着"调用通用组件"，你看不出他会因为参数透传错误造成破坏性变更。**多人协作里最贵的成本，就是"以为达成了共识"。**

**解法：先出测试，再出实现，中间插一道 Review。**

1. **Spec 即 Test**：开发者拿到任务，先让 AI 产出**测试代码**，不写实现；
2. **TDD Review（关键协作点）**：架构师/Tech Lead 只看测试，不看实现——看用例确认"你真的懂了需求"，看 Mock 与依赖注入确认"你真的懂了架构"（有没有引入不该引入的包、有没有绕过仓储层直连数据库）；
3. **Implementation**：测试通过评审、契约达成后，才让 AI 写实现去跑通测试。

为什么它比文档评审高效？

- **测试不会注水**：文档可以写得漂亮，测试必须把模糊需求具象成精确的函数调用和断言；
- **极低成本的异步结对**：Review 几百行测试，比 Review 几千行实现快得多，且思维密度更高；
- **架构防火墙**：看测试的 Setup 段就能发现越界依赖，**在代码被写坏之前**完成对齐。

一句话：**不读文档，读测试；不看实现，先看契约。**

### 14.7 AI 应用的特殊性：四类验证要分开

普通程序对固定输入通常有确定输出，生成式模型却会在措辞和归纳上浮动。所以**别把所有验证都写成"输出字符串必须完全相同"**：

| 验证对象     | 例子                                             | 合适的方式                                       |
| ------------ | ------------------------------------------------ | ------------------------------------------------ |
| **程序逻辑** | 筛选是否正确、是否去重、无评论时是否跳过评论洞察 | 固定输入 + 自动断言，不调真实模型                |
| **输出结构** | 是否含规定字段、引用 ID 是否有效                 | Schema/字段校验、集合成员检查                    |
| **输入边界** | 模型收到的评论是否都来自选定范围                 | 检查实际请求参数或分析快照                       |
| **模型效果** | 归纳质量、洞察是否有价值                         | 代表性样本 + 人工评分 + 评估集，不追求字符串相等 |

这是很多人写 AI 应用测试时最常犯的错：把"模型效果"也塞进单元测试，结果测试要么永远红、要么被调松到毫无意义。

### 14.8 四种失败模式（以及怎么接住）

| 失败模式           | 表现                                                                                 | 对策                                                                             |
| ------------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| **Spec 漂移**      | 从 Spec 生成代码不是确定性的，AI 一次多文件改动就能把漂移扩散到整个仓库              | 把 Spec 纳入版本控制，每次重生成后 **diff 规范**；关键契约跑 conformance 检查    |
| **测试倒置**       | AI 同时写代码和测试，产出自证式测试（tautological test），系统真实需求根本没被验证   | **结构上先写测试、后写代码**，让它无法给自己的作业打分                           |
| **重构的语义漂移** | 接口没变、单测全绿，行为却变了——典型例子：把批量查询改成逐条查询，生产压力一上来才炸 | 在契约边界加**性质测试/性能测试**，不只断言功能                                  |
| **架构漂移**       | 已有统一 HTTP client 却又新建一个，已有 Repository 模式却写裸 SQL                    | 架构规则编码成 linter/结构测试（见第十三章护栏二），审查时对 Spec 与架构双重校验 |

### 14.9 什么时候写、什么时候生成、什么时候停

| 决策点      | 判断标准                                                                                       |
| ----------- | ---------------------------------------------------------------------------------------------- |
| **手写**    | 领域特殊、安全关键、公开语料里没有可参照的先例——此时 Agent 没有可靠模式可抄，Spec 也拦不住漂移 |
| **生成**    | 样板代码、数据映射、序列化、对已知接口的适配——AI 输出最可预测，Spec 约束足够紧                 |
| **改 Spec** | 测试反复因为**规范本身含糊**而失败（如"它应该对文本分类"），去修契约，而不是修测试             |
| **停手**    | 回归不再暴露新边界、集成测试通过，就冻结 Spec。反复重生成"再优化一下"通常只会降低稳定性        |

有个有意思的细节：某团队明确在结对时关掉自动补全，因为"打断多于创造价值"，但用对话式助手查第三方库用法——**接口契约由外部定义好的地方，AI 最靠谱。**

### 14.10 把它接进 CI：让机器守门

规范一旦版本化，就能像代码一样触发流水线：

```yaml
on:
  pull_request:
    paths: ["specs/**/*.yaml", "specs/**/*.json"]
jobs:
  validate:
    steps:
      - name: 校验 OpenAPI 规范
        run: npx @redocly/cli lint specs/moderation-spec.yaml
      - name: 跑契约测试
        run: pytest tests/ -m "contract"
```

三个可直接抄的做法：

- **契约测试当门禁**：实现偏离规范时构建直接失败（Specmatic 这类工具做的就是这件事）；
- **生成物与手改物分目录**：微软 Azure SDK 的做法是 `Generated/` 放生成代码、`Customizations/` 放手改代码，并**明确禁止 Agent 删除或禁用已有测试**；
- **影响分析降回归**：2026 年有 arXiv 研究显示，AI 编码 Agent 经常打破原本通过的测试，而基于图的改动前影响分析能把回归率从 **6.08% 降到 1.82%**（100 个 SWE-bench Verified 实例，降幅约 70%）。

### 14.11 分工速查

| 角色                | 负责                                     | 交付物                             |
| ------------------- | ---------------------------------------- | ---------------------------------- |
| **人（产品/架构）** | 拆需求、定业务规则、审测试、验收         | Spec 里的"已确认"部分、Review 意见 |
| **SDD**             | 定义"做什么"与"做到什么程度"             | 六维规范 + 可观察的验收条件        |
| **TDD**             | 证明"做对了"，并锁住行为不被后续改动破坏 | Red-Green-Refactor 循环 + 契约测试 |
| **AI**              | 在契约内写实现、补样例、跑验证           | 最小实现、测试初稿、执行证据       |
| **CI**              | 守门，防止漂移合入                       | 规范校验、契约测试、架构规则       |

三条铁律，记住就能避掉大部分坑：

1. **测试先行**——不能让 AI 给自己的作业打分；
2. **重要规则必须可断言**——写在文档里的是愿望，写成断言才是约束；
3. **验收看证据**——"已运行且通过"和"应该没问题"之间，差着一次线上事故。

---

## 十五、一页纸总结

- **Agent 的本质**：把"回答问题"升级为"完成任务"，靠的是"规划—行动—观察—反思"的闭环。
- **决策范式**：ReAct 灵活但短视，Plan-and-Execute 稳健但僵化，自适应最稳但最贵——生产上分层组合。
- **记忆**：短期靠上下文窗口，长期靠外部存储；语义/情景/程序三类，Record 与 Retrieve 双向流动；L0→L3 逐层抽象。
- **上下文**：先分层（常驻 / 按需 / 运行时 / 记忆 / 系统），再压缩（窗口 / 摘要 / 折叠 / 多级）；保住最近原始细节、保住稳定前缀。
- **工具**：Function Calling 是模型"选哪个工具"的能力，MCP 是"怎么接上、怎么执行"的协议；两者是上下层，不是竞品。工具一多就要做渐进式发现与权限治理。
- **MCP 落地**：先分清 Server（你写）和 Client（Host 内部用）；Python 走 FastMCP、Java 走 Spring AI 最省事，官方 SDK 留给"要搞懂协议"的时候；装 Inspector 再动手，别让模型背锅。
- **知识**：RAG 是"回答前先查资料"；成败在检索而非生成，按"检索前 / 检索中 / 检索后"三段优化；知识用 RAG，风格用微调。
- **框架**：Python 求前沿，Java 求工程；LangGraph 管流程，LlamaIndex 管资料，CrewAI 管组队，Spring AI / AgentScope Java 管企业落地。
- **学习路径**：4 周跑通闭环 → 8 周工程化（2 个可部署系统 + 量化指标）→ 12 个月补原理；先建评测集，再谈优化。
- **AI 编程 Skills**：只留能补"模型猜不到的项目约定"或自带流程/脚本的；模型裸跑就稳的，装了都是负担。
- **Skill 机制**：一个文件夹 + 一份 `SKILL.md`，靠 `description` 自动触发、渐进式加载省 token；它是"方法"的容器，MCP 是"手"的容器，别混用。
- **Harness**：AI Agent = LLM + Harness；四护栏（上下文、约束、反馈、熵管理）里，**"要强制，不要只叮嘱"**——重要规则一律用 Hook / Linter / CI 兜底，从 L1（一个下午）开始搭。
- **SDD + TDD**：Spec 定义"做什么"、TDD 证明"做对了"，AI 干中间，人守两端；**绝不能让 AI 同时写代码和测试**，否则它只会给自己发合格证。
- **工具选型**：先数你要手动搬多少次数据，工具压到 3 个以内，批量与跨来源的活才值得上 Agent。
- **选型口诀**：先看约束，再看场景，最后才看 star。

---

## 参考来源

> 按主题分组，同一组内大致按正文引用顺序排列。**看不懂正文时，先翻官方文档和论文，再看二手解读。**

**① Agent 概念与决策范式**

- [Agent 是什么？一文详解大模型 Agent：定义、特征与工作流程 — CSDN](https://blog.csdn.net/Z987421/article/details/148398838)
- [智能体决策机制深度剖析：ReAct、Plan-and-Execute 与自适应策略 — 腾讯云](https://cloud.tencent.com/developer/article/2540118)
- [你不知道的 Agent：原理、架构与工程实践 — 腾讯新闻](http://news.qq.com/rain/a/20260428A025DK00)
- [CoALA: Cognitive Architectures for Language Agents（论文）](https://arxiv.org/pdf/2309.02427)

**② 记忆与上下文**

- [AI Agent 记忆系统：从短期到长期的技术架构与实践 — 腾讯新闻](https://view.inews.qq.com/a/20260130A01VTD00)
- [什么是智能体记忆 — 腾讯云开发者社区](https://cloud.tencent.com.cn/developer/techpedia/2746)
- [概念：系统提示词和用户提示词的区别 — CSDN](https://blog.csdn.net/qq690219309/article/details/143962540)

**③ 工具调用与 MCP**

- [这篇文章终于讲清楚了 MCP 与 Function Calling 的关系 — CSDN](https://blog.csdn.net/m0_59163425/article/details/147232157)
- [MCP 架构总览（Host / Client / Server、原语、传输）— 官方规范](https://modelcontextprotocol.io/docs/2024-11-05/learn/architecture)
- [Client Best Practices：渐进式工具发现与程序化调用 — 官方规范](https://modelcontextprotocol.io/docs/draft/develop/clients/client-best-practices)
- [什么是 MCP — 腾讯云开发者社区](https://developer.cloud.tencent.com/techpedia/2621)
- [大模型 MCP 由浅入深：从一句人话定义到能上生产 — 腾讯云](https://cloud.tencent.com/developer/article/2787313)
- [MCP: Landscape, Security Threats, and Future Research Directions（论文）](https://arxiv.org/pdf/2503.23278)

**④ RAG**

- [什么是 RAG（检索增强生成）— AWS](https://aws.amazon.com/cn/what-is/retrieval-augmented-generation/)
- [Retrieval-Augmented Generation for Large Language Models: A Survey（论文）](https://arxiv.org/pdf/2312.10997)
- [Engineering Better Retrieval for RAG（检索前 / 中 / 后三段框架）— SciPy Proceedings](https://proceedings.scipy.org/articles/yyxu9446.pdf)
- [A Systematic Taxonomy of Failure Modes in RAG Systems（论文）](https://aclanthology.org/anthology-files/pdf/trustnlp/2026.trustnlp-main.27.pdf)
- [2026 RAG 全景：从大模型基座到 Agent 记忆中枢 — 腾讯云](https://cloud.tencent.com/developer/article/2654878)

**⑤ 语言与框架选型**

- [Java 还是 Python 做 AI Agent 开发？两类语言生态深度对比与选型指南 — 百度云](https://cloud.baidu.com/article/12483636)
- [AI 智能体框架选型：7 个主流框架 — 腾讯云](https://cloud.tencent.com/developer/article/2684260)
- [The AI Agent Frameworks on GitHub, Ranked by Stars (2026-12)](https://www.dreaming.press/posts/ai-agent-frameworks-github-ranked-by-stars-2026.html)
- [Open Source AI Agent Frameworks: 12 Compared (2026)](https://www.ayautomate.com/blog/best-open-source-ai-agent-frameworks)

**⑥ 学习路线与生产力工具**

- [AI Agent 开发工程师学习路线图（工程落地版，8 周）— AgentGuide](https://github.com/adongwanai/AgentGuide/blob/main/docs/05-roadmaps/learning-roadmap-development.md)
- [AI 大模型应用开发进阶路线与落地实践指南 — 百度智能云](https://cloud.baidu.com/article/12429204)
- [AI 开发者路线图：12 个月精进学习路径 — DataCamp](https://www.datacamp.com/zh/blog/ai-developer-roadmap)
- [2026 年不容错过的 12 款最佳 AI 生产力工具 — Manus](https://manus.im/zh-cn/blog/best-ai-productivity-tools)

**⑦ Skills 与 AI 编程**

- [AI 编程 Skills 选型清单：需求澄清、TDD、代码审查与 UI 设计 — JavaGuide](https://javaguide.cn/ai-coding/practices/programmer-essential-skills.html)
- [Skills 教程：Skill 是什么、核心结构与渐进式加载 — 菜鸟教程](https://www.runoob.com/vibe-coding/skills-agent.html)
- [Agent Skills 官方标准站点](https://agentskills.io/) ／ [Anthropic：Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

**⑧ Harness 驾驭工程**

- [Harness Engineering（驾驭工程）— 菜鸟教程](https://www.runoob.com/ai-agent/harness-engineering.html)
- [什么是智能体 Harness — Google Cloud](https://cloud.google.com/discover/agent-harness?hl=zh-CN)
- [Harness 工程教程：AI Harness 是什么、怎么搭（2026）— NxCode](https://www.nxcode.io/zh/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026)
- [什么是 harness — 博客园](https://www.cnblogs.com/pingguomang/p/19895287)

**⑨ SDD + TDD**

- [Vibe Coding 基于 Spec DD 和 TDD 的实践指南 — 掘金](https://juejin.cn/post/7696076355894837275)
- [从 Vibe Coding 到 Spec Coding：如何用 TDD 解决 AI 带来的"架构崩坏" — 掘金](https://juejin.cn/post/7574383670435381300)
- [AI 编程时代的质量底座：SDD 规范驱动与 TDD 测试驱动深度实战 — 腾讯云开发者社区](https://developer.cloud.tencent.com/article/2707385)
- [Spec + TDD: The Combination That Actually Produces Shippable AI Code — Augment Code](https://www.augmentcode.com/guides/spec-tdd-shippable-ai-generated-code)

**⑩ MCP 开源项目（第五章 5.6）**

- [MCP Python SDK 官方文档](https://py.sdk.modelcontextprotocol.io/)
- [MCP Java SDK 官方文档](https://java.sdk.modelcontextprotocol.io/)
- [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
- [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)
- [modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk)
- [Spring AI 官方文档 — MCP Client Boot Starter](https://docs.springframework.org.cn/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)
- [Spring AI 官方文档 — MCP Server Boot Starter](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html)
- [LangChain4j 官方文档 — Model Context Protocol](https://docs.langchain4j.dev/tutorials/mcp)
- [MCP Client and Server with the Java MCP SDK and LangChain4j — Guillaume Laforge](https://glaforge.dev/posts/2025/04/04/mcp-client-and-server-with-java-mcp-sdk-and-langchain4j/)
- [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners)

---

**关于版本**：文中 GitHub 星标为 2026 年 12 月快照，框架版本与 MCP 规范都在快速演进，动手前请以官方 README 与最新规范为准。
