---
name: research
description: >-
  [matt] 针对代码或非代码问题查证高可信一手资料并输出带引用的调研报告。适合查文档/API 事实、验证技术细节、做主题综述与多方案横评，或把阅读查证交给后台代理。
---

# Research

Investigate a question against **primary sources** and deliver a cited report without cluttering the main session.

## 1. Orient and Choose Depth

- Clarify scope only if genuinely ambiguous. If the topic is unfamiliar, run one quick search to map the landscape first.
- **Focused question (default)**: spin up **one background subagent** (when the harness supports background execution; otherwise one subagent) with a fresh context window so you keep working while it reads. Do not fan out for narrow, single-fact, or simple two-item lookups.
- **Broad survey, multi-angle investigation, or exhaustive comparison**: decompose into **2 to 4 non-overlapping sub-questions** (prefer 2 to 3 when latency or cost is high) only when one 8 to 12 step pass cannot cover the distinct primary-source sets. Spawn concurrent subagents, each with a fresh context window, a distinct angle, time frame, and source scope.
- If subagent tools are unavailable in the current harness, execute the search tracks directly in sequence within a total budget of **at most 12 searches or tool steps**.

## 2. Keep Evidence Primary and Bounded

- Verify every claim against **primary sources** (official docs, source code, specs, first-party APIs, original papers, reports, or first-party announcements), not secondary write-ups or search snippets. Include exact quotes or raw outputs for key numbers.
- Give each subagent a hard budget of **at most 8 to 12 searches or tool steps**. When it hits the budget, return partial verified findings plus remaining gaps instead of looping.
- Tell each dispatched subagent to run the investigation directly and not dispatch further research subagents. If a sub-question requires reading live dynamic or authenticated pages and the harness provides browser tools, use them; otherwise record the access limitation.
- Pass the conversation language explicitly to every subagent so findings match the user's language (natural, professional technical Chinese when conversing in Chinese).

## 3. Resolve Gaps Without Straggler Stalls

When running multiple subagents:

- When the harness supports streaming results and cancellation, read findings as they arrive; if most tracks finish and one stalls with no progress, cancel or skip the stalled worker and move on. Otherwise wait for the batch and synthesize completed tracks.
- Run at most **one** targeted follow-up pass (at most 1 subagent, budget **4 to 6 steps**) only if critical gaps remain.
- Spawn one fresh-context verification subagent (budget **4 to 6 steps**) only for high-stakes or data-heavy reports.

## 4. Synthesize and Deliver

Structure the report in the conversation language with:

1. A **2-sentence top-line summary**.
2. Grounded findings with **inline clickable citations** for every claim.
3. A brief **Unresolved** section whenever primary sources conflict, data is missing, or a track hit its budget or access limit.

Output location:

- **Inside a repo or working directory**: write the report to a single Markdown file matching the repo's existing notes convention (if none exists, save to `.scratch/research/<topic>.md`). In the chat reply, keep output to the 2-sentence top-line summary, any key caveats, and the saved file path.
- **Outside a working directory (or headless session)**: reply with the full structured report directly in the conversation.
