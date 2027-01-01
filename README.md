# mattpocock-skills（中文增强版）

[![GitHub](https://img.shields.io/badge/GitHub-BanShan--Alec%2Fskills-181717?logo=github)](https://github.com/BanShan-Alec/skills)
[![Upstream](https://img.shields.io/badge/Upstream-mattpocock%2Fskills-blue?logo=github)](https://github.com/mattpocock/skills)
[![Skills](https://img.shields.io/badge/Skills-30%20promoted-brightgreen)](#技能参考)
[![License](https://img.shields.io/badge/License-MIT-yellow)](./LICENSE)

本仓库是 [mattpocock/skills](https://github.com/mattpocock/skills) 的长期维护中文增强 fork，面向实际研发场景的 AI Coding Agent 技能集（适用于 Claude Code、Codex、GitHub Copilot、Gemini CLI、Cursor 等主流工具）。

它在完整保留上游工程纪律（追问对齐、领域建模、TDD、深模块设计）的基础上，重点补齐了模糊想法前门（`/brainstorming`）、只读方案权衡提问（`/ask`）、可视化讲解（`/show-me`）、自适应 2–3 路并行代码审查（`/code-review`）以及全链路中文与双语自适应能力。

## 这个 Fork 与上游的区别

> 简而言之：本仓库保留上游的工程方法论与纪律，去掉未定型的实验目录，补全需求发散、可视化沟通与工程审查能力，并针对中文开发者和国内网络环境做了深度适配。

### 30 秒速览对比

| 维度 | 上游 `mattpocock/skills` | 本 Fork (`BanShan-Alec/skills`) |
| --- | --- | --- |
| **技能集范围** | 含 `engineering/`、`productivity/`、`in-progress/`、`misc/` | 精简为 **30 个正式发布技能**（`engineering/` 19 + `productivity/` 11），移除 `in-progress/` 与 `misc/` |
| **新增技能** | 无 | 新增 [`ask`](./skills/productivity/ask/SKILL.md)（只读提问与方案权衡）、[`brainstorming`](./skills/productivity/brainstorming/SKILL.md)（模糊想法前门）与 [`show-me`](./skills/productivity/show-me/SKILL.md)（可视化结构讲解） |
| **代码审查** | 2 路并行（Standards + Spec），偏重提交历史 | 升级为**自适应 2–3 路并行**（默认 2 路，复杂运行时改动拆出独立 `Efficiency` 升至 3 路），合并 `Quality & Reuse` 并强制跨仓复用核验，覆盖未提交修改与未追踪文件 |
| **规格实施** | 所有工单本地直合集成分支，仅开 1 个大型集成 PR | 保留离线本地路径，PR 模式采用**Ticket PR 到 Spec 分支，再到 Spec PR**两层流程（细则按需加载于 `PR-MODE.md`）：小体量评审、串行平台合并优先 squash、根据仓库事实源判断当前可开工的工单、Ticket PR 异步远端评审状态单次快照门禁、**Draft Spec PR 进度看板**与 Closing PR 收口（见[Spec PR 看板职责](#spec-pr-看板职责)） |
| **追问交互** | `grilling` 可直接调用；选项无统一字母编号；`grill-me` 直接开问 | `grilling` 设为 model-only；`grill-me` 先识别模糊想法并引导分流至 `/brainstorming`；选项统一用 `A/B/C` 编号防冲突 |
| **中文与双语支持** | 纯英文 prompt、模板与报告 | 全局语言自适应、跨子代理语言上下文传递、核心产出模板内联双语、架构 HTML 报告双语化及国内资源加载优化 |
| **元数据与检索** | 英文描述 | 简洁中文 frontmatter 描述，Matt 系列技能统一加 `[matt]` 前缀；`plugin.json` 补全中文检索关键词 |
| **文档与分发** | `aihero.dev` 外链与上游安装入口 | GitHub 原生可解析的相对链接；Codex / Copilot / Gemini CLI / `skills.sh` 均指向本仓库 |

### 1. 新增技能

- **[`ask`](./skills/productivity/ask/SKILL.md)**（置于 `productivity/` 下）：严格只读的提问与方案权衡技能（user-invoked）。当你追问「为什么不用 XX？」或提出其他求证问题时，禁止修改文件、执行副作用命令或擅自推翻既有方案；只做最小必要的只读查证，客观解释当前选型理由、备选方案优劣与副作用及切换成本，并把拍板权留给用户。
- **[`brainstorming`](./skills/productivity/brainstorming/SKILL.md)**（置于 `productivity/` 下）：同时服务软件工程与非代码想法（写作、流程、策略等）的 user-invoked 前门。它先在对话中开放探索并收敛方向，再把决策树交给 `grilling`，满足条件时联动 `domain-modeling` 记录术语与 ADR；软件工作获批后交由 `/to-spec` 与 `/to-tickets` 推进，非代码工作直接在对话中定稿，不产生冗余 design doc。
- **[`show-me`](./skills/productivity/show-me/SKILL.md)**（改编自 `humanlayer/skills`）：用最小清晰视图（伪代码、调用树、组件树、浅层文件树、Mermaid 图、`diff` 草图，或 `.scratch/` 下的聚焦 HTML 页面）把当前讨论的流程与代码结构可视化讲清楚，与偏文字补背景的 `/wait-what` 形成互补。

> **如何区分 `/ask` 与 `/wait-what`（及 `/show-me`、`/research`）？**
>
> | 你的当下状态 | 推荐技能 | 核心动作 |
> | --- | --- | --- |
> | **听懂了，但想追问选型理由或对比「为什么不用 XX」**，且不希望 Agent 动手改代码或盲目翻案 | **`/ask`** | 严格只读，讲清现状理由、备选方案优劣/副作用与切换成本，等你拍板 |
> | **没听懂上一轮内容**，被术语或跳步绕晕了 | **`/wait-what`** | 补齐缺失前提，用大白话和 `GLOSSARY.md` 术语压缩重讲 |
> | **文字太抽象**，需要看清流程、层级或代码结构 | **`/show-me`** | 用最小清晰的图、树、伪代码或 `diff` 草图做可视化呈现 |
> | **需要大范围查阅一手文档或源码**并沉淀带引用报告 | **`/research`** | 派发只读调研子代理查证一手资料，产出调研报告 |

### 2. 既有技能增强与体验打磨

- **[`code-review`](./skills/engineering/code-review/SKILL.md)**：升级为**自适应 2–3 路并行只读子代理**的双轴审查：
  - **Standards 轴**将 **Quality**（编码规范、Fowler smell 基线与结构清晰度）与 **Reuse**（diff 内重复逻辑，以及对新增 helper/组件强制跨仓库检索并显式汇报核查结论）合并为同一路，避免重复双报；纯文档、配置或轻量改动默认走 **2 路**（1 路 Standards + 1 路 Spec），涉及较复杂运行时逻辑、I/O、并发或前端状态渲染时按需拆出独立 **Efficiency** 子代理升至 **3 路**，轴内聚合去重并与 **Spec 轴**严格隔离。
  - **Diff 入口扩展**：使用 `git diff --merge-base <fixed-point>` 与 `git ls-files --others --exclude-standard`，完整覆盖工作区未提交修改和未追踪文件，不再只看已提交 commit。
- **[`grill-me`](./skills/productivity/grill-me/SKILL.md) 与 [`grilling`](./skills/productivity/grilling/SKILL.md)**：
  - `grill-me` 在调用 `grilling` 前先判断想法是否仍处于模糊阶段，若是则暂停并建议先走 `/brainstorming`（同时保留“回复继续直接进入追问”的兜底路径）。
  - `grilling` 设为 model-only（`user-invocable: false`），从 `/` 菜单隐藏，统一由 `/grill-me`、`/grill-with-docs` 等上层入口调度。
  - `brainstorming` 与 `grilling` 的固定选项统一改用大写字母编号（`A.`、`B.`、`C.`），避免与问题编号（`Q1`、`Q2`）混淆，也方便直接回复字母作答。
- **[`improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md)**：HTML 架构审查报告完成双语标签适配并优化国内静态资源加载；守住 YAGNI 热点主线，仅在提交热点分散时优先关注缺乏测试入口（seam）的高风险核心链路，建议删除或合并浅层模块前强制全仓核验测试、配置与动态/字符串引用防误报。
- **[`wait-what`](./skills/productivity/wait-what/SKILL.md)**：修复上游硬编码为英文输出的限制，在中文会话中自动使用浅白技术中文并结合 `GLOSSARY.md` 领域术语重新讲解。
- **[`research`](./skills/productivity/research/SKILL.md)**：从 `engineering/` 迁移至 `productivity/` 覆盖代码与非代码通用调研；采用分级深度模式（窄问题默认单后台子代理，宽泛综述或多角度对比按需拆解为 2–4 路并行子代理），补齐每路 8–12 步预算、拖尾熔断、2 句话顶层结论与“未解决/分歧（Unresolved）”章节，并支持工作区落盘（默认 `.scratch/research/<topic>.md`）与无工作区对话直出自适应。
- **[`implement-spec`](./skills/engineering/implement-spec/SKILL.md)**：
  - **修改缘由**：上游版本把所有工单分支在本地直接合并进集成分支，最后只对外开一个汇集全部改动的大型集成 PR，评审无法逐工单覆盖，也缺乏单工单级提交溯源。
  - **改动与收益**：完整保留本地/离线无 PR 路径与零仓库耦合，PR 模式改为 **Ticket PR → Spec 分支 → Spec PR** 两层流程，并新增 **Closing PR** 承载经评审的收口修复：支持异常/歧义前向确认与 `spec/<slug>` 断点续跑、并行 implementer 编码纪律（复用优先且不削减安全底线）、禁止 `force push` 保护行内评论锚点、仓库决策账本优先 + 行内 `reviewThreads` 按需回写/分角色 Resolve（人类驳回保持 OPEN）、收尾 1-2 行未检项与风险声明，以及以已合并 Ticket PR 异步评审状态单次快照作为 Ready 门禁。完整工作流、三类 PR 状态机与 Spec PR 看板职责见 [implement-spec 工作流与三类 PR 状态机](#implement-spec-工作流与三类-pr-状态机)。
- **[`handoff`](./skills/productivity/handoff/SKILL.md)**：传参调用（`/handoff <目标>`）直接生成交接文档不打断；裸调用且下一轮目标或交接去向不明确时，先问最多 1 轮极简问题（聚焦目标 + 受众/去向，附带推导出的默认推荐值，支持回复「默认」立刻生成），面向人类同事时自动省略 Agent 专属的 `suggested skills` 调用指令。
- **[`ask-matt`](./skills/engineering/ask-matt/SKILL.md)**：同步更新路由图谱，纳入 `ask`、`brainstorming`、`show-me` 与新版 `code-review`、`implement-spec`、`research`，并明确区分 `brainstorming`、`grill-me`、`grill-with-docs` 以及 `ask`、`wait-what`、`show-me` 的适用边界。

### 3. 全局中文友好度与双语自适应

- **全局语言自适应**：在 `AGENTS.md` / `CLAUDE.md` 中注入语言自适应规范，使 Agent 跟随用户对话语言或目标仓库既有文档语言输出，不强行切回英文。
- **跨子代理语言上下文传递**：在派发子代理（Subagent）的技能（如 `code-review`、`implement-spec`、`research`）中显式传递语言要求，避免主会话使用中文、子代理返回英文报告的割裂感。
- **核心模板内联双语**：`/to-spec`、`/to-tickets`、`/pr`、`/triage`、`/to-questionnaire`、`/wizard` 等产出型技能直接采用内联双语结构，在不破坏原有执行逻辑的前提下提升中文可读性。
- **中文描述与检索优化**：所有技能 frontmatter 均已重写为简洁中文描述，源自上游的技能带 `[matt]` 前缀以便区分；`.claude-plugin/plugin.json` 补全了中文检索关键词。

### 4. 仓库精简与分发调整

- 移除上游 `in-progress/` 与 `misc/` 两个实验性目录，插件清单（`.claude-plugin/plugin.json`）与文档体系严格对齐 30 个正式发布技能（`deprecated/` 不进入日常分发）。
- 仓库内文档（`docs/`）与 `README.md` 之间的技能互链全部替换为 GitHub 原生可解析的相对路径，不再依赖上游 `aihero.dev` 外链。
- Codex、GitHub Copilot、Gemini CLI 与 `skills.sh` 安装入口均已指向 `BanShan-Alec/skills`。

## 核心理念与典型工作流

这套技能集不追求像 GSD、BMAD 或 Spec-Kit 那样“接管整个开发流程”，而是保持**小体积、低耦合、可组合、模型无关**。它围绕四项基础工程实践组织日常研发：

1. **先追问对齐，再动代码**：用 `/brainstorming`、`/grill-me` 或 `/grill-with-docs` 在写代码前把决策树追问透，消除人机目标偏差。
2. **沉淀共享领域语言**：通过 `domain-modeling` 将术语与难逆转的架构决策就地写入 `GLOSSARY.md` 和 ADR，降低跨会话沟通成本与 token 消耗。
3. **建立可靠的运行反馈回路**：借助 `/tdd`（red-green-refactor）与 `/diagnosing-bugs`（先构建必现红测再定位），让 Agent 靠真实运行结果收敛而不是盲写。
4. **持续抑制代码熵增**：在 `/to-spec` 阶段评估受影响模块，并定期用 `/improve-codebase-architecture` 扫描代码库中的“深模块”重构机会。

常见研发主链路与辅助技能的协作关系如下：

```mermaid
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
        Ask["/ask [新增] (只读追问理由与方案优劣/副作用)"]
        Show["/show-me [新增] (结构/流程可视化讲解)"]
        Wait["/wait-what [增强] (补背景并换大白话重讲)"]
        Debug["/diagnosing-bugs (复杂故障与性能回归诊断)"]
    end
```

### 术语说明：`/to-spec` 中的「测试入口（seam）」

在 `/to-spec` 这一步，Agent 让你确认 **测试入口（seam）** 是否合理，其实是在问：**“这个功能，我们打算站在哪一层（哪个公开入口）来写测试做验收？”**（英文原词为 `seam`，请勿按字面直译为“接缝”）。确认测试入口时遵循以下三条原则：

- **优先用现有的测试入口（seam）**：尽量沿用项目里本来就有的公开入口（例如现有的 HTTP API、CLI 命令或某个现成的 Service 公开方法）来测试，不要动不动为了测试新造抽象层。
- **选尽量高层的测试入口（seam）**：尽量从更外层做黑盒测试（例如直接测 API 入口或顶层用例函数），而不是拆开去测一堆内部私有函数，这样以后重构内部代码时，测试不会跟着全碎。
- **数量越少越好，理想是 1 个**：一个需求最好能通过同一个公开入口测完整条链路，而不是散落在四五个内部模块里各写一堆零碎测试。

## implement-spec 工作流与三类 PR 状态机

### 简介

`implement-spec` 面向已经拆成多工单任务图、需要多个 subagent 并行推进的较重 spec。单个 PR 就能评审完的常规需求直接走 `/implement`；只有需要按工单拆分并行实现、而且每张工单都值得单独评审时，才用它。

整个运行由主会话里的**编排 agent**（Orchestrator）负责：它读 spec 和工单、决定运行模式、找出当前可开工的工单，再把实现、合并、修复分别派给独立上下文的 **subagent**。全部工单完成后的统一评审与修复，下文简称**收口**。

PR 模式由 `docs/agents/issue-tracker.md` 里的 `Close work through PRs: yes` 开启，或者由用户明确要求 PR。此时流程分两层：**Ticket PR → Spec 分支 → Spec PR**，收口修复另开 **Closing PR**。本地或离线模式不产生 PR，工单直接本地合入 Spec 分支，收口修复也直接提交。

### 核心流程概览

1. **读 spec 和工单，确定模式与新跑/续跑**：编排 agent 读 spec、工单和仓库约定，确定 PR 模式或本地模式（PR 模式下加载 `PR-MODE.md`），并检查 `spec/<slug>` 与 Spec PR 是否已存在；一切明确时直接开跑，仅在出现歧义或异常（如多个相似 `spec/` 分支、多工单全平疑似漏阻塞边、或模式配置缺失）时用 2-3 行摘要停下来向用户确认。
2. **准备 Spec 分支与 Draft Spec PR（支持断点续跑）**：新跑时创建 `spec/<slug>` 分支并以 `.agents/specs/<slug>/spec.md` 为首个提交，PR 模式下立即推送并开 Draft Spec PR；续跑时直接复用已有 Spec 分支与 Spec PR，跳过建分支与首提交，若全部工单已合入则直接跳至第 5 步收口。
3. **并行实现当前可开工的工单**：所有阻塞工单都已合入的工单，就是当前可开工的工单；编排 agent 给每张这样的工单派一个全新 subagent，在独立 worktree 里走 `/tdd`（优先复用仓库已有实现/自有组件/标准库/已装依赖，不造未要求抽象或新包，不削减边界校验与安全性），用普通 merge 提交同步 Spec 分支 tip（禁止 `force push`，保护行内评论锚点）并完成本地验证后开 Ready Ticket PR。
4. **逐个合并 Ticket PR**：每个 Ticket PR 由一个全新 subagent 串行合入 Spec 分支（冲突同步同样禁止 rebase / force push）；每次合并后快进本地 Spec 分支，并更新 Spec PR 看板对应行。
5. **统一跑 `/code-review`、修问题并沉淀决策账本**：全部工单落地后，编排 agent 在 Spec 分支跑一次 `/code-review`，并收集尚未记入仓库决策账本的异步评审发现；报告立刻评论到 Spec PR，核实后的问题由一个全新修复 subagent 经 Closing PR 合入；修复与驳回结论优先写入仓库既有决策账本（如 Spec PR 汇总评论），聚合型 summary 评论不回原 Ticket PR 刷屏，仅当存在真实未解决的行内 `reviewThreads` 时才回复并分角色 Resolve（已修复与 bot 驳回 Resolve，**人类驳回保持 OPEN**）。
6. **检查异步评审状态，决定 Spec PR 是否 Ready**：收口修复与账本沉淀完成后，编排 agent 对所有已合并 Ticket PR 的异步远端评审（Asynchronous remote review）状态只检查一次，按门禁（Spec PR 能否转 Ready 的条件）决定 Spec PR 转 Ready 还是保持 Draft，并在最终汇报末尾用 1-2 行交代未检查项与已知风险。本地模式到 Spec 分支就结束。

### 三类 PR 状态机

先区分两种东西：「排队中 / 进行中 / 已完成」是 Ticket PR 上异步评审任务或 check 的运行状态，不是 PR 的状态；PR 本身只有 open、Draft、Ready、Merged 这类平台状态。

#### Ticket PR（base = Spec 分支）

- 实现 subagent 本地验证通过后创建，创建时就是 Ready，没有中途 Draft；它只等仓库要求的基线检查，不等慢速异步评审。
- 同步 Spec 分支与推送修复一律使用普通 merge commit 和普通 `git push`（**禁止 `force push`**），保护行内评审评论锚点。
- 基线检查通过后由合并 subagent 串行 squash 合入，状态变为 Merged；随后本地 Spec 分支 fast-forward，看板对应行更新。
- 它身上的异步评审独立运行（排队中 → 进行中 → 已完成），不阻塞合并，只作为收口状态快照的输入。
- 合入不会关闭工单 issue（base 不是默认分支），这些 issue 要等 Spec PR 合入默认分支时才统一关闭。

#### Closing PR（base = Spec 分支）

- 只有存在已核实问题（来自 `code-review` 或尚未记入仓库决策账本的已完成远端评审）时才创建，创建时就是 Ready；没有已核实问题就没有这个 PR。
- 修复 subagent 本地验证通过后以普通 commit 推送创建（禁止 `force push`），由全新合并 subagent 按与 Ticket PR 相同的序列合入：只等基线检查、优先 squash、合并后快进本地 Spec 分支，最终变为 Merged。
- 它自身的异步评审独立运行，不阻塞合并，也不计入 Spec PR 门禁，findings 留给下一轮 `/implement-spec`。

#### Spec PR（base = 默认分支）

- Spec 分支首个提交后，编排 agent 创建 Draft Spec PR（续跑时直接复用已有 Spec PR，不重复开 PR）；整个运行期它都保持 Draft 作为进度看板，随每个 Ticket PR 合入更新，收口时重写正文并贴 `code-review` 报告评论。
- 门禁满足时（所有已合并 Ticket PR 的异步评审都已结束且完整覆盖，或仓库没有异步评审）转为 Ready；仍有 PR 在排队、进行中、失败或部分覆盖时保持 Draft，并逐项列出。
- 用户决定合并后，closing keywords 在合入默认分支时统一关闭 spec 与全部子工单。
- Spec PR 自身不评审：不等待异步评审，也不要求逐行人工评审；仓库可以按 `spec/` 前缀让评审 bot 或 CI 跳过该分支。

### 评审与门禁边界

- 逐行评审发生在 Ticket PR 与 Closing PR；Spec PR 只是看板，不需要逐行审。
- 只有已合并 Ticket PR 的异步评审参与 Spec PR 门禁；Closing PR 与 Spec PR 自身的异步评审都不计入。
- 异步评审状态只检查一次，不轮询也不等待；收口时已完成的 findings 在本轮核实，修复与驳回结论优先写入仓库既有决策账本（如 Spec PR 汇总评论），聚合型 summary 评论不回原已合并 Ticket PR 刷屏，仅当存在真实未解决的行内 `reviewThreads` 时才回复并分角色 Resolve（已修复与 bot 驳回 Resolve，人类驳回保持 OPEN）；未完成评审的 findings 留给用户后续处理。

### Spec PR 看板职责

Spec PR 在运行期就是整份 spec 的进度看板，不是逐行评审对象。它开工即开 Draft，随 Ticket PR 合入更新，收口时重写正文并按异步评审状态快照决定 Ready 或 Draft；自身不评审，逐行评审在 Ticket PR 与 Closing PR。

```mermaid
flowchart LR
    Seed["Spec 分支首个提交\nspec 文档快照"] --> Draft["Draft Spec PR\n进度看板（自身不评审）"]
    Draft -->|"Ticket PR 合入\nmerger 更新对应行"| Board["看板更新\n工单 checklist + Ticket PR 链接"]
    Board -->|"全部工单落地"| Close["收口重写正文\n六块信息 + 逐行评审提示"]
    Close -->|"code-review 报告评论\n必要时 Closing PR 合入"| Gate{"已合并 Ticket PR\n异步评审状态快照"}
    Gate -->|"全部完成且完整覆盖"| Ready["转 Ready\n交由你决定合并"]
    Gate -->|"仍有排队/进行中/失败/部分覆盖"| Stay["保持 Draft\n逐项列出未完成 PR"]
```

| 看板信息 | 你应该关注什么 |
| --- | --- |
| 一句话目标与 spec 链接 | 这次要做的事，以及完整规格文档在哪 |
| 工单 checklist（工单号、标题、Ticket PR 链接、合入状态） | 哪些工单已落地；逐张工单的改动去哪个 Ticket PR 看 |
| Closing PR 链接与评审状态 | 收口修复在哪、它的评审是否已完成（未完成或未声明不影响合并） |
| 各 Ticket PR 异步评审状态 | 每个已合并 Ticket PR 当前是排队中、进行中、已完成完整覆盖、失败还是部分覆盖；未完成的会逐项列出，交由你后续等待与修复 |
| `code-review` 报告链接或摘要 | 整份 Spec 分支的 Standards 与 Spec 两轴审查结论，完整报告在 PR 评论里 |
| 关闭关键词 | 合并后会自动关闭 spec 与全部子工单 |

- **Spec PR 自身不评审**：不等待异步评审，不要求逐行人工评审，最终是否合并由你决定；仓库可按 `spec/` 前缀让评审 bot 或 CI 跳过该分支。
- **逐行评审在 Ticket PR 与 Closing PR**：只有已合并 Ticket PR 的异步评审参与 Spec PR 门禁，Closing PR 与 Spec PR 自身的异步评审不计入；Closing PR 的评审不阻塞合并，其 findings 留给下一轮 `/implement-spec`；快照时仍未完成的评审 findings 也由你后续处理。
- **例外**：没有已核实问题时不开 Closing PR，正文对应项写 `none`；本地模式没有 Spec PR 看板，工单直接本地合并进 Spec 分支。

## 安装与初始化

> [!IMPORTANT]
> 1. **二选一原则**：插件方式支持自动更新，`skills.sh` 会把可编辑副本复制到本地并需手动更新。同一个 Agent 请只选一种安装方式，否则每个技能会出现两次。
> 2. **注意区分上游与本 Fork**：Claude Code 官方 marketplace 命令安装的是**上游英文版 `mattpocock/skills`**。若要使用本中文增强版 fork，请使用下方的 **Codex / Copilot / Gemini CLI / `skills.sh`** 路线，或直接 clone 本仓库后运行 `scripts/link-skills.sh`。

### 1. 获取技能

<details>
<summary><strong>Claude Code</strong>（官方市场安装上游版，自动更新）</summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。这条路线安装的是官方 marketplace 里的上游插件。若要在 Claude Code 中使用本 fork，请使用下方的“从源码 Clone 软链”或 `skills.sh` 路线。

</details>

<details>
<summary><strong>Codex</strong>（安装本 Fork，启动时自动更新）</summary>

```bash
codex plugin marketplace add BanShan-Alec/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code，安装本 Fork）</summary>

```bash
copilot plugin marketplace add BanShan-Alec/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，一次性把下面内容加到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "BanShan-Alec/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 里运行 **Chat: Install Plugin From Source**，输入 `https://github.com/BanShan-Alec/skills`。它每天自动更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（安装本 Fork，手动更新）</summary>

```bash
gemini skills install https://github.com/BanShan-Alec/skills.git --path skills/engineering
gemini skills install https://github.com/BanShan-Alec/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>任何其他 agent，或需要可编辑文件（skills.sh）</strong>（手动更新）</summary>

```bash
npx skills@latest add BanShan-Alec/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装器询问要装哪些技能时，记得包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`，再运行一次 `add` 来获取新技能。

</details>

<details>
<summary><strong>从源码 Clone 软链（推荐给直接维护或定制本 Fork 的开发者）</strong></summary>

仓库自带 [`scripts/link-skills.sh`](./scripts/link-skills.sh)，会将所有非 `deprecated/` 技能软链到 `~/.claude/skills` 与 `~/.agents/skills`：

```bash
git clone https://github.com/BanShan-Alec/skills.git
cd skills
bash scripts/link-skills.sh
```

之后只需 `git pull` 即可同步已有技能的更新；若新增或重命名了技能，重新执行一次 `bash scripts/link-skills.sh` 即可（Windows 环境可在 Git Bash 下运行）。

</details>

### 2. 初始化仓库（运行 `/setup-matt-pocock-skills`）

在你的 Agent 中，针对每个需要接入工程技能的项目运行一次 `/setup-matt-pocock-skills`，它会引导完成三项配置：

- 选择使用的 issue tracker（GitHub、GitLab、本地 `.scratch/` 文件，或其他自定义方式）
- 配置 triage 工单时使用的标签集（供 `/triage` 使用）
- 指定领域文档与架构决策记录（`GLOSSARY.md` / ADR）的存放布局

## 技能参考

技能按调用权限分为两类：**User-invoked** 技能仅在用户显式输入时触发（例如 `/grill-me`），负责编排流程；**Model-invoked** 技能可由用户触发，也可在任务匹配时由模型自动调用，承载可复用的工程纪律（其中 `grilling` 为 model-only，隐藏于 `/` 菜单，由外层入口统一调度）。User-invoked 技能可以调用 model-invoked 技能，但不会越权直接调用另一个 user-invoked 技能。

下表中的 `[新增]` 表示本 fork 新增技能，`[增强]` 表示本 fork 对工作流或交互做了重点增强（其余产出型技能亦已完成双语自适应）：

### Engineering

日常软件工程与代码库维护技能（共 19 个）。

**User-invoked**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)** `[增强]`：不知道该用哪个技能或流程时帮你做选择，作为本仓库全部 user-invoked 技能的路由器，已同步纳入 `ask`、`brainstorming`、`show-me` 与新版 `code-review`、`implement-spec`、`research`。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：追问式会话，在对齐方案的同时构建项目领域模型，打磨术语并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让外部传入的 issue 经过 triage 角色的状态机，整理成 Agent 可直接执行的工单。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** `[增强]`：扫描代码库中的深模块加深机会（守住 YAGNI 热点主线，热点分散时优先看缺乏测试入口的高风险核心链路，删除/合并前全仓核验动态与配置引用），生成支持双语标签与国内静态资源加载优化的可视化 HTML 报告，再对选中的候选机会逐一追问。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为当前仓库初始化工程技能配置（issue tracker、triage 标签、领域文档布局），每个仓库首次使用前运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话整理成结构化 spec 并发布到 issue tracker（内联双语模板）。不再重复访谈，只归纳已确认的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把计划、spec 或对话拆成一组 tracer-bullet 工单（内联双语模板），明确声明阻塞关系，支持本地文件或 issue tracker 原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：按 spec 或工单单步实现工作，在预先约定的测试入口（seam）上驱动 `/tdd`（优先复用仓库已有实现与依赖且不削减边界校验与安全性），并在提交前以 `/code-review` 收尾、末尾附 1-2 行未检项与风险声明；适合单 PR 即可评审交付的常规需求。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)** `[增强]`：适合需要拆成多工单任务图并行推进的较重 spec；在单个 **Spec branch**（`spec/<slug>`）上按仓库事实源判断当前可开工的工单并并行运行实现 subagent（支持异常/歧义确认、断点续跑、复用优先编码纪律与禁止 `force push`），PR 模式细则拆入 `PR-MODE.md`：开工即以 spec 文档快照首个提交开启 Draft **Spec PR** 作为进度看板（自身不评审），逐工单 **Ticket PR** 串行合入并更新看板，收口阶段由 **Closing PR** 承载经评审的修复并经平台合并，修复与驳回结论优先写入仓库决策账本（行内 `reviewThreads` 仅在存在时回写并分角色 Resolve），`code-review` 报告在 Step 7 即时评论到 **Spec PR**，按已合并 **Ticket PR** 异步评审状态的单次快照门禁决定 **Spec PR** 是否 Ready，末尾附 1-2 行未检项与风险声明；离线模式保留本地合并路径。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：将超过单次会话上下文容量的大型模糊工作规划为 issue tracker 上的决策工单地图，逐个消解不确定性，直到实现路径清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话结束后复盘并按严重程度提出改进 Agent 环境的建议（导航指针、自动化检查、编码规范、steering 文件与工具链）。

**Model-invoked**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一次性原型来回答设计问题：针对状态或逻辑问题输出单个可分享的 HTML 文件，或在同一路由内构建可切换的多个 UI 变体。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 与性能回归的分阶段诊断循环：先建立能稳定复现的红测反馈回路，再最小化、假设、插桩、修复并补齐回归测试。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：基于 red-green-refactor 循环的测试驱动开发纪律，每次推进一个纵向切片，聚焦行为接口而非实现细节。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目领域模型，对照 glossary 质疑模糊术语，用边界场景压力测试，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享纪律与词汇表，把复杂行为隐藏在小接口与清晰测试入口（seam）之后，确保通过接口可测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)** `[增强]`：从指定基线（含未提交修改与未追踪文件）做只读双轴审查：**Standards**（合并检查 Quality 与 Fowler smell 基线及跨仓库工具复用，复杂运行时改动按需拆出独立 Efficiency 子代理，轴内聚合去重）和 **Spec**（是否忠实实现来源 issue/spec），自适应 2–3 路并行 subagent 互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：规范 Pull Request 正文结构（内联双语）：用最小可视化摘要讲清改动，附上改动前后运行证据，并给出 merge 风险判断（单向门/双向门及影响半径）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成交互式 bash 向导（双语注释与提示），引导人类完成只有人能处理的步骤（基础设施配置、凭据与 CI secret 注入、第三方控制台操作或一次性迁移）。

### Productivity

通用思考、沟通与工作流工具，不局限于代码场景（共 11 个）。

**User-invoked**

- **[ask](./skills/productivity/ask/SKILL.md)** `[新增]`：只读提问与方案权衡。当你追问「为什么不用 XX？」或核对选型理由时，严禁修改文件或擅自推翻当前方案，客观分析现状理由、备选方案优劣与副作用及切换成本，把拍板权留给用户（与「没听懂求补背景重讲」的 `/wait-what` 互补）。
- **[brainstorming](./skills/productivity/brainstorming/SKILL.md)** `[新增]`：在对话中把模糊想法（代码或非代码）打磨成已批准的设计；支持固定大写字母选项作答，软件工作获批后交给 `/to-spec` 与 `/to-tickets`。
- **[grill-me](./skills/productivity/grill-me/SKILL.md)** `[增强]`：围绕已有计划或设计持续追问直到决策树收敛；若检测到想法仍很模糊，会先建议改用 `/brainstorming`（也支持回复继续直接追问）。
- **[handoff](./skills/productivity/handoff/SKILL.md)** `[增强]`：将当前会话上下文压缩为交接文档，便于另起干净会话或交给另一个 Agent/同事接着推进；传参直出，裸调用且目标或去向不明时先问最多 1 轮极简问题（带默认推荐值），面向人类同事省略 Agent 技能指令。
- **[show-me](./skills/productivity/show-me/SKILL.md)** `[新增]`：使用精简伪代码、调用树、组件树、浅层文件树、Mermaid 图、`diff` 草图或 `.scratch/` 下的聚焦 HTML 页面把当前讨论的流程与结构可视化讲清楚，与偏文字补背景的 `/wait-what` 互补。
- **[teach](./skills/productivity/teach/SKILL.md)**：以当前目录作为有状态练习空间，跨多次会话系统性教授用户一项新技能或技术概念。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把无法独自拍板的决策整理成 Markdown 问卷（内联双语），交给唯一能回答的人异步填写或会议对齐。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)** `[增强]`：当你没看懂上一轮输出时立刻触发，Agent 会补齐缺失上下文，严格跟随当前会话语言（中文会话使用浅白技术中文）并结合 `GLOSSARY.md` 术语重新讲解。

**Model-invoked**

- **[grilling](./skills/productivity/grilling/SKILL.md)** `[增强]`：围绕计划、决策或想法按设计树分轮追问的底层原语（model-only，`user-invocable: false`），固定选项统一采用 `A/B/C` 大写字母编号防止与题号冲突，供 `grill-me`、`grill-with-docs`、`brainstorming`、`triage`、`wayfinder` 与 `improve-codebase-architecture` 调用。
- **[research](./skills/productivity/research/SKILL.md)** `[增强]`：针对代码或非代码问题查证高可信一手资料并输出带引用的调研报告，支持单点后台快速查证与宽泛主题分级并行调研，自适应工作区落盘或对话直出。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：编写面向 Agent 的指令文档规范，适用于 `SKILL.md`、`AGENTS.md` / `CLAUDE.md` 以及按指针读取的工程参考文档。

## 维护说明与致谢

- **维护方式**：本仓库作为作者日常使用的增强型 fork 长期维护，采用独立版本节奏演进（变更记录见 [CHANGELOG.md](./CHANGELOG.md)），并按需同步上游核心修复与特性。发现问题或有改进建议欢迎提交 Issue 或 PR。
- **致谢**：
  - [mattpocock/skills](https://github.com/mattpocock/skills)：上游原仓库，提供了整套工程技能体系、工作流编排与核心方法论（MIT License）。
  - [humanlayer/skills](https://github.com/humanlayer/skills)：`show-me` 可视化讲解技能的灵感与原始实现来源。
