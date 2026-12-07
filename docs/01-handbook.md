# AI 工具入门第一课：完整参考讲义（专业深化与行业实战版）

- **配套交互展示页**：[AI工具入门第一课_产品展示页.html](./AI工具入门第一课_产品展示页.html)（培训投屏首选）
- **配套网页版讲义**：[AI工具入门第一课_网页手册.html](./AI工具入门第一课_网页手册.html)（浏览器直接阅读与演示）
- **适用对象**：全体非计算机专业同事（行业研究、项目管理、行政、运营等岗位）
- **理论与工程参考**：本讲义在保持通俗易懂的前提下，系统吸收了 O'Reilly 经典著作 Chip Huyen《[AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)》、Anthropic 官方工程指南《[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)》与《[Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)》、OpenAI《[A Practical Guide to Building AI Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)》与《[Harness Engineering](https://openai.com/index/harness-engineering/)》，以及 [Model Context Protocol (MCP) 官方规范](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)。

---

## 一、AI 核心名词全景树

所有令人眼花缭乱的 AI 新词，本质上都围绕 **LLM（基础大模型）** 逐层演化。每一个概念都不是凭空制造的技术黑话，而是为了解决上一步在真实工作中遇到的具体瓶颈：

```text
LLM（大语言模型：AI 的“大脑”）
├── Token（词元：最小处理单位 / Token ID / 额度与成本刻度）
├── Prompt（输入指令：Prompt Engineering 提示词工程）
│   ├── System Prompt（系统提示词：角色设定 / 口径规范 / 行为红线）
│   └── User Prompt（用户提示词：本次具体研究任务与格式约束）
├── Deep Thinking / Reasoning（深度思考：先在草稿纸推演因果，再输出结论）
├── Context（本次上下文：多轮对话 + 手动上传的参考文献/PPT）
├── Context Window（上下文窗口：单次“会议桌”容量，2026 主流 200K–1M）
│   └── Memory（长期记忆：压缩提炼后可跨对话保留的研究偏好）
├── Web Search（联网搜索：突破知识截止日期，实时抓取公开网络数据）
├── RAG / 知识库（检索增强生成：外挂机构内部历年调研报告书架）
│
├── Tool（外部工具能力：让 AI 从“只动嘴”变成“能动手”）
│   ├── Function Calling（函数调用：模型按约定结构发出工具调用指令）
│   ├── MCP（Model Context Protocol：USB-C 统一接入标准，如 ev-diagnosis-mcp）
│   └── CLI（命令行界面：后台批量处理本地文件、清洗数据与运行脚本）
│
└── Agent（智能体：Model 大脑 + Tools 工具 + Instructions 规则 + 循环执行）
    ├── Workflows vs. Agents（固定流程工作流 vs. 开放式自主智能体）
    ├── Agent Skill（领域技能包：可复用 SOP 书 + 三层渐进式按需加载）
    ├── Harness（驾驭工程 / 马具：目录权限、高危拦截护栏、自动验收与自修）
    └── Automation（定时自动化任务：每周定时产出待审行业监测周报）
```

---

## 二、以“汽车后市场与维修领域研究”为主线的 10 项核心能力详讲

### 01. LLM（大语言模型）与 Token（词元）

- **底层原理（通俗版）**：
  - **LLM** 是通过阅读海量公开书籍、网页、论文与代码训练出来的“概率语言大脑”（参考 Chip Huyen《[AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)》基础模型章节）。
  - 它并不像传统数据库那样“精准检索存好的答案”，而是把输入文本切分成最小单元 **Token（词元）**，每个 Token 映射为一个数字编号（Token ID），随后通过计算概率分布，逐个预测“下一个最合理的 Token 应该是什么”，像高阶词语接龙一样拼出回答。
- **为什么会产生“幻觉（Hallucination）”？**
  - 正因为大模型本质是在“根据概率续写看起来最合理的文字”，当遇到它没学过的数据（例如某地 2026 年最新政策或机构内部访谈数字）时，它可能会顺着语气流畅地“编造”出一个看似逼真的数字。这也是后续必须引入联网搜索、RAG 和人工复核的根本原因。
