## What it does

`implement-spec` takes a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) and its [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) and lands the whole thing in one run. The orchestrating [agent](https://www.aihero.dev/ai-coding-dictionary/agent) hands each ticket to an implementer [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) working in its own git worktree, lands each finished ticket onto a single **integration branch** (through per-ticket **Ticket PRs** when the tracker uses PRs, or local merges offline), runs [code-review](./code-review.md) over the result, and resolves the tickets.

It reads the tickets as a **task graph**, not a list. Blocking edges decide what can start, so at any moment there is a **frontier** of tickets whose blockers have all landed, and every ticket on the frontier runs at once. That is the difference from working the tickets one by one. The graph's shape sets the pace, not the tickets' order on the tracker.

## When to reach for it

You invoke this by typing `/implement-spec`, and the agent won't reach for it on its own.

| Your situation | Reach for |
| --- | --- |
| A spec, split into tickets with blocking edges, that you want landed in one run | `/implement-spec` |
| One ticket at a time, in your own [context window](https://www.aihero.dev/ai-coding-dictionary/context-window), [clearing](https://www.aihero.dev/ai-coding-dictionary/clearing) between tickets | [implement](./implement.md) |
| A spec that isn't split into tickets yet | [to-tickets](./to-tickets.md) first |
| A small piece of work with no real graph to it | [implement](./implement.md) directly |

## Prerequisites

- **An issue tracker.** The skill reads the tickets from, and resolves them on, the tracker [setup-matt-pocock-skills](./setup-matt-pocock-skills.md) configured. If none has been configured, it stops and tells you to run that first rather than guessing.
- **Tickets with blocking edges**, as [to-tickets](./to-tickets.md) writes them. Without edges the graph is flat and every ticket starts at once.
- **A [harness](https://www.aihero.dev/ai-coding-dictionary/harness) that runs subagents in the background and gives each one a git worktree.** The skill exists to run tickets at the same time, so on a harness that runs subagents one at a time, it is only a slower `implement`.

## The integration branch

Everything lands on one branch. Each implementer:

1. confirms its worktree is based on the integration branch before it starts,
2. builds its ticket with [tdd](./tdd.md), red-green one slice at a time,
3. merges the integration branch tip into its own branch and verifies locally before reporting done.

The tracker decides how tickets land on that branch and whether pull requests exist at all:

| Mode | When it runs | How work lands |
| --- | --- | --- |
| **PR mode** | `Close work through PRs: yes` in `docs/agents/issue-tracker.md`, or you ask for PRs (remote trackers without that flag check `AGENTS.md` / `CONTRIBUTING.md` or confirm with you rather than silently falling back to local mode) | The integration branch is pushed upfront as a base; each verified ticket opens a ready **Ticket PR** into it (following any repo-defined PR workflow or CLI before falling back to the platform CLI), which a fresh merger subagent merges via platform PR merge (preferring squash, waiting only for required baseline checks, then fetching and fast-forwarding the local integration branch). Child tickets stay open mid-run so one **Spec PR** into the default branch carries the closing keywords for the spec and every ticket. After all tickets land, `code-review` runs while merged **Ticket PRs**' asynchronous remote reviews finish within a bounded wait; verified findings land through a single-pass **Closing PR** into the integration branch, and any coverage gaps are disclosed on the **Spec PR** (kept in draft if any **Ticket PR** review timed out still running, or marked ready once all have reached a terminal state). |
| **Local mode** | `Close work through PRs: no`, or an offline/local markdown tracker with no PR requested | Each ticket merges locally into the integration branch as a fast-forward. The run ends on the integration branch with every ticket resolved the way your tracker closes work. |

Implementers talk to the orchestrator through [context pointers](https://www.aihero.dev/ai-coding-dictionary/context-pointer) (the spec, the ticket, shared exploration notes, earlier commits) rather than pasted summaries. This keeps each subagent's prompt small and leaves room in the orchestrator's window for the graph.

## Common questions

**How is this different from running `/implement` on each ticket myself?**

This is the question the skill exists to answer. Before it shipped, people kept building their own versions, and one user described the need: they wanted "subagents implement the tickets" instead of having "to individually create new session and tell them to implement a ticket one by one, when a spec may contain over 5 tickets." With `implement` you are the dispatcher: one [session](https://www.aihero.dev/ai-coding-dictionary/session) per ticket, clearing in between, and keeping track yourself of which tickets are unblocked. `implement-spec` hands that job to one orchestrating session. The price is that you no longer read each ticket's work as it lands; you review the integration branch at the end. To start a run, clear the context and type `/implement-spec` with a pointer to the spec (an issue number or a file path). For a small change with no real graph, skip it and use `implement` directly.

**Does it need GitHub? I want it to stop at the branch.**

No, not any more. One user who liked the in-progress version had exactly this complaint: "it creates a PR at the end, which requires an online repository like GitHub. I wish it could do the same work offline and stop at the branch where all the work is merged." In local mode the run ends on the integration branch with no PRs at all. PR mode (**Ticket PRs** into the integration branch, plus one **Spec PR** into the default branch) activates when `Close work through PRs: yes` is set in `docs/agents/issue-tracker.md` or you ask for PRs; set `Close work through PRs: no` if you use GitHub or GitLab and still want local mode.

**Its review and fix loop ran for hours, or kept "fixing" tickets that hadn't been built yet.**

Both happen when `code-review` runs anywhere other than the one point the skill gives it. It compares the code against the whole spec, so it only makes sense once every ticket has landed. If it runs mid-run, every unbuilt ticket reads as a failure. The agent then builds that ticket, and that triggers another review. At the end, the skill runs `code-review` once and sends every finding to one fix subagent, but it doesn't yet say when to stop after that fix. One user reported a five-ticket feature where "the review and fix loop took roughly four hours". If you see a second broad review start, tell it to run focused checks for the fixed findings and stop. Expect that first review to find real problems. The run's output is a draft that the review completes, not something to ship on its own.

**Does it drive tdd like implement does?**

It does now, though it didn't at first. Users running the in-progress version noticed that "the implementer subagents don't inherit the /tdd directive", so red-green stopped as soon as they scaled up from one ticket to a whole spec. Each implementer now builds its ticket with `tdd`. There is still no step where you agree seams interactively, as there is in an `implement` session, so name the seams in the spec or the tickets if you want them pinned.

**Two implementers running in parallel collided on the same file, or picked different names for the same thing.**

Worktrees don't remove collisions; they postpone them to merge time. A blocking edge written from ticket text is a guess about which files each ticket will touch, and two tickets on "different parts of the codebase" still share a message catalogue, a config registry, or a type. Each implementer sees only its own ticket and the shared notes, never the other's work in progress, so one user's web and mobile tickets added the same string as `blockedSince` and `blockedOn`. When two frontier tickets touch one shared file, either add a blocking edge between them so they run one after the other, or have the exploration notes fix the exact names each ticket adds.

**Blocked tickets never start, even after their blocker has merged.**

On GitHub, a PR targeting an integration branch (not the default branch) does not auto-close its issue when merged, so the tracker's blocked-by count stays high until the final **Spec PR** merges into the default branch. The tracker is the right source for the starting graph, not for mid-run state. The orchestrator now tracks which tickets have merged into the integration branch itself and computes the frontier from that, while the final **Spec PR** carries the closing keywords so the platform closes the spec and every ticket when it lands on the default branch.

**Why did the Spec PR stay in draft, or why weren't late remote review comments fixed automatically?**

To keep the task graph moving, each **Ticket PR** merges as soon as required baseline checks pass without blocking on slow asynchronous remote reviews. At closeout, the orchestrator overlaps waiting for in-progress **Ticket PR** reviews with `code-review` up to the repo's wait limit (defaulting to 10-15 minutes after `code-review`), verifies remote findings against the code and spec, and lands all verified fixes in one single-pass **Closing PR** without recursively waiting on the **Closing PR**'s own remote review. What happens to the **Spec PR** depends on the settled review state:

| Ticket PR remote review state | Spec PR outcome |
| --- | --- |
| Every merged Ticket PR reached full coverage | Marked ready for review after the Closing PR (if any) lands |
| Every merged Ticket PR reached a terminal state, with some partial or failed | Marked ready for review with the coverage gaps listed in the Spec PR body so you decide whether to merge or re-run |
| One or more merged Ticket PRs timed out still running | Kept in draft with the unsettled PRs listed so late findings are not silently bypassed |

**Does this replace Sandcastle or an AFK script?**

No. People ask because the skills now reach into implementation: "is Sandcastle still relevant? Your skills now seem to be able to handle implementation as well." `implement-spec` puts an agent in charge of orchestration inside one harness session, which needs no infrastructure and lets you watch and steer. For work that is truly [AFK](https://www.aihero.dev/ai-coding-dictionary/afk), a deterministic loop ([Sandcastle](https://github.com/mattpocock/sandcastle), a shell script, a CI job) is faster, cheaper, and more reliable, because no agent makes the orchestration decisions.

**A ticket's key test was skipped inside its worktree, and it reported green.**

A worktree holds only what git tracks. Tests that read gitignored fixtures, local databases, or credentials can silently skip there. For a ticket whose verification depends on untracked material, tell the orchestrator to run it in the main checkout instead.

## It's working if

- Several implementers are running at once whenever the graph allows, not one after another.
- A ticket starts as soon as its last blocker lands on the integration branch, not when the whole run ends.
- Every ticket's trace shows `tdd` running, with a failing test before the code.
- In PR mode, every ticket (and any verified post-review fix) lands on the integration branch through its own merged **Ticket PR** or single-pass **Closing PR**, the local integration branch stays synced after each merge, and the **Spec PR** lists the spec, all tickets to close, and any remote review coverage gaps (staying in draft if a **Ticket PR** review timed out still running).
- In local mode, merges into the integration branch are fast-forwards and the run ends on the integration branch with every ticket resolved.

## Where it fits

`implement-spec` is the build step of the main chain, as the parallel alternative to running [implement](./implement.md) once per ticket:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

Its neighbours are [to-tickets](./to-tickets.md), which declares the blocking edges it reads as a task graph, and [code-review](./code-review.md), which it runs over the integration branch before closing out. [ask-matt](./ask-matt.md) is the router over the whole set when you are not sure which flow you are in.
