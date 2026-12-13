## What it does

`research` answers code or non-code questions by reading the sources that own the answer, then delivers a cited report with a 2-sentence top-line summary and an explicit **Unresolved** section for conflicts or gaps. It works only from **[primary sources](https://www.aihero.dev/ai-coding-dictionary/primary-source)**: official docs, source code, specs, first-party APIs, original papers, reports, or first-party announcements. It follows every claim back to the source that owns it, so it will not repeat a blog post's summary when the primary source is reachable.

Inside a repo or working directory, it writes the full report to a single Markdown file (following the repo's notes convention, or `.scratch/research/<topic>.md` by default) and keeps your chat thread clean with only the 2-sentence summary and file path. Outside a working directory, it replies with the full cited report directly in the conversation.

## When to reach for it

Type `/research`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when a task turns into reading legwork.

Reach for it when the next step is *finding something out* from outside the working directory (how a third-party API behaves, what a spec says, whether a version claim holds, or a broad multi-angle comparison across tools or domains), and you would rather not stall your own thread doing the reading. What you need decides which skill:

| What you need | Reach for |
| --- | --- |
| An external fact or multi-angle survey a decision is waiting on | `research` |
| A vague idea shaped before any design exists | [brainstorming](./brainstorming.md) |
| A decision made *with* you, by interview | [grill-me](./grill-me.md) |
| A durable architecture decision, written into `GLOSSARY.md` and ADRs | [grill-with-docs](../engineering/grill-with-docs.md) |
| To find out whether an approach works in your codebase | [prototype](../engineering/prototype.md) |
| A plan too big to hold in one session | [wayfinder](../engineering/wayfinder.md) |

The line between `research` and `grill-with-docs` is the **shelf life of what comes back**. Research produces short-lived facts and surveys, such as what a library's auth mechanism does as of this week or how three vendors compare today. An ADR records a decision you keep. If what you are producing is a decision rather than grounded evidence, you are [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling), not researching.

## Tiered delegated legwork

The reading runs in **fresh [context windows](https://www.aihero.dev/ai-coding-dictionary/context-window)** so your main [session](https://www.aihero.dev/ai-coding-dictionary/session) stays clean. Depth scales to the question:

| Question shape | Execution mode |
| --- | --- |
| Narrow or single-fact lookup (default) | One background [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent). No fan-out. |
| Broad survey, multi-angle investigation, or exhaustive comparison | 2 to 4 parallel subagents (fewer when [model](https://www.aihero.dev/ai-coding-dictionary/model) latency or cost is high), each owning a non-overlapping source scope. |
| [Harness](https://www.aihero.dev/ai-coding-dictionary/harness) without subagent tools | Bounded sequential tracks executed directly by the current agent. |

Every track works under a strict search budget and stops with partial verified findings plus remaining gaps instead of looping. When the harness supports asynchronous cancellation, a stalled track is skipped once the rest finish so one slow branch cannot block the report. Follow-up and verification passes stay tightly bounded and trigger only when critical gaps or high-stakes numbers justify them.

## Common questions

**Why did `research` move from `engineering/` to `productivity/`?**

Because primary-source research is not limited to code. Moving it to `productivity/` puts it alongside [brainstorming](./brainstorming.md), [grill-me](./grill-me.md), and [teach](./teach.md) as a general thinking tool that works both inside a codebase and for non-code topics. Engineering flows such as [wayfinder](../engineering/wayfinder.md) still invoke `/research` the same way.

**Will a simple API lookup spawn four parallel agents and burn [tokens](https://www.aihero.dev/ai-coding-dictionary/token)?**

No, if the skill is followed. The default is still one background subagent, and narrow or single-fact lookups are explicitly forbidden from fanning out. Parallel decomposition is reserved for broad surveys, multi-angle investigations, and exhaustive comparisons whose primary sources do not fit in a single pass.

**What about the nested subagent bug where a research agent spawned another research agent?**

In upstream history ([issue #530](https://github.com/mattpocock/skills/issues/530)), unrestricted background agents could re-read `research` and spawn duplicate nested runs, burning hundreds of thousands of tokens. In this fork, the skill explicitly instructs dispatched subagents to perform the lookup directly and not dispatch further research subagents. Because that is still an instruction rather than a harness-level lock, keep an eye on your background task list if you ever see duplicate tasks appear.

**Where should the file live, and should I commit it?**

Inside a repo, the skill follows whatever convention already exists for notes, and falls back to `.scratch/research/<topic>.md` when none exists. On balance, research notes record what was true on the day they were written, so keeping ADRs in git while treating `.scratch/research/` files as disposable working notes avoids stale cruft poisoning future reads. Outside a working directory, no file is written and the report stays in the conversation.

**What counts as a "high-trust" primary source, and who decides?**

The model does. The skill names the *kinds* of source that qualify (official docs, source code, specs, first-party APIs, original papers, reports, first-party announcements), and there is no allowlist or domain gate. Your protection is the inline clickable citation on every claim and the **Unresolved** section. Spot-check two or three citations; if they land on a secondary summary rather than the primary source, the run failed.

**Does a later session reuse what an earlier run found?**

No. Nothing loads a past research file automatically. The file stays on disk until you or another skill points at it: attach it to a [spec](https://www.aihero.dev/ai-coding-dictionary/spec), quote it into a grilling session, or link it from a [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket).

**`/wayfinder` created research tickets. Do I resolve those myself?**

No, it fires them for you. A charting session spawns one `/research` subagent per research ticket and runs them in parallel on throwaway `research/<name>` branches with a [context pointer](https://www.aihero.dev/ai-coding-dictionary/context-pointer) from each ticket. Research tickets are the one exception to wayfinder's one-ticket-per-session rule because they are [AFK](https://www.aihero.dev/ai-coding-dictionary/afk).

## It's working if

- On a focused question, your own session keeps going while exactly one background task runs.
- On a broad survey, 2 to 4 non-overlapping tracks run in parallel and finish cleanly without one stalled worker blocking the whole report.
- In a workspace, one Markdown file shows up at the repo's notes path (or `.scratch/research/<topic>.md`), and the chat reply stays concise with the 2-sentence summary and file path.
- Every claim carries a clickable citation that lands on a primary source rather than a secondary write-up, and conflicting or missing facts appear openly under **Unresolved**.
- You can make the decision you were stuck on from the report alone without redoing the reading yourself.

## Where it fits

`research` is a **reach-for-it-anytime standalone**. It feeds the thinking skills rather than sitting inside the build chain: [brainstorming](./brainstorming.md), [grill-me](./grill-me.md), and [grill-with-docs](../engineering/grill-with-docs.md) ask sharper questions once the facts are on the table, and [to-spec](../engineering/to-spec.md) can synthesise against its findings. [wayfinder](../engineering/wayfinder.md) is the one skill that invokes it directly to resolve AFK research tickets. For the whole map, see [ask-matt](../engineering/ask-matt.md).