- **日常使用换算**：
  - 中文环境下大致 **1 个汉字 ≈ 1–2 个 Token**，英文大致 1 个常用词 ≈ 1.3 个 Token。
  - 一份 5,000 字的调研简报约占 7,000–9,000 Token；把大体积 PDF 塞进对话框反复追问 10 轮，每一轮都会重新计算全部历史 Token，额度与积分会迅速消耗。
- **汽车后市场案例起点**：
  - 随口问“新能源汽车后市场与维修领域有什么趋势？”，纯大模型只能给出“保有量增长、三电维修上升、传统门店转型”等百科式笼统结论，无法直接用于研究报告。

---

### 02. Prompt（提示词）与 Prompt Engineering（提示词工程）

- **核心定义**：
  - 给 AI 下达的任务说明书就是 **Prompt**。参考 OpenAI《[A Practical Guide to Building AI Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)》中关于 Instructions（指令设计）的建议：好的指令应当清晰无歧义，像给同事写的标准操作指南，必要时采用编号清单。
- **两层指令结构**：
  1. **System Prompt（系统提示词 = 角色、风格与红线）**：设定 AI 的长期人设与底线（如豆包/ChatGPT 的“自定义指令”、WorkBuddy 的“助理/专家设定”）。
     - *研究场景示例*：“你是新能源汽车产业研究员，语言客观平实，不使用夸张形容词；所有结论须严格区分事实与推论，未查到的数据直接说明，严禁编造。”
  2. **User Prompt（用户提示词 = 本次具体任务）**：建议包含 **4 要素**：① 背景与受众、② 分析维度、③ 输出格式（表格/要点/大纲）、④ 长度与排除范围。
     - *对比效果*：从“帮我写一份新能源车维修调研提纲”（泛泛而谈）升级为“从①三电技术与资质门槛、②独立售后门店转型难点、③配件授权与维修成本三个维度，列一份 500 字以内面向维修厂负责人的访谈提纲”，产出立即可用。

---

### 03. 深度思考（Deep Thinking / Reasoning · 思维链）

- **通俗类比**：
  - 普通对话模式像人的 **“快思考（脱口而出）”**——拿到问题立刻逐字输出，适合简单任务。
  - **深度思考模式**像人的 **“慢思考（先在草稿纸上反复推演，再写正式答卷）”**——模型在正式回复前，会先生成一段内部推理链（Chain of Thought，思维链），拆解子问题、检验逻辑漏洞、权衡多方因果，想透彻后再输出最终答案。
- **主流产品对应**：DeepSeek 深度思考、豆包深度思考、Claude Extended Thinking、Gemini Thinking、ChatGPT 推理模式。
- **汽车后市场案例**：
  - 提问：“如果要推动独立汽修门店承接过保新能源车三电维修，最难打破的死循环是什么？政策切入点在哪？”
  - **关闭深度思考**：几秒内给出“设备贵、缺人才，建议加强培训和补贴”等表层口号。
  - **开启深度思考**：先在思考草稿中交叉推演“主机厂 BMS 加密与配件渠道 → 险企定损倾向 4S 店整包更换 → 独立门店进厂台次不足 → 买检测设备回本周期过长”的负向循环，从而得出更可落地的政策切入点（维修信息公开 + 第三方 SOH 电池检测互认 + 险企模组级维修定损白名单）。
- **实用开关原则**：
  - **建议开启**：课题框架设计、政策因果推演、TCO 成本测算逻辑校验、交叉比对多份报告中的口径冲突。
  - **建议关闭**：改错别字、简单翻译、润色通知（不开响应更快、且不额外消耗推理 Token）。

---

### 04. Context（上下文）、Context Window（记忆容量）与 Memory（长期记忆）

