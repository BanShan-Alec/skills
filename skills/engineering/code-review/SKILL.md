---
name: code-review
description: >-
  [matt] 从指定提交、分支或基线开始只读审查改动：工程侧并行检查编码规范与结构质量、跨仓库代码复用、性能效率，需求侧并行核对规格实现，互不污染并按双轴输出评审结果。适合评审分支、PR 或进行中的改动。
---

Two-axis, read-only review of the changes since a fixed point the user supplies:

- **Standards** (engineering quality, gathered from three parallel sub-agents):
  - **Quality**: does the code follow this repo's documented coding standards, Fowler's code smell baseline, and sound structural clarity?
  - **Reuse**: does the diff duplicate logic or reimplement existing repo helpers and utilities?
  - **Efficiency**: does the diff introduce unnecessary allocations, redundant work, unbatched loops, N+1 I/O, missed concurrency, or redundant UI re-renders?
- **Spec**: does the code faithfully implement the originating issue / spec?

All sub-agents run **in parallel** with a fresh context window so they don't pollute each other's reasoning, then this skill aggregates their findings without editing any files.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff (including untracked files) is non-empty. A bad ref or empty diff should fail here, not inside parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or `CLAUDE.md` exists, include it on the list.

On top of whatever the repo documents, the Standards axis carries the **smell baseline** below (Fowler, _Refactoring_, ch.3) plus the Reuse and Efficiency heuristics. Three rules bind all engineering-side sub-agents:

- **The repo overrides.** A documented repo standard always wins over any smell, reuse, or efficiency heuristic; where the repo endorses a pattern, suppress the finding.
- **Always a judgement call.** Baseline smells, reuse suggestions, and efficiency findings are labelled heuristics ("possible Feature Envy"), never hard violations.
- **Skip tooling and low-value noise.** Skip anything linters, formatters, or typecheckers already enforce, and omit speculative nitpicks or false positives.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn parallel sub-agents

Issue all applicable sub-agent calls together, in the foreground (the three Standards sub-agents always; the Spec sub-agent when a spec source exists), then aggregate the reports they return.

**Standards (Quality) sub-agent prompt** should include:

- Both diff commands (`git diff --merge-base <fixed-point>` and `git ls-files --others --exclude-standard`) and the commit list.
- The list of standards-source files found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell or structural clarity issue (unnecessary deep nesting, poor function decomposition, leaky abstractions) you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but smells and clarity issues are always judgement calls, and a documented repo standard overrides them. Skip anything tooling enforces and omit trivial nitpicks or false positives. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese). Under 400 words."

**Code Reuse sub-agent prompt** should include:

- Both diff commands and the commit list, plus the list of standards-source files found in step 3.
- The brief: "Review the diff for (a) duplicated logic or repeated patterns across hunks/files in the change, and (b) existing utilities, helpers, or components already in the repository that the diff reimplemented and should reuse instead. For every finding, quote the diff hunk and cite either the exact existing repository file path and symbol name (verify it exists; never guess) or both duplicated hunks. Repo standards override; skip anything tooling enforces and omit low-value nitpicks or false positives. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese). Under 400 words."

**Efficiency sub-agent prompt** should include:

- Both diff commands and the commit list, plus the list of standards-source files found in step 3.
- The brief: "Inspect the diff for concrete performance or resource efficiency issues: unnecessary allocations or redundant computations, loops that can be batched, N+1 query or inefficient file/network I/O patterns, missed concurrency opportunities, and unnecessary UI re-renders. For every finding, quote the diff hunk, name the bottleneck pattern, and state a concrete fix direction. Repo standards override; skip speculative micro-optimizations, false positives, and anything tooling enforces. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese). Under 400 words."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese). Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Aggregate

Present the findings under two strictly separated headings: `## Standards` and `## Spec`.

- Under `## Standards`, combine the **Quality**, **Reuse**, and **Efficiency** reports (grouping cleanly by sub-area or per file), deduplicate overlapping findings (such as the same duplicated block flagged by both Quality and Reuse), and drop obvious false positives or low-value noise while preserving every valid citation.
- Under `## Spec`, present the Spec report verbatim or lightly cleaned.
- Do **not** merge, trade off, or rerank findings between `## Standards` and `## Spec`, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard (even clean, reusable, and fast code) but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions or introduces serious duplication/bottlenecks → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
