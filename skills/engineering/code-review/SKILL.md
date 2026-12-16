---
name: code-review
description: >-
  [matt] 从指定提交、分支或基线开始只读审查改动：工程侧自适应 1-2 路（合并检查规范、结构质量与跨仓复用，复杂运行时改动按需拆出性能效率），需求侧并行核对规格实现（最多 3 路），互不污染并按双轴输出评审结果。适合评审分支、PR 或进行中的改动。
---

Two-axis, read-only review of the changes since a fixed point the user supplies:

- **Standards** (engineering quality, 1 or 2 parallel sub-agents depending on the diff):
  - **Quality & Reuse**: does the code follow this repo's documented coding standards, Fowler's code smell baseline, and sound structural clarity, and does it avoid duplicating logic or reimplementing existing repo helpers and utilities?
  - **Efficiency**: does the diff introduce unnecessary allocations, redundant work, unbatched loops, N+1 I/O, missed concurrency, or redundant UI re-renders?
- **Spec**: does the code faithfully implement the originating issue / spec?

All sub-agents run **in parallel** (at most **3** total) with a fresh context window so they don't pollute each other's reasoning, then this skill aggregates their findings without editing any files.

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

### 4. Choose concurrency and spawn parallel sub-agents

Choose the Standards concurrency based on the diff's nature and complexity (no rigid file or line threshold), then issue all applicable sub-agent calls together in the foreground:

- **Default (2-way: 1 Standards + 1 Spec)**: for documentation, configuration, or lightweight code changes, run one **Standards** sub-agent covering Quality, Reuse, and Efficiency alongside the **Spec** sub-agent.
- **Expanded (3-way: 2 Standards + 1 Spec)**: when the diff involves non-trivial runtime logic (such as I/O, database queries, async concurrency, data loops, or frontend state/rendering), split Standards into **Quality & Reuse** and a dedicated **Efficiency** sub-agent alongside **Spec**.

If the spec is missing, skip the **Spec** sub-agent (running 1 or 2 sub-agents total) and note this in the final report.

**Standards (Quality & Reuse) sub-agent prompt** (or single **Standards** sub-agent in 2-way mode) should include:

- Both diff commands (`git diff --merge-base <fixed-point>` and `git ls-files --others --exclude-standard`) and the commit list.
- The list of standards-source files found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant: (a) every place the diff violates a documented standard (cite the standard file + rule); (b) any baseline smell or structural clarity issue (unnecessary deep nesting, poor function decomposition, leaky abstractions: name it and quote the hunk); and (c) duplicated logic across hunks/files or existing utilities, helpers, or components already in the repository that the diff reimplemented. For every new standalone helper, utility, or component introduced in the diff, search the repository to verify whether an existing implementation can be reused, cite the exact existing file path and symbol name when found (verify it exists; never guess), and state the reuse-check outcome explicitly in your report even when no duplication is found. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, while smells, clarity, and reuse findings are judgement calls, and a documented repo standard overrides them. Skip anything tooling enforces and omit trivial nitpicks or false positives. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese)."
- In **2-way mode**, also append to the brief: "Also inspect the diff for concrete performance or resource efficiency issues (unnecessary allocations or redundant computations, unbatched loops, N+1 or inefficient I/O, missed concurrency, unnecessary UI re-renders), quoting the hunk, naming the bottleneck pattern, and stating a concrete fix direction."

**Efficiency sub-agent prompt** (3-way mode only) should include:

- Both diff commands and the commit list, plus the list of standards-source files found in step 3.
- The brief: "Inspect the diff for concrete performance or resource efficiency issues: unnecessary allocations or redundant computations, loops that can be batched, N+1 query or inefficient file/network I/O patterns, missed concurrency opportunities, and unnecessary UI re-renders. For every finding, quote the diff hunk, name the bottleneck pattern, and state a concrete fix direction. Repo standards override; skip speculative micro-optimizations, false positives, and anything tooling enforces. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese)."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Report in the user's language (if the conversation is in Chinese, provide findings in professional technical Chinese)."

### 5. Aggregate

Present the findings under two strictly separated headings: `## Standards` and `## Spec`.

- Under `## Standards`, present the Standards report (in 3-way mode, combine **Quality & Reuse** and **Efficiency**, deduplicating any overlap and dropping obvious false positives or low-value noise while preserving every valid citation).
- Under `## Spec`, present the Spec report verbatim or lightly cleaned.
- Do **not** merge, trade off, or rerank findings between `## Standards` and `## Spec`, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard (even clean, reusable, and fast code) but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions or introduces serious duplication/bottlenecks → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
