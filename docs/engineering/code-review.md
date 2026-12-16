## What it does

`code-review` runs a read-only review of the changes since a fixed point you name (a commit, a branch, a tag, `main`, `HEAD~5`) along two axes, using **2 or 3 parallel [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent)** depending on the diff. **Standards** asks whether the code is built well: it covers **Quality & Reuse** (repo standards, Fowler's code smell baseline, structural clarity, duplication inside the diff, and an explicit repo search for existing helpers that could be reused) plus **Efficiency** (redundant work, unbatched loops, N+1 I/O, missed concurrency, and redundant UI re-renders). Docs, config, and lightweight changes run Standards in one subagent (2-way total with Spec); diffs with non-trivial runtime logic split out a dedicated **Efficiency** subagent (3-way total). **Spec** runs in its own subagent and asks whether the code does what the originating issue or [spec](https://www.aihero.dev/ai-coding-dictionary/spec) asked for. Because it inspects `git diff --merge-base <fixed-point>` plus untracked files, uncommitted work-in-progress changes are included alongside committed history.

The skill never edits files itself and never merges or re-ranks the two axes. Separating evaluation from editing keeps the review an independent check rather than an unrequested rewrite, and keeping the two axes apart stops a passing axis from hiding a failing one. Code that follows every convention, reuses helpers, and runs fast but implements the wrong thing passes Standards and fails Spec; code that does exactly what the [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) asked while duplicating helpers or adding N+1 queries does the reverse. The report ends with a worst issue *per axis* and declines to name a single winner across them.

## When to reach for it

Type `/code-review`, or the agent reaches for it automatically when you ask to review a branch, a PR, work in progress, or anything "since X".

| Your situation | Reach for |
| --- | --- |
| Changes exist and you want to know if they are built well (standards, reuse, efficiency) *and* match the spec | `code-review` |
| You want bugs hunted in the diff: null paths, races, off-by-one | Claude Code's own built-in review, not this one (see the name clash below) |
| Nothing is written yet and you want it written test-first | [tdd](./tdd.md) |
| A whole spec needs building, review included | [implement](./implement.md), which calls this skill itself |
| The whole codebase has drifted, not one diff | [improve-codebase-architecture](./improve-codebase-architecture.md) |
| Something is broken and you do not know why | [diagnosing-bugs](./diagnosing-bugs.md) |

You must supply the fixed point. If you do not, the skill asks for one rather than guessing. Before it spawns anything, it checks that the ref resolves and that the diff (including untracked files) is not empty, so a mistyped branch name fails in front of you instead of inside parallel subagents.

## Prerequisites

The Standards axis needs nothing. **Quality & Reuse** reads whatever the repo documents (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, `CLAUDE.md`, and the like), falls back on a built-in baseline when the repo documents nothing, and explicitly searches the codebase for reusable helpers whenever new utilities or components appear; **Efficiency** inspects the diff for concrete resource or latency bottlenecks (either inline in 2-way mode or in its own subagent in 3-way mode).

The Spec axis needs a spec to exist and be findable. It looks in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, a GitLab `!67`), fetched through the tracker doc.
2. A path you pass in as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch or feature name.
4. Asking you.

Step 1 depends on the tracker doc, which [setup-matt-pocock-skills](./setup-matt-pocock-skills.md) writes. Without it the axis still works if you hand it a path. With no spec at all, the skill skips the Spec subagent and the report says "no spec available" rather than inventing requirements.

## The two axes

| | Standards (Quality + Reuse + Efficiency) | Spec |
| --- | --- | --- |
| Question | Is it built right? | Is it the right thing? |
| Reads | Repo docs (`CODING_STANDARDS.md`, `CLAUDE.md`, etc.), smell baseline, existing repo utilities, and diff hot paths | The originating issue or spec |
| Reports | Documented breaches (can be hard), smells, missed repo reuse, and concrete efficiency bottlenecks (all judgement calls, deduplicated) | Missing or partial requirements, scope creep, requirements implemented wrongly |
| Every finding cites | Standards file + rule, smell + hunk, existing repo file path + symbol (Reuse), or bottleneck pattern + hunk (Efficiency) | The line of the spec |

This design exists to avoid a generic review skill that does not know your standards. Such a skill flags what is deliberate in your codebase and misses the invariants your codebase depends on. So the repo's own documentation is the [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source) on the Standards axis, and **the repo always overrides**.

The **smell baseline** sits under the repo's standards. It is twelve code smells from chapter 3 of Fowler's _Refactoring_: Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest. Alongside it, **Quality** watches structural clarity (deep nesting, poor decomposition, leaky abstractions), **Reuse** searches the repository for existing helpers that the diff reimplemented, and **Efficiency** flags concrete resource waste (redundant allocations, unbatched loops, N+1 I/O, missed concurrency, redundant UI re-renders). Each heuristic is a judgement call rather than a hard violation, low-value nitpicks are filtered out during aggregation, and all subagents skip anything your linter or typechecker already enforces.

## Common questions

**It collides with Claude Code's own `/code-review`. What do I do?**

This is the most reported problem with the skill, and it is not fixed. Claude Code ships its own `/code-review`, which does something different: it hunts bugs in the diff, where this one checks engineering quality (standards, reuse, efficiency) and spec compliance. When you install this library, one of them wins, and which one depends on how you installed:

- **Plugin marketplace.** Every skill gets a `mattpocock-skills:` prefix, and the built-in becomes hard to reach at the unqualified name.
- **Plain skills install.** The local file wins, and this skill shadows the built-in.