- **三者精准区分**：
  - **Context（上下文）**：本次对话窗口里“已经聊过的所有对话 + 手动上传的参考文献 PDF / 历史 PPT”。大模型本身是“无状态”的，每次你发新消息，软件其实是把整段历史打包重新发给大脑。
  - **Context Window（上下文窗口）**：这张“会议桌”的面积上限。一旦塞入的文献、PPT 和多轮对话超过桌面容量，最早放上去的口径要求就会被挤出桌外（AI 表现为“失忆”）。
  - **对话压缩（Context Compaction）**：当单次对话聊得太长、桌面快满时，现代 AI 工具会自动（或手动触发“压缩上下文”）把前面几十轮冗长对话总结成一份精炼的阶段备忘录，释放 70% 以上的桌面空间，同时保住关键决策、文件路径与研究口径不被挤掉。
  - **Memory（长期记忆）**：把多轮对话中反复出现的核心约束（如“聚焦深圳/大湾区”“排除纯燃油车保养”“语言客观平实”）压缩成精炼标签，跨对话长期生效。
- **2026 年主流模型上下文容量对比**：

| 模型 / 平台（2026 年现状） | 官方标称上下文窗口 | 课题研究中的直观感受 |
| :--- | :--- | :--- |
| **Google Gemini 系列**（[官方文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/long-context)） | 标配 **1M（100 万）Token** | 约 60–80 万汉字，可单次放入几十篇参考文献 + 多份汇报 PPT |
| **Anthropic Claude 系列**（[官方文档](https://platform.claude.com/docs/en/build-with-claude/context-windows)） | **200K – 1M Token**（4.6+ 已正式支持 1M） | 可覆盖数百页合同、访谈记录与完整调研材料 |
| **国产旗舰模型（DeepSeek / Kimi 等）**（[2026 行业报道](https://intl.cloud.baidu.com/zh/article/8803919)） | 进入 **1M 百万上下文原生时代** | 单次可处理约 300 页长文本，大幅缓解分段截断问题 |

- **两条重要工程常识（来自长上下文实践）**：
  1. **API 标称容量 ≠ 免费网页版容量**：很多产品的免费网页版实际可用窗口远小于技术参数（可能仅 16K–32K，参考 [2026 上下文实测](https://medium.com/@adi_leviim/the-million-token-context-window-is-an-api-number-free-chatgpt-gets-16k-7c1ac13f0ee2)）。
  2. **“装得下”不代表“要乱塞”**：塞入 30 万 Token 的单次消耗是 3 万 Token 的 10 倍，且无关噪音过多会分散注意力（参考 [Claude 1M 使用指南](https://www.codegateway.dev/en/blog/claude-1m-context-window-guide)）。**换一个完全无关的新任务时，务必点击“新建对话/新建任务”。**

---

### 05. Web Search（联网搜索 · 获取实时网络数据）

- **为什么需要联网？**
  - 纯大模型受限于**知识截止日期（Knowledge Cutoff）**，无法得知今年刚发布的新能源售后政策、最新保有量统计或近期企业动态。
- **工作机制**：
  - 开启联网搜索后，AI 会先提炼搜索关键词 → 检索公开网页 → 抓取并阅读权威页面正文 → 汇总结论并附上可点击的来源链接。
- **研究场景提醒**：
  - 涉及“今年最新数据、政策原文、企业最新公告”时，务必确认界面“联网搜索”已开启；生成结论后，关键数字务必点开原文链接做二次核验。

---

### 06. RAG（检索增强生成 / 机构内部知识库）

- **为什么联网还不够？**
  - 互联网搜不到机构内部积累的历年调研报告、企业一手访谈纪要、历史课题汇报 PPT 和内部规章制度。每次手动筛选上传又非常繁琐。
- **RAG 的四步“开卷考试”机制**（参考 Chip Huyen《[AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch06.html)》第 6 章 RAG and Agents）：
  1. **切片入库（Chunking & Indexing）**：把几百份内部 PDF、Word、PPT 自动切成语义连贯的段落片段存入知识库。
  2. **语义检索（Retrieval）**：当你问“2024 与 2025 年访谈的深圳维修厂痛点有什么变化”时，系统按语义（而不仅是字面关键词）精准找回最相关的 3–5 个原文片段。
  3. **上下文增强（Augmentation）**：把检索到的原文片段拼接到你的问题旁边。
  4. **有据生成（Generation）**：大模型照着内部原文作答，并标明出处（如《2025调研报告 P14》），大幅抑制幻觉。
- **常用办公产品**：腾讯 ima 知识库、腾讯乐享知识库、Google NotebookLM、飞书知识问答。

---

### 07. Tool（外部工具）、Function Calling 与 MCP（以 `ev-diagnosis-mcp` 为例）

- **Function Calling 与 MCP 的本质区别**：
  - **Function Calling（函数调用）**：解决的是**“模型怎么喊工具”**——程序先告诉模型有哪些工具可用，模型判断需要查数据时，输出一段约定格式的结构化调用指令，程序执行完把结果还给模型。
  - **MCP（Model Context Protocol，模型上下文协议）**：解决的是**“所有外部工具怎么用统一标准接入”**。由 Anthropic 开源（参考 [MCP 官方简介](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) 与 [架构概览](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)），相当于 AI 界的 **USB-C 接口**。一个标准 MCP Server 可以向 AI 客户端暴露三类核心能力：
    - **Tools（可执行工具）**：查询数据库、调用诊断接口、读写文件等动作；
    - **Resources（数据资源）**：提供只读上下文数据（文档内容、数据库记录）；
    - **Prompts（模板）**：预设好的标准化交互模板。
- **行业真实案例：[Ev Diagnosis MCP Server（`ev-diagnosis-mcp`）](https://mcpservers.org/servers/1ouxilisi/ev-diagnosis-mcp)**
  - **解决痛点**：通用大模型在面对具体新能源汽车三电故障码时，极易混淆病因或编造维修报价。
  - **核心能力**：一款开源的新能源汽车维修诊断 MCP 服务，内置中文维修专业数据，支持 **① 故障码查询**、**② 按可能性排序的结构化病因诊断**、**③ 维修费用等级评估**。
  - **接入方式**：在支持 MCP 的客户端（如 WorkBuddy 连接器、Claude 等）中填入标准配置（`npx -y ev-diagnosis-mcp`），即可让 AI 在写研究报告时直接查证典型故障案例（如高压绝缘故障码 `P0AA6` 的排查排序与费用等级跨度）。

---

### 08. Agent（智能体）、Workflows 与 CLI（命令行通道）

- **核心定义与工程原则**：
  - OpenAI《[A Practical Guide to Building AI Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)》将 Agent 拆解为三大基石：**Model（推理大脑）+ Tools（外部工具）+ Instructions（规则与护栏）**。
  - Anthropic《[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)》特别强调区分两类系统：
    - **Workflows（固定工作流）**：步骤预先定死，适合路径清晰、重复度高的流程（更稳、更省钱）。
    - **Agents（自主智能体）**：步骤无法提前写死，由模型根据中间结果动态决定下一步调用什么工具、是否需要重试（适合开放式复杂研究任务）。
  - **黄金选型原则**：*Start simple, add complexity only when needed*（从简单提示词起步，只有简单方案搞不定时，再升级为多步骤 Agent）。
- **CLI（命令行界面）在其中的角色**：
  - 对人来说点鼠标直观，但对 AI 来说，通过命令行（CLI）批量读取几十份本地文献、清洗 Excel 表格、转换文件格式、运行 Python 统计脚本，比模拟点击界面快十倍且稳定得多（代表工具如 [Claude Code](https://code.claude.com/docs/zh-CN/overview)、[Gemini CLI](https://docs.cloud.google.com/gemini/docs/codeassist/gemini-cli?hl=zh-cn)）。
  - 非计算机专业同事无需自己敲命令——像 **WorkBuddy** 这类桌面工作台已将 CLI 封装在后台，只需在中文界面用自然语言派活。

---

### 09. Agent Skill（领域技能包）与渐进式披露机制

- **Prompt vs. Skill 的精准区别**：
  - **Prompt** 是一次性话术，像**便签纸**，每次用都得重新粘贴。
  - **Skill** 是结构化、可复用的能力模块，像一本**岗位 SOP 专业书**（参考 [ChatGPT Skills 构建说明](https://learn.chatgpt.com/docs/build-skills)），包含封面简介、正文操作步骤以及附录模板/脚本。
- **渐进式披露（Progressive Disclosure）三层按需加载**：
  1. **第 1 层 · 元数据（封面目录）**：平时只加载技能名称与一句话简介，几乎不占上下文。
  2. **第 2 层 · 指令正文（按需翻开）**：当任务匹配某个技能（或用户手动输入 `/技能名`）时，才读取详细规范与步骤。
  3. **第 3 层 · 资源附录（执行调取）**：执行到具体环节时，再调用里面的 Word/PPT 模板或脚本。
- **团队价值**：把中心沉淀的《行业研究简报规范》《政策摘编格式》《企业访谈整理模板》打包成 Skill，既大幅节省 Token，又让团队每位同事一键复用统一标准。

---

### 10. Harness（驾驭工程 / 马具）与定时自动化任务（Automation）

- **为什么 2026 年都在讲 Harness？**
  - 行业核心公式：**Agent = Model（模型大脑）+ Harness（运行外壳）**（参考 [Anthropic 长周期 Agent Harness 研究](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)、[OpenAI Harness Engineering](https://openai.com/index/harness-engineering/) 与 [SSD Nodes 中文解析](https://www.ssdnodes.com/learn/lang/zh-hans/what-is-an-agent-harness)）。
  - **Harness** 原意是套在马身上的“马具/挽具”。大模型有很强的“马力”，但接管本地文件和外部工具后，能力越大闯祸风险也越大。
- **Harness 必须管好四件事**（结合 OpenAI 白皮书中的 Guardrails 分级护栏理念）：
  1. **全面管理上下文与状态**：长任务不断线、不失忆。
  2. **工具风险分级与高危拦截**：区分低风险只读操作（查资料、读文件）与高风险不可逆操作（删除/覆盖原文件、对外发邮件、支付扣款），高危操作必须弹窗等待人工确认。
  3. **自动验收任务成果**：生成表格或文档后先自查完整性与格式。
  4. **报错引导自我修复**：工具调用失败时自动调整策略重试。
- **终极形态 · 定时自动化任务（Automation）**：
  - 当“联网抓最新动态 + 查机构知识库 + 调 `ev-diagnosis-mcp` 核对热点故障 + 按研究 Skill 排版”整套流程验证可靠后，即可在桌面工作台（如 WorkBuddy 左侧“自动化 / 定时任务”）设为定时运行：例如**每周一 08:30 自动产出《汽车后市场与维修周度监测简报》存入指定文件夹**，上班后直接人工复核定稿。

---

## 三、Web 对话式 vs. Harness 桌面工作台（以免费腾讯 WorkBuddy 为例）

| 对比维度 | 传统 Web 对话式（网页聊天） | Harness 桌面工作台（如 [腾讯 WorkBuddy](https://www.workbuddy.cn/)） |
| :--- | :--- | :--- |
| **角色定位** | 问答顾问：只能对话，提供文字思路 | 执行同事：自主拆解步骤并交付可验收成品 |
| **本地文件** | 人工分批上传、复制文字、再手动排版 | 授权指定课题文件夹后，直接批量读取文献/PPT/表格 |
| **专业扩展** | 局限于网页自带功能 | 支持接入 `ev-diagnosis-mcp`、机构知识库与 Skills 技能包 |
| **并发与定时** | 单线程逐轮问答；每次手动重来 | 支持多任务并行推进，并可将成熟流程设为定时周报 |
| **安全边界** | 依赖人工复制粘贴筛选 | 目录级最小授权 + 高危指令自动拦截确认 |

### WorkBuddy 免费政策与实战速览
- **平台支持**：Windows、Mac 及国产系统（统信 UOS、银河麒麟），默认内置“日常办公”模式，零代码门槛（参考 [WorkBuddy 产品介绍](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Product-Guide)）。
- **免费可用**：提供免费版/体验版。据官方 [订阅政策](https://www.workbuddy.ai/docs/zh/workbuddy/Subscription)，国际站个人 Free 版每月包含 100 积分，新用户注册即赠 250 积分（有效期 14 天），客户端每日有效活跃还可额外获赠 30 积分；国内站同样提供免费体验版（[国内站定价详情](https://www.workbuddy.cn/docs/workbuddy/Pricing)）。
- **非研发岗位验证**：据官方介绍，WorkBuddy 已成为超 **12,000 名**腾讯员工的常态化办公工作台，广泛覆盖 HR、行政、运营、销售等非技术岗位。
- **界面三区速记**（参考 [官方快速开始](https://www.workbuddy.ai/docs/zh/workbuddy/Quickstart)）：
  1. **左侧边栏**：新建多任务、助理/专家设定、技能与连接器（MCP）、自动化定时任务。
  2. **中间对话区**：用 `@` 引用本地文献/PPT，用 `/` 调用技能，底部设置授权文件夹与模型切换。
  3. **右侧结果区**：集中展示产物、全部文件、变更记录与实时预览，直接验收。

---

## 四、日常研究与办公安全底线（3 条红线）

1. **最小目录授权原则**：每次仅把当前课题用到的**单个独立文件夹**授权给桌面 AI，绝不直接开放整个电脑硬盘、桌面或包含财务、合同、人事资料的目录。
2. **涉密与隐私信息先脱敏**：未公开的政府内部文稿、合作企业保密数据、具体合同金额与个人身份证号/手机号等敏感信息，严禁直接输入公网模型；如需用 AI 梳理结构，须先脱敏。
3. **产物必须人工复核把关**：AI 负责把“0 到 70 分”的资料搜集、初稿和定时周报整理做完，但**统计口径、政策原文出处、专业维修参数与对外表述**必须由同事亲自核对确认。

---

## 五、常见问题速答（Q&A）

- **Q1：我完全不会写代码，能装 `ev-diagnosis-mcp` 或用 WorkBuddy 吗？**
  - 可以。WorkBuddy 默认是“日常办公”中文图形界面；像 `ev-diagnosis-mcp` 这类连接器由技术同事或管理员在“连接器”里一次配置好后，大家在对话框里直接用大白话提问即可调用。
- **Q2：用了 AI 之后，以前常用的网页版豆包、Kimi、DeepSeek 还要用吗？**
  - 要用。随手查概念、改一段措辞、头脑风暴，网页聊天最快；碰到多份本地文献/PPT 汇总、数据制表、调 MCP 专业库或每周定时周报，再切换到桌面工作台。
- **Q3：怎么防止 AI 在写研究报告时“一本正经胡说八道”？**
  - 记住四件套：**① 开联网搜索**（查最新公开信息）、**② 用 RAG 知识库**（照着机构内部原文答）、**③ 接专业 MCP**（如 `ev-diagnosis-mcp` 查准故障与费用）、**④ 关键数字务必人工点开来源链接核验**。

---

## 六、延伸阅读与权威参考书目

1. **Chip Huyen**，《[AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)》（O'Reilly，系统讲解基础模型、提示词、评估方法、RAG 与 Agents 工程实践）
2. **Anthropic**，《[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)》与《[Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)》
3. **OpenAI**，《[A Practical Guide to Building AI Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)》与《[Harness Engineering](https://openai.com/index/harness-engineering/)》
4. **Model Context Protocol**：[官方文档与架构概览](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) · [Ev Diagnosis MCP Server](https://mcpservers.org/servers/1ouxilisi/ev-diagnosis-mcp)
5. **腾讯 WorkBuddy**：[国内官网](https://www.workbuddy.cn/) · [快速开始](https://www.workbuddy.ai/docs/zh/workbuddy/Quickstart) · [免费与订阅政策](https://www.workbuddy.ai/docs/zh/workbuddy/Subscription)
