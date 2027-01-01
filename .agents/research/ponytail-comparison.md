# Ponytail 深度调研与 `BanShan-Alec/skills` 优化借鉴报告

> **调研日期**：2026-12-31
> **调研对象**：[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（MIT License，v5.4 系列，223k+ Stars）与本仓库 [BanShan-Alec/skills](../../README.md)（v1.5.14，30 个正式技能）
> **调研方法**：3 路并行只读调研子代理，全部结论基于两仓库一手源码核验。

## 顶层结论（Top-line Summary）

`DietrichGebert/ponytail` 与本仓库在「反过度工程、读全上下文再动手、独立子代理审查、面向测试与运行反馈」的底层工程哲学高度同源，但产品形态明显互补：Ponytail 是以「1 条常驻极简编码规则 + 运行时 Hook 注入 + 量化评测」为核心的**编码纪律层**，而本仓库是以「30 个按需触发、低耦合技能」为核心的**研发全流程编排层**。最值得本仓库直接吸收的并非它的运行时 Hook 或多宿主重型适配，而是它在 **审查输出与证据门槛（`code-review`）、代码级债务契约（`shortcut:`）、PR 多轮收敛与人机线程礼仪（`implement` / `implement-spec`）、可操作的反过度工程决策阶梯（`codebase-design`）以及 CI 一致性守卫脚本** 上的高性价比工程细节。

---

## 一、两仓库定位对比与相似之处

### 1. 架构定位对比

| 维度 | `DietrichGebert/ponytail` | `BanShan-Alec/skills`（本仓库） |
| --- | --- | --- |
| **核心形态** | 1 个常驻全局人设技能 + 5 个辅助技能 + 1 个端到端 PR 编排器 + 多宿主运行时 Hook 与状态栏 UI（[README.md](https://github.com/DietrichGebert/ponytail/blob/main/README.md#L11-L164)） | 30 个纯 Markdown 低耦合技能（`engineering/` 19 + `productivity/` 11），按需触发、不接管整个开发流程（[README.md](../../README.md#L20-L76)，[plugin.json](../../.claude-plugin/plugin.json#L28-L59)） |
| **覆盖生命周期** | 聚焦「写代码 -> 审查/审计 -> 债务扫描 -> 单任务到 PR」的执行中后段 | 覆盖「模糊想法发散 -> 追问对齐 -> 领域建模/ADR -> Spec/工单拆解 -> 并行 TDD 实施 -> 双轴审查 -> PR 与会话复盘」全链路（[README.md](../../README.md#L85-L104)） |
| **触发与注入机制** | 默认全会话自动激活，通过 `SessionStart` / `SubagentStart` / `UserPromptSubmit` Hook 动态注入规则与代码库符号图（[claude-codex-hooks.json](https://github.com/DietrichGebert/ponytail/blob/main/hooks/claude-codex-hooks.json#L3-L39)） | 依赖宿主原生技能发现，严格划分 User-invoked / Model-invoked / Model-only 三类权限，无运行时 Hook（[invocation.md](../invocation.md#L5-L11)） |
| **反过度工程机制** | 6 级可操作决策阶梯 + `Never cut` 红线 + `shortcut:` 注释契约（[ponytail/SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md#L23-L44)） | 深模块理论（`leverage` / `locality`）+ 删除测试 + 「2 个 adapter 才是真 seam」+ Fowler 坏味道基线（[codebase-design/SKILL.md](../../skills/engineering/codebase-design/SKILL.md#L9-L66)，[code-review/SKILL.md](../../skills/engineering/code-review/SKILL.md#L57-L59)） |
| **质量验证与度量** | 585 次无头 Agentic Benchmark（LOC、Token、成本、隐藏测试、变异测试、盲评）+ 完整单元测试 + 规则/版本防漂移 CI（[2026-10-07-agentic.md](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md#L12-L126)，[test.yml](https://github.com/DietrichGebert/ponytail/blob/main/.github/workflows/test.yml#L26-L49)） | CI 仅运行 `check-frontmatter`；无自动化测试套件与量化评测（[check.yml](../../.github/workflows/check.yml#L1-L28)，[check-frontmatter.mjs](../../scripts/check-frontmatter.mjs#L20-L38)） |

### 2. 高度相似的设计共识

1. **Fresh Context 独立审查反回声室**：两者都强制在代码审查时启动无父对话上下文的全新子代理。Ponytail 在 `ponytail-task-to-pr` 中要求每轮用无上下文子代理加载 `ponytail-review`（[ponytail-task-to-pr/SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-task-to-pr/SKILL.md#L89-L90)）；本仓库在 `AGENTS.md` 及 `code-review`、`implement-spec` 中同样强制 fresh-context 子代理（[code-review/SKILL.md](../../skills/engineering/code-review/SKILL.md#L64-L71)，[implement-spec/SKILL.md](../../skills/engineering/implement-spec/SKILL.md#L35-L46)）。
2. **复用优先与跨仓查重**：Ponytail 把「代码库已有实现」排在决策阶梯第 2 级，并编写零依赖符号映射脚本辅助复用（[ponytail/SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md#L28)，[ponytail-map.js](https://github.com/DietrichGebert/ponytail/blob/main/hooks/ponytail-map.js#L2-L107)）；本仓库 `code-review` 强制对 diff 中每个新增独立 helper/component 做全仓复用核查并显式汇报结论（[code-review/SKILL.md](../../skills/engineering/code-review/SKILL.md#L77)）。
3. **高权限写操作必须由用户显式触发，最终合并权留给人类**：Ponytail 全仓 7 个技能中唯独 `ponytail-task-to-pr` 设置了 `disable-model-invocation: true` 且禁止自动 merge（[ponytail-task-to-pr/SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-task-to-pr/SKILL.md#L7-L11)）；本仓库将所有编排型技能设为 user-invoked，且 `implement-spec` 明确将最终合并权留给人类（[invocation.md](../invocation.md#L5)，[PR-MODE.md](../../skills/engineering/implement-spec/PR-MODE.md#L16)）。
4. **Worktree 隔离并行开发**：Ponytail 的 `ponytail-task-to-pr` 通过比较 `--git-dir` 与 `--git-common-dir` 自动判断是否复用或新建 linked worktree（[ponytail-task-to-pr/SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-task-to-pr/SKILL.md#L43-L53)）；本仓库 `implement-spec` 为每个就绪工单在独立 `git worktree` 中派发实现子代理（[implement-spec/SKILL.md](../../skills/engineering/implement-spec/SKILL.md#L35-L46)）。

### 3. 逐技能对照映射

| Ponytail 技能 | 本仓库最接近的技能 | 差异与互补点 |
| --- | --- | --- |
| `ponytail`（常驻核心编码原则） | `codebase-design` + `tdd` | 本仓偏模块架构与 TDD 流程，缺少编码瞬间的「6 级最小改动阶梯」、不可削减红线与结尾透明声明 |
| `ponytail-review`（变更质量审查） | `code-review` | 本仓双轴（Standards + Spec）+ 跨仓复用核查更强；Ponytail 的跨 diff 调用方追踪、负载假设、6 维优先级、`No case, no finding` 与四段式连续编号输出更利于人类决策 |
| `ponytail-audit`（全仓质量体检） | `improve-codebase-architecture` | 本仓聚焦深模块重构与 HTML 报告 + 交互追问；Ponytail 侧重高危主链路（资金/鉴权/写数据/共享状态）体检与上限 20 条收敛 |
| `ponytail-debt`（`shortcut:` 债务账本） | 无直接对应（仅有重量级 ADR） | 本仓缺少代码行级有意折中的轻量登记与 `no-trigger` 腐烂风险扫描 |
| `ponytail-gain`（基准收益展示卡） | 无对应 | Ponytail 的「诚实边界」（禁止在活仓库伪造省了多少行/token）值得作为度量纪律参考 |
| `ponytail-help`（静态命令速查） | `ask-matt`（动态路由顾问） | 本仓 `ask-matt` 的动态决策路由与上下文卫生指导更强，但缺乏 CI 与技能清单的一致性校验 |
| `ponytail-task-to-pr`（单任务直达 PR） | `implement` + `pr` / `implement-spec` | 本仓重型多工单 spec 编排（DAG + Spec PR 看板 + 异步评审门禁）远强于 Ponytail；但 Ponytail 在单 PR 多轮审查循环、`decisions` 记忆传递、人机线程礼仪和已有 PR 续跑上更细腻 |

---

## 二、最值得借鉴的 7 大优点（按收益与契合度排序）

### 1. CI 防漂移与跨文件一致性守卫（立即可做，零理念冲突）

**Ponytail 的做法**：
- [`scripts/check-rule-copies.js`](https://github.com/DietrichGebert/ponytail/blob/main/scripts/check-rule-copies.js#L15-L67)：对 7 份跨宿主规则副本做字节级一致性比对，并对 `SKILL.md` 与 `AGENTS.md` 执行 **10 条金丝雀不变量（Canary phrases）断言**，防止精简或改写时丢掉核心约束。
- [`scripts/check-versions.js`](https://github.com/DietrichGebert/ponytail/blob/main/scripts/check-versions.js#L21-L70)：锁步校验 7 个插件清单版本号一致，并在 tag 发布时校验与 `GITHUB_REF_NAME` 一致，防止「集体过时」。
- [`.github/workflows/test.yml`](https://github.com/DietrichGebert/ponytail/blob/main/.github/workflows/test.yml#L26-L49)：每次 PR 自动跑规则校验、版本校验、单元测试与 benchmark 自检。

**本仓库的现状缺口**：
- [`.github/workflows/check.yml`](../../.github/workflows/check.yml#L1-L28) 目前仅运行 `npm run check-frontmatter`，而 [`scripts/check-frontmatter.mjs`](../../scripts/check-frontmatter.mjs#L20-L38) 只检查 YAML 语法和 `name`/`description` 非空。
- `package.json` 里已有 `check-plugin-version`（[package.json](../../package.json#L14)），却未接入 CI。
- `AGENTS.md` 里有多条高价值硬约束目前完全靠人工记忆维护，包括：`disable-model-invocation: true` 与 `agents/openai.yaml` 的同步、`.claude-plugin/plugin.json` 与 `engineering/` + `productivity/` 目录一致、`README.md` / `docs/` / `ask-matt` 与推广技能清单一致、全仓文档禁止 em-dash。

**借鉴建议**：
完全契合本仓库 `retro` 提倡的「机械错误优先做成确定性检查」（[retro/SKILL.md](../../skills/engineering/retro/SKILL.md#L16-L26)）。将上述一致性规则固化为一个 Node 校验脚本（如 `scripts/check-consistency.mjs`）并接入 `check.yml`（同时补上 `check-plugin-version`），消除文档、路由与多宿主配置漂移。

---

### 2. 升级 `/code-review` 的上下文深度、安全优先级与人类决策输出格式

**Ponytail 的做法**（[`skills/ponytail-review/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md#L12-L101)）：
1. **先理解全链路与负载假设**：不只看 diff，强制读取变更函数的调用方、被调函数、测试与 README，推断预期负载并显式写明假设（L16-L28）；强制做边界值 `+/-1` 检查且对照代码自身规则而非仅对照工单示例（L34-L36）。
2. **明确的 6 维严重度排序**：`Bug -> Risk（安全/数据丢失）-> Scale（并发/O(n^2)/共享状态）-> Missing test（一个能抓错的好测试）-> Speed -> Lean`（L12, L30-L57）。
3. **严格的证据门槛**：`No case, no finding.`（每条必须给出具体触发场景，禁止风格偏好与含糊的 "consider"，L59-L69）。
4. **为人类批量决策设计的输出格式**：跨严重度分组使用**连续全局编号**（用户可直接回复 `"fix 2 and 5"`），每条采用四段式（`What this is / Problem / Fix / If we skip it`），文末强制附 `Not checked:` 诚实列出未验证区域（L71-L101）。

**本仓库的现状缺口**：
- [`skills/engineering/code-review/SKILL.md`](../../skills/engineering/code-review/SKILL.md#L7-L108) 的双轴隔离（Standards + Spec）和跨仓复用核查非常扎实，但缺少：
  - 显式的 **Security / Data-loss（信任边界与数据丢失）** 检查条目与优先级；
  - 「跨 diff 读取调用方 + 推断预期负载」的前置约束；
  - 连续全局编号、`If we skip it` 后果说明，以及末尾 `Not checked:` 未检范围声明。

**借鉴建议**：
保留本仓库的「Standards + Spec 双轴隔离 + 自适应 2-3 路并行 + 跨仓复用核查」骨架，在 Standards 轴内吸收 Ponytail 的 **Bug/Risk 优先检视、跨 diff 调用方追踪、`No case, no finding` 证据门槛、全局连续编号、每条附跳过后果，以及文末 `Not checked:` 区块**。

---

### 3. 引入轻量代码级债务契约（`shortcut:` 注释闭环）

**Ponytail 的做法**：
- 编码时若有意识做简化折中，要求留下结构化注释：`shortcut: <the limit>, <when to upgrade>`（[`skills/ponytail/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md#L42)）。
- 审查时（`ponytail-review` / `ponytail-audit`）遇到带明确上限的 `shortcut:` 且当前负载未超限时，将其视为**已知设计决策**而非缺陷（[`ponytail-review/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md#L64-L66)）。
- 盘点时（`ponytail-debt`）用一条 `git grep` 收割所有标记，并对缺少升级触发条件的条目打上 `no-trigger` 腐烂风险标签（[`ponytail-debt/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-debt/SKILL.md#L15-L39)）。

**本仓库的现状缺口**：
- 本仓库用 `docs/adr/` 记录难以逆转的架构决策（[README.md](../../README.md#L79)），非常适合模块级/系统级决策；但对于「此处先用内存 Map，超过 1 万条再换 Redis」这类**局部、行级、有明确天花板的有意折中**，写 ADR 太重，不写又会在下次 `/code-review` 时被子代理反复误报。

**借鉴建议**：
不必新增独立技能（遵守 [`SCOPE.md`](../../SCOPE.md#L18) 的克制原则），而是把 `shortcut: <limit>, <when to upgrade>` 作为轻量约定融入现有链路：
- 在 `codebase-design` 或 `implement` 中推荐用 `shortcut:` 标记局部有意折中；
- 在 `code-review` 中识别未超限的 `shortcut:` 以减少误报；
- 在 `improve-codebase-architecture` 扫描阶段顺带用 `git grep` 汇总 `shortcut:` 与 `no-trigger` 条目纳入 HTML 报告。

---

### 4. 吸收 `ponytail-task-to-pr` 的 PR 审查循环工程细节

**Ponytail 的做法**（[`skills/ponytail-task-to-pr/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-task-to-pr/SKILL.md#L24-L173)）：
1. **反回声室的 `decisions` 记忆传递**：多轮 fresh-context 审查之间，把此前已驳回（False positive / Intended）的 `decisions` 列表传给新一轮审查子代理，既保持视角清零，又防止同一个设计决策在每轮重复拉扯（L89-L90）。
2. **严格的人机线程协作礼仪**：
   - 修复后正常追加 commit，**禁止 force push**，防止 GitHub 行内评论锚点错位（L142-L148）；
   - 区分 AI 评论与人类评论：已修复线程与 AI 审查线程自动 Resolve，但**被 AI 驳回的人类评论线程只回复理由、保持 OPEN 状态**，把关闭权留给人类（L161-L164）。
3. **基于 PR 评论的断点续跑**：直接把已有 PR 链接传给技能，即可通过单次 GraphQL 查询恢复历史 `decisions` 与轮次计数器（`round N+1`），继续收敛未决线程（L24-L30, L107-L125）。
4. **行内评论防整批拒收**：发 GitHub Review 前核对 `gh pr diff` 确保行号落在 diff 范围内，避免单条越界导致整次 Review API 失败（L91-L104）。

**本仓库的现状缺口**：
- [`implement-spec/PR-MODE.md`](../../skills/engineering/implement-spec/PR-MODE.md#L9-L52) 在多工单 DAG 编排、Draft Spec PR 看板与异步评审门禁上设计非常成熟，但 `code-review` 报告仅作为整段评论贴到 Spec PR，收口只跑一轮 Closing PR；单 PR 场景的 [`implement`](../../skills/engineering/implement/SKILL.md) 则没有内置「开 PR -> 独立审查 -> 处理评论线程 -> 收敛」的续跑机制。

**借鉴建议**：
- 在 `implement-spec/PR-MODE.md` 的收口修复和下一轮续跑中，引入 **`decisions` 驳回记忆传递** 与 **禁止 force push + 人类驳回线程保持 OPEN** 的协作规范；
- 评估在 `/implement` 或 `/pr` 的续跑场景中支持读取已有 PR 未决评论并遵循同一套人机线程礼仪，补齐「中小型单 PR 任务闭环」的体验。

---

### 5. 为 `codebase-design` / `implement` 补充「可操作的 6 级决策阶梯 + Never cut 红线 + 收尾透明声明」

**Ponytail 的做法**（[`skills/ponytail/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md#L15-L44)）：
- 把「简洁」转化为动手前 10 秒能走完的 **6 级阶梯**：是否需要存在 -> 代码库已有 -> 标准库/平台原生（自有组件优先于原生控件）-> 已安装依赖 -> 清晰单行 -> 最小可行代码。
- 用显式的 **Never cut 底线** 防止模型走极端（信任边界校验、防数据丢失、安全、无障碍、真实硬件校准、用户明示需求）。
- 强制回复末尾 1-2 行交代 **跳过了什么 / 未检查什么 / 已知风险**。Ponytail 的盲评实验显示，仅这一收尾透明习惯就让同 diff 下的回复质量盲评以 **131:89（p=0.006）** 显著胜出（[`2026-10-07-agentic.md`](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md#L112-L126)）。

**本仓库的现状缺口**：
- [`skills/engineering/codebase-design/SKILL.md`](../../skills/engineering/codebase-design/SKILL.md#L9-L66) 的深模块理论在模块边界设计上极具深度，但偏向宏观设计词汇；在具体函数/改动落地的微观瞬间，缺少「从删减到复用到最小实现」的顺序检查表和「不可削减红线」。

**借鉴建议**：
- 在 `codebase-design`（或 `implement` 的编码纪律段）中精简融入 6 级决策阶梯与 `Never cut` 底线（与「删除测试」和「2 个 adapter 才算真 seam」天然契合）；
- 在 `implement`、`implement-spec`、`code-review` 的交付收尾模板中，加入简短的「未检查项与风险声明（Not checked / Risks）」。

---

### 6. 在 `improve-codebase-architecture` 中吸收「高危主链路优先 + 收敛上限」思路

**Ponytail 的做法**（[`skills/ponytail-audit/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-audit/SKILL.md#L16-L97)）：
- 大仓库不平铺扫描，先读入口点与构建/部署配置，端到端追踪**出错代价最高的主链路**（用户输入、资金、鉴权、写数据、后台任务、跨进程共享状态），明确声明未读区域；
- 判定死代码前强制全树 `grep`（含测试、fixtures、配置与动态/字符串引用）；
- 硬性上限 **最多输出 20 条发现** 并写明略去数量，避免长报告导致决策疲劳。

**本仓库的现状**：
- [`skills/engineering/improve-codebase-architecture/SKILL.md`](../../skills/engineering/improve-codebase-architecture/SKILL.md#L21-L72) 已经具备通过 `git log` 锁定高频热点的 YAGNI 定界，但在「安全/数据高危主链路」与「死代码字符串引用防误删」方面可以补强。

**借鉴建议**：
在 `improve-codebase-architecture` 的探索提示词中，将「高危主链路」作为 `git log` 热点之外的第二条优先探索线索，并加入「删减前检查动态/配置引用」与「顺带扫描 `shortcut:` 债务」的指令。

---

### 7. 借鉴行为导向的评测方法论与「诚实边界」

**Ponytail 的做法**：
- 用无头真实 Agent 会话（`claude -p`）+ 真实全栈仓库 ticket + 隐藏正确性/安全用例 + 变异测试（mutation testing）做多臂对照评测，证明改完 prompt 后 LOC -53%、输出 Token -45%、成本 -26% 的同时高风险逻辑留测率从 68% 升至 98%（[`2026-10-07-agentic.md`](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md#L12-L110)）。
- 在 `ponytail-gain` 中设立**诚实边界**：严禁在活仓库里编造「为你省了多少行代码/多少 Token」（因为未写出来的对照分支不存在），只展示可验证的真实计数（[`ponytail-gain/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-gain/SKILL.md#L42-L48)）。

**本仓库的现状**：
- 目前没有任何 skill 级行为回归评测，修改核心技能（如 `code-review`、`implement-spec`、`brainstorming`）主要靠人工体感验证。

**借鉴建议**：
无需一开始就建 585 次会话的重型 benchmark，但可以为最核心的 2-3 个技能（尤其是 `code-review` 和 `codebase-design`）准备 5-10 个小型「已知缺陷/过度工程/跨仓复用」的固定评测样例，在调整提示词时跑一次小规模回归对比，防止改好一处退化另一处。

---

## 三、明确不建议照搬的设计（对照 `SCOPE.md`）

1. **不照搬常驻全局 Hook 注入（`SessionStart` / `SubagentStart` / `UserPromptSubmit`）与模式档位（`lite/full/ultra`）**：
   - 本仓库 [`SCOPE.md`](../../SCOPE.md#L10) 明确排除「配置开关（config options）」和「特定 Harness 条件分支」。
   - Ponytail 之所以需要复杂的 Node Hook、Windows PowerShell EOF 兜底定时器、ReDoS `vm` 沙箱、Cursor 规则防冲突、Qoder 首轮兜底（[`ponytail-activate.js`](https://github.com/DietrichGebert/ponytail/blob/main/hooks/ponytail-activate.js#L41-L202)，[`ponytail-subagent.js`](https://github.com/DietrichGebert/ponytail/blob/main/hooks/ponytail-subagent.js#L42-L78)，[`ponytail-mode-tracker.js`](https://github.com/DietrichGebert/ponytail/blob/main/hooks/ponytail-mode-tracker.js#L146-L199)），是因为它要做「全局常驻人设」。本仓库是按需触发的工程流程技能集，保持纯 Markdown + 轻量清单是核心优势，不应引入运行时代码税。
2. **不照搬 Claude Code 专属 Band/Board 顶部监控带与本地账本 UI**：
   - [`hooks/band/`](https://github.com/DietrichGebert/ponytail/blob/main/hooks/band/types.d.ts#L1-L40) 深度绑定 Claude Code 内部 `PluginState` 与 `~/.claude/projects` 目录结构，违背本仓库模型无关、跨宿主、低维护成本的原则。
3. **不直接照搬成新技能文件**：
   - [`SCOPE.md`](../../SCOPE.md#L18) 明确提出「能由现有技能增强或组合实现的，就不新增技能」。Ponytail 的精华完全可以吸收进现有的 `code-review`、`codebase-design`、`implement`、`implement-spec`、`improve-codebase-architecture` 与 `scripts/` CI 校验中，无需增加用户的心智负担和路由复杂度。
4. **不盲目扩充 35+ 宿主插件清单**：
   - 维持当前已验证的 Claude Code / Codex / GitHub Copilot / Gemini CLI / `skills.sh` + 本地软链分发矩阵即可；仅在确实维护了多份同步文件时，才引入类似 `check-rule-copies.js` 的一致性守卫。

---

## 四、分阶段落地建议路线图

| 优先级 | 改造项 | 涉及文件 | 预期收益 |
| --- | --- | --- | --- |
| **P0（立即可做，确定性最高）** | 新增仓库一致性 CI 脚本并接入 `check.yml`：校验 `plugin.json` 与推广技能目录一致、`disable-model-invocation` 与 `agents/openai.yaml` 同步、`README.md` / `ask-matt` / `docs/` 覆盖完整、`check-plugin-version` 接入 CI、全仓 prose 禁 em-dash 检查 | `scripts/check-consistency.mjs`、`.github/workflows/check.yml`、`package.json` | 彻底消除跨文件漂移与人工漏检，贴合 `retro` 确定性护栏原则 |
| **P1（高价值工作流增强）** | 增强 `/code-review`：引入跨 diff 调用方与负载假设读取、显式 Security/Data-loss 优先级、`No case, no finding` 证据门槛、全局连续编号 + `If we skip it` 跳过后果、文末 `Not checked:` 声明，以及识别未超限的 `shortcut:` 注释 | `skills/engineering/code-review/SKILL.md`、`docs/engineering/code-review.md` | 显著降低误报率与人类评审决策成本，补齐安全审查盲区 |
| **P1（高价值工作流增强）** | 增强 `/implement-spec`（`PR-MODE.md`）与 `/implement`：引入多轮审查 `decisions` 记忆传递、禁止 force push、人类驳回线程保持 OPEN、以及交付末尾 1-2 行 `Not checked / Risks` 透明声明 | `skills/engineering/implement-spec/PR-MODE.md`、`skills/engineering/implement/SKILL.md` | 提升 PR 人机协作体验，减少多轮审查回声室与重复争论 |
| **P2（理念深化与长效治理）** | 轻量融入「6 级最小改动阶梯 + Never cut 红线 + `shortcut:` 债务契约」到 `codebase-design` 与 `improve-codebase-architecture`（含高危主链路探索与 `shortcut:`/`no-trigger` 扫描） | `skills/engineering/codebase-design/SKILL.md`、`skills/engineering/improve-codebase-architecture/SKILL.md` | 打通「编码克制 -> 审查豁免 -> 架构体检」的行级债务闭环 |
| **P3（按需探索）** | 为 `code-review` 建立 5-10 个小型固定评测样例（覆盖隐藏 Bug、安全风险、跨仓复用、过度工程），验证提示词改动不退化 | `.agents/evals/`（可选） | 填补量化验证空白，替代纯体感调优 |

---

## 五、未解决项与调研边界（Unresolved）

1. **Ponytail 未展开阅读的次要实现文件**：受各路调研子代理 10-12 步硬预算限制，以下非核心实现正文未逐行展开，但不影响本报告架构级结论：
   - `DietrichGebert/ponytail` 的 `hooks/band/ledger.js`、`hooks/band/board.ts`、`hooks/ponytail-runtime.js`、`hooks/ponytail-config.js`、宿主专用 hook 模板（`cursor-hooks.json`、`qoder-hooks.json`）以及 `examples/`。
   - 本仓库 `.out-of-scope/*.md` 7 份拒绝论证正文，以及 `scripts/link-skills.sh`、`scripts/sync-plugin-version.mjs` 的实现细节。
2. **关于「单任务轻量 PR 闭环」的产品边界需你拍板**：当前仓库在 `/implement`（单步实现，手动 `/pr`）与 `/implement-spec`（多工单 DAG + Spec PR 看板）之间存在一个中间地带（类似 `ponytail-task-to-pr` 的单 PR 多轮自动审查收敛）。建议在决定是否改造前，先用 `/grill-me` 确认你日常单 PR 场景是否确实遇到痛点（符合 `SCOPE.md` 的 Observed failure 门槛）。