The recommended answer is to turn off Claude Code's built-in skills: set `"disableBundledSkills": true` in `~/.claude/settings.json`. That saves a lot of [context](https://www.aihero.dev/ai-coding-dictionary/context), the collision stops mattering, and skills that call `code-review` by name ([implement](./implement.md), [implement-spec](./implement-spec.md)) reach this one. The shadowing itself is arguably a Claude Code [harness](https://www.aihero.dev/ai-coding-dictionary/harness) bug (a skill author should be free to name a skill anything), so the other answer is to rename the local copy. `npx skills update` undoes an edit to the frontmatter or a renamed directory. The durable workaround users report is to fork the skill to a new name and drop `code-review` from the managed set. Keep a note of the commit you forked from so you can re-sync by hand.

**Does it edit files directly to simplify the code?**

No. Even though the Quality, Reuse, and Efficiency checks draw inspiration from post-implementation simplification workflows, `code-review` stays strictly read-only. Keeping review separate from file edits prevents an unverified refactor from muddying the diff under review and lets callers such as [implement-spec](./implement-spec.md) hand verified findings to a fresh implementer subagent (or lets you apply only the suggestions you agree with).

**Its sub-agents keep invoking `/code-review` again and spawn more agents.**

This is a known open bug, and with up to three parallel subagents it matters even more to be aware of it. Several people have reproduced recursive spawning in more than one harness because the subagent prompts do not forbid delegation. Stopping infinite recursion belongs in the harness (via tool restrictions or nesting depth limits) rather than per-skill prompt prose, so the shipped skill intentionally omits a prompt guard. If your harness does not enforce a depth limit and you run this unattended, watch the agent count or add a guard in your local copy.

**Should I run it in the same [session](https://www.aihero.dev/ai-coding-dictionary/session) that wrote the code?**

Prefer a fresh one. As one reader put it: "Same context reviewing itself isn't review, it's confirmation bias with a slash command." An agent that reviews in the authoring session has every assumption that shaped the code in its context. An independent reviewer would not have that context. This is also why people ask for [implement](./implement.md) without its built-in review step, because that step runs the review inside the session that just wrote the diff. The independent version is to invoke `/code-review` yourself from a clean session.

**After every ticket, or once at the end?**

Both work, and the skill does not decide for you. Per-ticket keeps each diff small enough that the Spec axis has one clear spec to check against, which is the mode `implement` uses. Batching to the end of a branch catches interactions between tickets that the per-ticket passes each miss. If you are unsure, review per ticket and run one final pass against the branch point.

**Can I trust the findings?**

Not without checking. Subagent output is a hypothesis, not evidence. One team reported a dozen breaking changes that prose-based reviews had missed. Although the aggregator deduplicates overlapping Quality, Reuse, and Efficiency notes and drops obvious noise, it does not re-verify every claim against the files, so a finding can cite the wrong location or overstate an impact. Read the citation on each finding before you act on it. Every finding is required to carry a citation (a standards rule, a smell plus hunk, an existing repo file path plus symbol, a concrete bottleneck plus hunk, or a spec line), and that is what makes the findings checkable.

**Why does it find new problems every single time I run it?**

Each fix adds new code to review, and the judgement-call side of the Standards axis gives different results from run to run. One reader described the loop: "/code-review and /improve-code-architecture always find new stuff every time. I implement fixes, rerun these skills, and again and again." There is no convergence guarantee. Treat a pass as a list of leads. Act on the ones with a cited rule, real repo helper, or measurable bottleneck behind them, then stop. Do not run it in a loop until it comes back clean, because it never will.

**Does it review my uncommitted work?**

Yes. It runs `git diff --merge-base <fixed-point>` plus `git ls-files --others --exclude-standard`, so committed changes, staged or unstaged edits in the working tree, and new untracked files since `<fixed-point>` are all included in the review.

## It's working if

- It refuses to start on a bad ref or an empty diff, before any subagent is spawned.
- Uncommitted working-tree edits and new untracked files since `<fixed-point>` show up in the review without needing a temporary commit.
- No files are modified during the review.
- The report arrives as two separate blocks under `## Standards` and `## Spec`, with Quality, Reuse, and Efficiency merged and deduplicated inside `## Standards` rather than mixed with `## Spec`.
- Every Standards finding cites a repo rule, a named smell with its hunk, an existing repo file path and symbol (for Reuse), or a concrete bottleneck pattern with its hunk (for Efficiency); every Spec finding quotes a line of the spec.
- The closing summary gives a worst issue per axis and declines to pick an overall winner.
- With no spec available, the Spec block says so instead of listing requirements it inferred from the code.

## Where it fits

`code-review` is the review step near the tail of the build chain: `grill-with-docs → to-spec → to-tickets → implement → code-review → retro`. It also stands alone on any branch, PR, or work in progress you point it at.

- [implement](./implement.md) is the closest neighbour. It drives the build and calls this skill as its own closing review before committing. [implement-spec](./implement-spec.md) does the same once, over the whole integration branch.
- [retro](./retro.md) comes after it and tunes it. When a session shows the review missing a class of mistake, `retro` proposes the check or the `CODING_STANDARDS.md` rule the Standards axis then reads.
- [pr](./pr.md) writes the pull request body once the reviewed work goes up.
- [to-spec](./to-spec.md) and [to-tickets](./to-tickets.md) produce the document the Spec axis checks against, so a vague spec makes that axis vague.
- [improve-codebase-architecture](./improve-codebase-architecture.md) is the whole-codebase counterpart, because this skill only looks at one diff.

[ask-matt](./ask-matt.md) routes across the whole set when you are unsure which skill the situation wants.
