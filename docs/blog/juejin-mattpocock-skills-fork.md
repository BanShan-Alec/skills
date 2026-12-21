# 用 `mattpocock/skills` 跑了一段时间后，我 fork 改了一套更顺手的中文工程技能集

如果你平时高频用 Claude Code、Codex、Cursor 或 Gemini CLI 写代码，大概率刷到过 Matt Pocock 开源的 `mattpocock/skills`。

和那些动辄“接管整个研发流程”的重型框架不一样，这套技能集很克制：小体积、低耦合、按需组合，也不绑死某一家模型。它背后的工程纪律本身就挺对胃口，比如先追问对齐再动代码、用 `GLOSSARY.md` 和 ADR 沉淀领域语言、拿 TDD 稳住反馈回路、定期整理深模块。

不过真正拉到中文日常项目里连着跑了一阵子，我陆续碰到几处用着别扭的地方。有的属于中文环境的割裂感，有的属于前门和代码审查不够顺手，还有一部分是上游仓库里实验性目录带来的噪点。改着改着干脆长期维护了一个自己的 fork（[BanShan-Alec/skills](https://github.com/BanShan-Alec/skills)，目前迭代到 `v1.5.7`）。

上游的基础玩法大家多少都见过，`to-spec`、`to-tickets`、`tdd`、`retro` 这些概念就不反复科普了。这篇文章按日常研发主链路做地图，只挑我实际动过刀子的几处改造，聊聊当时卡在哪里、为什么这么改，以及这套东西的真实代价。

先放一张当前仓库的主链路与辅助技能协作图，带 `[新增]` 和 `[增强]` 的节点就是后面要展开聊的地方：

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    Vague["模糊想法"] --> Brain["/brainstorming [新增]"]
    Clear["明确方案或计划"] --> Grill["/grill-with-docs 或 /grill-me [增强]"]
    Brain -->|"软件工程且设计已确认"| Spec["/to-spec"]
    Grill --> Spec
    Spec --> Tickets["/to-tickets"]
    Tickets --> Impl["/implement 或 /implement-spec [增强] (/tdd)"]
    Impl --> Review["/code-review [增强]"]
    Review --> Close["/pr 与 /retro"]

    subgraph Tools["随时穿插的辅助技能"]
        direction TB
        Router["/ask-matt [增强] (不知道用哪个技能时)"]
        Ask["/ask [新增] (只问选型理由，严禁改代码)"]
        Show["/show-me [新增] (结构/流程可视化讲解)"]
        Wait["/wait-what [增强] (补背景并换大白话重讲)"]
        Research["/research [增强] (分级并行一手调研)"]
        Debug["/diagnosing-bugs (复杂故障与性能回归诊断)"]
    end
```

---

## 改造一：补齐想法前门，顺手治好代理“听见提问就改代码”的毛病

上游的追问机制（`grill-with-docs`、`grill-me`）很强，但有两个在真实对话里经常让人血压升高的瞬间。

### 1. 我只是想问“为什么不用 XX”，代理却直接开始改代码

不知道你遇到过没有：方案已经定好了，代码写到一半，我突然冒出一个念头，顺口问一句“这里为什么不用 Redis / 为什么不拆成两个表？”。

很多模型听到这种问题，默认把提问当成了隐含的返工指令。它先顺着夸一句“好问题，确实那样更合理”，下一秒就开始动手改文件、推翻前面的 spec，或者反过来死鸭子嘴硬拼命替当前方案辩护。

被坑过几次之后，我在 `productivity/` 下单独加了一个严格只读的技能 **`/ask`**。它的规矩就三条：

- **只读，严禁改文件、跑有副作用的命令，也严禁擅自推翻现有方案或工单**。
- **做最小必要的只读查证**：先从当前对话答，拿不准时只翻几行相关代码、ADR 或 `GLOSSARY.md`，绝不顺手铺开全仓大调研（真需要深挖就提醒改用 `/research`）。
- **不奉承、不硬扛**：遇到“为什么不用 X？”时，老老实实讲清四件事：当前选型的约束和理由、X 的真实优劣与切换成本、什么条件下换 X 更划算，最后把决定权交回给人，确认当前什么都没动。

这个技能写完之后使用频率高得出乎意料。对话里敢放心追问“为什么”而不怕工作区被改乱，体验差太多了。

### 2. 想法还很糊时直接进高压追问太生硬，选项编号也容易打架

上游的 `/grill-me` 假设你手里已经有一份成形的计划或设计，一上来就按决策树连续追问。可日常工作里，很多时候我脑子里只有一个很糙的念头，连要做成什么形态都没想清楚，直接进 `grilling` 反而容易被过早拉进细节分支。

另外还有个交互细节：上游原版 `grilling` 分轮抛出 `Q1`、`Q2`、`Q3` 时，下面的选项没有统一编号，回复起来不够利索；我一开始自己给选项加了数字 `1.`、`2.`、`3.`，结果一用就发现和题号串号，挤在一起看着也费劲，紧接着又改成了大写字母并补上空行。

对应的改动比较直接：

- **新增 `/brainstorming` 做开放探索前门**（基于 Jesse Vincent 的 MIT 协议版本改编，同时覆盖代码和非代码想法，比如写文章、理流程）：先聊清楚为什么做、给谁用、拿出 2–3 个方向权衡，收敛之后再把决策树交给底层的 `grilling`；软件需求定稿后顺理成章接 `/to-spec` 和 `/to-tickets`，非代码工作直接在对话里收口，不硬写多余的 design doc。
- **给 `grill-me` 补分流**：如果它判断你的想法还太糊，会先停一下建议改走 `/brainstorming`（当然回一句继续也能直接开问）。
- **把 `grilling` 设为 model-only**（隐藏出 `/` 菜单，统一由上层入口调度），并且把 `brainstorming` 和 `grilling` 的固定选项统一成大写字母 `A.`、`B.`、`C.`，选项之间强制空一行。现在多题回复直接打 `Q1 A, Q2 B` 就行，干净不少。

---

## 改造二：把 `/code-review` 升级为自适应 2–3 路并行，顺手覆盖未提交改动

上游原版的 `/code-review` 思路其实已经很漂亮：两条并行线（**Standards 轴**对照仓库编码规范和 Fowler《重构》里的代码坏味道基线，**Spec 轴**对照来源规格核对有没有漏做或跑偏），两轴互不污染、分别汇报，本来就不做那种走过场的纯代码风格挑刺。

不过拿它跑了一阵子真实提交之后，我发现还有两个顺手就能补强的缺口：

1. **工程侧既容易顾此失彼，又不能无脑堆并行路数**。如果只靠 1 路工程子代理，往往顾不上跨仓库去翻“类似的工具函数是不是早就写过了”，也容易在复杂运行时改动里漏掉 N+1 I/O 或串行 `await`；但如果无论大小改动一律把 Quality、Reuse、Efficiency 拆成 3 路（总计 4 路），在纯文档或轻量改动上反而会造成 token 浪费、并发拖尾以及 `Duplicated Code` 重复双报。
2. **上游用三点 diff（`git diff <fixed-point>...HEAD`），只看已经提交到 `HEAD` 的内容**。可我最常想审的时机恰恰是在 `git commit` 之前，把工作区里还没提交的修改、甚至刚新建还没 `git add` 的文件一起过一遍。

所以我没有推翻上游的双轴隔离设计，而是在它上面做了两块增量增强：

- **Standards 轴采用自适应 1–2 路（总计 2–3 路并行只读子代理）**：将 **Quality**（仓库编码规范、Fowler 坏味道基线与结构清晰度，并把 `CLAUDE.md` 纳入规范检索）与 **Reuse**（diff 内重复逻辑，以及对新增 helper/组件强制跨仓库检索并显式交代核查结论）合并为同一路，消除重复双报；纯文档、配置或轻量改动默认走 **2 路**（1 路 Standards + 1 路 Spec），遇到涉及 I/O、并发异步、数据处理或前端状态渲染的较复杂运行时代码改动时，由主代理按需单独拆出 **Efficiency** 子代理升至 **3 路**。汇总时先在 Standards 轴内去重、过滤低价值误报，依然严格保持与 **Spec 轴**分开汇报，不跨轴合并重排，全程只读不改文件。
- **Diff 入口扩展到工作区**：改成 `git diff --merge-base <fixed-point>` 搭配 `git ls-files --others --exclude-standard`，未提交改动和未追踪新文件一次全包进来。

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TB
    Input["输入：git diff --merge-base + 未追踪文件 + 规范文档/Spec"] --> S1
    Input -->|"复杂运行时改动按需拆出"| S2
    Input --> P1

    subgraph Standards["Standards 轴 (自适应 1-2 路只读子代理)"]
        S1["Quality & Reuse\n(仓库规范 + Fowler 坏味道 + 强制跨仓复用检索)"]
        S2["Efficiency (按需)\n(N+1 I/O / 批处理 / 并发 / 重渲染)"]
    end

    subgraph SpecAxis["Spec 轴 (独立只读子代理)"]
        P1["Spec\n(漏做 / 跑偏 / 过度实现)"]
    end

    S1 --> Agg["轴内聚合去重 + 过滤低价值误报"]
    S2 --> Agg

    Agg --> Out["双轴分开输出报告\n(不跨轴重排、全程只读不改文件)"]
    P1 --> Out
```

改完后在 `git commit` 前跑一轮，最实用的变化就是它经常能顺手揪出“另一个目录早有现成 helper 可以复用”或者循环里串行 `await` 这类以前单路容易放过去的问题。

---

## 改造三：按体量划清 `/implement` 与 `/implement-spec`，顺手升级 `/research`

这块主要做了两件事，都是为了让流程和任务体量匹配，不该重的时候不重，该稳的时候不乱。

### 1. `/implement` 和 `/implement-spec` 各管一摊

以前用起来偶尔会纠结：一个普通需求要不要上 `/implement-spec`？后来想明白了，边界其实很清晰：

- **一个 PR 就能审完的常规需求，直接走 `/implement`**。单分支、跑 `/tdd`、提交前跑 `/code-review`，一个 PR 搞定，零多代理编排开销。
- **需要调用 `/implement-spec` 的，前提就是这个 spec 已经重到必须拆成多工单任务图、靠多子代理并行推进**。

到了这个体量，上游原本“所有工单本地直合集成分支、最后只开一个巨型集成 PR”的做法就显得太粗了。所以我给 `/implement-spec` 保留了本地/离线无 PR 路径的同时，按渐进披露原则把 PR 模式细则独立拆进 `PR-MODE.md`（本地模式零加载），形成一套精简的**两层 PR 模式（Ticket PR → Spec 分支 → Spec PR）**，且保持完全通用，不绑死任何特定仓库的 CI 或评审工具：

- 每张工单在独立 worktree 走完 TDD、合入最新 Spec 分支并确认本地验证通过后，一次性 push 并直接开 Ready **Ticket PR**（`base = Spec 分支`，标题带上工单号锚点），避免中途半成品提交反复触发远端检查。
- Spec 分支统一命名 `spec/<slug>`，首个提交为 spec 文档快照（`.agents/specs/<slug>/spec.md`）；编排代理随即创建唯一 Draft **Spec PR**（指向默认分支、保留 `Closes` 关键词）作为进度看板，Spec PR 自身不参与评审，仓库可按 `spec/` 前缀跳过评审。合并子代理严格串行合入（仅在存在冲突或分支保护要求 up-to-date 时先同步再等基础检查，不等慢速异步远端评审），经平台 PR 合并（默认优先 squash，遵循仓库默认策略）后立刻 `fetch` 并快进本地 Spec 分支，并更新 Spec PR 看板正文对应行；后续 frontier 直接由静态依赖图与本地 `git log` 推导，不依赖易受上下文压缩影响的内存账本。
- 全部工单合完后，在 Spec 分支跑一次 `/code-review`；`code-review` 一完成就把 Standards 与 Spec 两轴报告原样评论到 Spec PR，若有修复再补一条短评论链接 Closing PR 与已解决项。核实 `code-review` 与已完成远端评审里的 findings 后由单个全新修复子代理本地验证；PR 模式下开 **Closing PR**（`base = Spec 分支`，正文 `Refs #n`）并由 fresh merger 按同样平台合并序列合入，不等待其自身异步评审，其 findings 留待下一轮 `/implement-spec`。收口修复落地后，对所有已合并 **Ticket PR** 的异步评审状态只检查一次，不轮询、不等待；全部结束且完整覆盖（或仓库无异步远端评审）才转 Ready，否则保持 Draft 并逐项列出未完成 PR，交由用户后续等待与修复；最终重写 **Spec PR** 正文（固定六块 + 逐行评审提示）。
- 顺手在 `/setup-matt-pocock-skills` 的 GitHub/GitLab/Local 模板里补齐了 `Close work through PRs: yes/no` 显式字段（与 `/triage` 专属的 `PRs as a request surface` 彻底解耦），防止代理在远程仓库上误判回本地模式。

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    T1["工单 worktree A\n(/tdd + 本地验证)"] --> PR1["Ready Ticket PR #1\n(base = Spec 分支，标题含工单号)"]
    T2["工单 worktree B\n(/tdd + 本地验证)"] --> PR2["Ready Ticket PR #2\n(base = Spec 分支，标题含工单号)"]
    PR1 -->|"串行基础检查 → 平台 squash 合并\n立即 fetch 快进本地 Spec 分支"| Int["Spec 分支\n(git log 即 frontier 事实源)"]
    PR2 -->|"串行基础检查 → 平台 squash 合并\n立即 fetch 快进本地 Spec 分支"| Int
    Int --> CR["Step 7: 本地 /code-review\n+ 单次检查 Ticket PR 异步评审状态"]
    CR --> Fix["单一修复子代理\n(本地验证后开 Closing PR)"]
    Fix --> SpecPR["Spec PR (base = main)\n开工即开 Draft 看板\n收口重写正文 + 评论报告 + 二元 Ready 门禁"]
```

### 2. `/research` 迁出工程目录，改为分级并行调研

上游的 `research` 原本放在 `engineering/` 下，偏向单一查询。日常里我不仅查代码库和 API 文档，也会查方案对比、社区实践这类非代码问题，于是把它迁到了 `productivity/`，改成**分级深度模式**：

- 窄问题默认单后台子代理快速查证，不浪费上下文和 token；
- 宽泛综述或多方案横评按需拆成 2–4 路并行子代理，每路设 8–12 步预算加拖尾熔断；
- 输出强制带上顶层结论和“未解决 / 分歧（Unresolved）”章节，不让代理把没查到的地方脑补圆过去；在工作区里默认落盘到 `.scratch/research/<topic>.md`，不在工作区就直接对话输出。

---

## 改造四：解决中文开发者的隐性痛点，补齐可视化讲解

这部分改动看起来零碎，但每天用的时候体感差距最大。

### 1. 全链路语言自适应与跨子代理传递

用英文 skill 最大的割裂感不是“看不懂英文”，而是**主会话里全程用中文讨论得挺顺，一派发子代理（比如 `code-review`、`implement-spec`、`research`），对方哐当吐回一大篇纯英文报告**，或者 `/to-spec`、`/to-tickets`、`/pr` 生成出来的模板清一色英文标题。

这次在仓库里统一做了四层适配：

- 在 `AGENTS.md` / `CLAUDE.md` 注入语言自适应约定，跟随当前会话或目标仓库既有文档语言输出；
- 在所有派发子代理的技能里显式传递语言要求，主会话中文，子代理也返回中文；
- `/to-spec`、`/to-tickets`、`/pr`、`/triage`、`/to-questionnaire`、`/wizard` 等产出型技能改用内联双语模板；
- 所有技能的 frontmatter 重写为简洁中文描述，源自上游的统一加 `[matt]` 前缀，方便在技能列表里一眼认出来；HTML 架构审查报告（`improve-codebase-architecture`）也做了双语标签和国内静态资源加载优化。

### 2. 修好 `/wait-what`，再配一个看图的 `/show-me`

上游的 `/wait-what` 原本硬编码了英文输出（`ASD-STE100 Simplified Technical English`），中文会话里喊一声“等等，没看懂”，它换个英文说法再讲一遍，挺出戏的。修掉英文限制之后，它会结合项目 `GLOSSARY.md` 用浅白技术中文重讲。

但有些问题不是缺背景文字，而是纯文字本身就不好懂（比如状态流转、调用链、组件层级、目录改动）。所以我从 `humanlayer/skills` 借鉴并改编了一个 **`/show-me`** 放进 `productivity/`：卡壳时随时叫它，它会挑最小清晰视图（伪代码、调用树、组件树、浅层文件树、Mermaid 图、`diff` 草图，或者 `.scratch/` 下的聚焦单页 HTML）直接把结构画出来。

举个实际效果：比如让 `/show-me` 展示我这个 fork 相比上游在目录结构上的核心增删，它不会写三段废话，而是直接给出一棵 `diff` 文件树：

```diff
 skills/
 ├── engineering/
-│   └── research/            # 迁入 productivity，改为分级并行通用调研
 │   ├── code-review/         # 升级为自适应 2-3 路并行 + 覆盖未提交改动
 │   ├── implement-spec/      # PR 模式拆出 PR-MODE.md + 两层 PR + 状态快照门禁 + 防静默降级
 │   └── ...
 ├── productivity/
+│   ├── brainstorming/       # [新增] 模糊想法开放探索前门
+│   ├── ask/                 # [新增] 严格只读的选型追问与权衡
+│   ├── show-me/             # [新增] 最小视图结构/流程可视化
+│   ├── research/            # [迁入增强] 窄问题单后台 / 宽主题 2-4 路并行
 │   └── wait-what/           # 修复英文硬编码，支持中文大白话重讲
-├── in-progress/             # 移除未定型实验目录
-└── misc/                    # 移除杂项目录
```

文字没懂叫 `/wait-what`，结构太抽象叫 `/show-me`，只想问选型不动代码叫 `/ask`，这三个配合起来非常顺手。

### 3. 仓库瘦身

顺手移除了上游 `in-progress/` 和 `misc/` 两个未定型的实验目录，插件清单、路由技能 `/ask-matt` 和 `docs/` 严格对齐 30 个正式发布技能（`engineering/` 19 个 + `productivity/` 11 个），文档间互链全部改成 GitHub 原生可解析的相对路径，不依赖外链。

---

## 坦诚聊代价与边界：什么时候别用这套东西

写到这里必须说几句实话。这套技能集不是银弹，用不好反而会觉得碍手碍脚：

1. **前期节奏会明显变慢**。直接让 AI 写代码 30 秒就能看到 diff，而走一遍 `/brainstorming` → `/to-spec` → `/to-tickets` 可能要花十几二十分钟对话。对于需求已经很明确、改三五个文件就能收工的小活，走全套流程纯属自找麻烦，直接写，或者只用 `/tdd` + `/code-review` 就够了。
2. **不要拿 `/implement-spec` 去杀鸡**。两层 PR 模式确实解决了大规格的评审和溯源问题，但它带来的流程成本（建分支、开 PR、等基础检查、合并同步）是实打实的。单 PR 能审完的需求请老老实实用 `/implement`。
3. **它替代不了你的工程判断力**。追问树里每个分支怎么拍板、深模块边界划在哪里、`/code-review` 报出来的问题哪些该修哪些是误报，最后都得靠人定。它放大的是有工程直觉的开发者，不是让你当甩手掌柜。
4. **维护 fork 本身也有克制成本**。我给自己的底线是：所有通用技能保持零业务仓库耦合，具体项目的标签名、CI 脚本、体量红线一律留在那个项目自己的 `AGENTS.md` / `CONTRIBUTING.md` 里，不往通用技能里硬塞私货，这样后面按需同步上游修复时才不会冲突到头疼。

---

## 最后

这套技能集的底子来自 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT 协议），`/show-me` 借鉴改编自 [humanlayer/skills](https://github.com/humanlayer/skills)，`/brainstorming` 改编自 Jesse Vincent 的 MIT 协议开源版本，感谢各位原作者把工程方法论沉淀得这么干净。

如果你平时也在用 Codex、GitHub Copilot、Gemini CLI、Cursor 或 Claude Code，对这套中文增强版感兴趣，可以直接去仓库翻翻源码和 `README.md`（安装方式和初始化步骤都在里面写得很清楚）：

- GitHub 仓库：[https://github.com/BanShan-Alec/skills](https://github.com/BanShan-Alec/skills)

大家平时在真实项目里是怎么约束 AI 写代码、控 PR 体量和做代码审查的？欢迎在评论区聊聊你踩过的坑和顺手的做法。
