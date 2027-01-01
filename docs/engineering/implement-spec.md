## What it does

`implement-spec` takes a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) and its [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) and lands the whole thing in one run. The orchestrating [agent](https://www.aihero.dev/ai-coding-dictionary/agent) hands each ticket to an implementer [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) working in its own git worktree, lands each finished ticket onto a single **Spec branch** (through per-ticket **Ticket PRs** when the tracker uses PRs, or local merges offline), runs [code-review](./code-review.md) over the result, and resolves the tickets. In PR mode the **Spec PR** opens as a draft progress dashboard from the **Spec branch**'s first commit, and verified closeout fixes land through a **Closing PR**. The **Spec PR** itself is not reviewed: its body is a dashboard that points reviewers at the **Ticket PRs** and the **Closing PR**.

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

## The Spec branch

Everything lands on one branch, named `spec/<slug>` and seeded with the spec document snapshot at `.agents/specs/<slug>/spec.md` as its first commit. When the run mode, branch state, and task graph are unambiguous, the orchestrator proceeds directly; it only pauses for a brief 2-3 line confirmation when there is an anomaly or ambiguity (such as multiple similar `spec/` branches, a flat multi-ticket graph that looks missing blocking edges, or missing PR-mode configuration). If `spec/<slug>` already exists, it resumes from the existing **Spec branch** and **Spec PR** instead of starting over, skipping straight to closeout when every ticket has already landed. Each implementer:

1. confirms its worktree is based on the **Spec branch** before it starts,
2. builds its ticket with [tdd](./tdd.md), red-green one slice at a time, reusing existing codebase helpers, house components, standard library features, and installed dependencies rather than adding unrequested abstractions or packages (without cutting validation, error handling, or security checks),
3. merges the **Spec branch** tip into its own branch (normal merge commit, never force pushing) and verifies locally before reporting done.

The tracker decides how tickets land on that branch and whether pull requests exist at all:

| Mode | When it runs | How work lands |
| --- | --- | --- |
| **PR mode** | `Close work through PRs: yes` in `docs/agents/issue-tracker.md`, or you ask for PRs (remote trackers without that flag check `AGENTS.md` / `CONTRIBUTING.md` or confirm with you rather than silently falling back to local mode) | Each ticket lands on the **Spec branch** via its own **Ticket PR** (merged serially on baseline checks; normal merge commits only, no force push). The **Spec PR** targets the default branch, opens as a draft dashboard from the **Spec branch**'s first commit (or is reused on resume), and is updated by each merger subagent as tickets land. Closeout runs `code-review`, collects unhandled asynchronous remote review findings on merged **Ticket PRs** (and any prior **Closing PR**) respecting the repository's decision ledger, lands verified fixes via a **Closing PR**, records fixed and dismissed outcomes in the ledger (and replies/resolves only when actual unresolved inline review threads exist, leaving dismissed human threads OPEN), checks the current asynchronous remote review status once, and marks the **Spec PR** ready only when every one of those reviews has finished with full coverage (or the repository has no asynchronous remote reviews). Detailed protocol in `PR-MODE.md`. |
| **Local mode** | `Close work through PRs: no`, or an offline/local markdown tracker with no PR requested | Each ticket merges locally into the **Spec branch** as a fast-forward (referencing its ticket ID in the commit message). The run ends on the **Spec branch** with every ticket resolved the way your tracker closes work. |

Only merged **Ticket PRs**' asynchronous remote reviews gate the **Spec PR**; **Closing PR** and **Spec PR** reviews are excluded, and the **Spec PR** itself is not reviewed. Reviews still queued or in progress at the single status check keep the **Spec PR** in draft for you to wait on and fix later. A repository can configure its review bots or CI to skip reviews on `spec/` branches, since per-ticket review lives on the **Ticket PRs** and closeout review on the **Closing PR**.

Implementers talk to the orchestrator through [context pointers](https://www.aihero.dev/ai-coding-dictionary/context-pointer) (the spec, the ticket, shared exploration notes, earlier commits) rather than pasted summaries. This keeps each subagent's prompt small and leaves room in the orchestrator's window for the graph.

## Common questions

**How is this different from running `/implement` on each ticket myself?**

This is the question the skill exists to answer. Before it shipped, people kept building their own versions, and one user described the need: they wanted "subagents implement the tickets" instead of having "to individually create new session and tell them to implement a ticket one by one, when a spec may contain over 5 tickets." With `implement` you are the dispatcher: one [session](https://www.aihero.dev/ai-coding-dictionary/session) per ticket, clearing in between, and keeping track yourself of which tickets are unblocked. `implement-spec` hands that job to one orchestrating session. The price is that you no longer read each ticket's work as it lands; you review the **Spec branch** at the end. To start a run, clear the context and type `/implement-spec` with a pointer to the spec (an issue number or a file path). For a small change with no real graph, skip it and use `implement` directly.

**Does it need GitHub? I want it to stop at the branch.**

No, not any more. One user who liked the in-progress version had exactly this complaint: "it creates a PR at the end, which requires an online repository like GitHub. I wish it could do the same work offline and stop at the branch where all the work is merged." In local mode the run ends on the **Spec branch** with no PRs at all. PR mode (**Ticket PRs** into the **Spec branch**, plus one **Spec PR** into the default branch with closeout fixes carried by a **Closing PR**) activates when `Close work through PRs: yes` is set in `docs/agents/issue-tracker.md` or you ask for PRs; set `Close work through PRs: no` if you use GitHub or GitLab and still want local mode.

**Its review and fix loop ran for hours, or kept "fixing" tickets that hadn't been built yet.**

Both happen when `code-review` runs anywhere other than the one point the skill gives it. It compares the code against the whole spec, so it only makes sense once every ticket has landed. If it runs mid-run, every unbuilt ticket reads as a failure. The agent then builds that ticket, and that triggers another review. At the end, the skill runs `code-review` once and sends every finding to one fix subagent, but it doesn't yet say when to stop after that fix. One user reported a five-ticket feature where "the review and fix loop took roughly four hours". If you see a second broad review start, tell it to run focused checks for the fixed findings and stop. Expect that first review to find real problems. The run's output is a draft that the review completes, not something to ship on its own.

**Does it drive tdd like implement does?**

It does now, though it didn't at first. Users running the in-progress version noticed that "the implementer subagents don't inherit the /tdd directive", so red-green stopped as soon as they scaled up from one ticket to a whole spec. Each implementer now builds its ticket with `tdd`. There is still no step where you agree seams interactively, as there is in an `implement` session, so name the seams in the spec or the tickets if you want them pinned.

**Two implementers running in parallel collided on the same file, or picked different names for the same thing.**

Worktrees don't remove collisions; they postpone them to merge time. A blocking edge written from ticket text is a guess about which files each ticket will touch, and two tickets on "different parts of the codebase" still share a message catalogue, a config registry, or a type. Each implementer sees only its own ticket and the shared notes, never the other's work in progress, so one user's web and mobile tickets added the same string as `blockedSince` and `blockedOn`. When two frontier tickets touch one shared file, either add a blocking edge between them so they run one after the other, or have the exploration notes fix the exact names each ticket adds.

**Blocked tickets never start, even after their blocker has merged.**

On GitHub, a PR targeting a **Spec branch** (not the default branch) does not auto-close its issue when merged, so the tracker's blocked-by count stays high until the final **Spec PR** merges into the default branch. The tracker is the right source for the static blocking graph, not for mid-run completion. The orchestrator now derives the frontier directly from the static graph plus local `git log` on the **Spec branch** (each **Ticket PR** title or local commit includes its ticket ID, falling back to merged **Ticket PRs** if needed), so progress survives long sessions and context [compaction](https://www.aihero.dev/ai-coding-dictionary/compaction), while the final **Spec PR** carries closing keywords to close the spec and every ticket when merged into the default branch.

**Why does the Spec PR open at the start, and what is the Closing PR?**

The **Spec PR** opens as a draft right after the spec document snapshot becomes the **Spec branch**'s first commit, so the platform shows the run's progress and each merger subagent updates it as **Ticket PRs** land. Closeout fixes go through a **Closing PR** targeting the **Spec branch**, which keeps every non-ticket commit into the branch PR-backed and reviewable. The **Spec PR** carries the closing keywords because only a PR merged into the default branch can close the spec and its child tickets. The **Spec PR** is not itself reviewed, neither by asynchronous reviews nor line by line.

| Ticket PR asynchronous reviews | Spec PR outcome |
| --- | --- |
| Every merged Ticket PR finished with full coverage, or the repository has no asynchronous remote reviews | Body rewritten, `code-review` reports already commented, marked ready for review |
| Any merged Ticket PR still queued or in progress, failed, or ended with partial coverage | Body rewritten with each such Ticket PR and its current state listed, kept in draft for you to wait on and fix later |

The **Closing PR** gets its own asynchronous review, which does not block merging or gate the **Spec PR**; its findings belong to the next `/implement-spec` run. The **Spec PR** body lists the **Closing PR** and discloses its review state (finished, pending, or not declared).

**What happens when I re-run `/implement-spec` after an interruption or after slow asynchronous reviews finish?**

It resumes in place. When `spec/<slug>` (and its **Spec PR**) already exists, the orchestrator skips branch creation and the spec snapshot commit, computes the remaining frontier from `git log`, and jumps straight to closeout if all tickets have already landed. In PR mode, closeout skips items already recorded in the repository's decision ledger (such as a **Spec PR** rollup comment), writes new fix/dismissal outcomes into that ledger (avoiding spam replies on already-merged **Ticket PRs** for aggregated bot summaries), and only replies to or resolves inline `reviewThreads` when they actually exist (leaving dismissed human threads OPEN so the human keeps the final call).

**What should I look at in the Spec PR?**

The **Spec PR** body tells you four things: the one-line goal and spec link, the ticket checklist with each **Ticket PR** link and merged status, the **Closing PR** link and its review state, and the current asynchronous review status of each merged **Ticket PR**. The `code-review` reports are comments on the **Spec PR**. Line-by-line review lives on the **Ticket PRs** and the **Closing PR**; the **Spec PR** itself is not line-by-line reviewed.

**Does this replace Sandcastle or an AFK script?**

No. People ask because the skills now reach into implementation: "is Sandcastle still relevant? Your skills now seem to be able to handle implementation as well." `implement-spec` puts an agent in charge of orchestration inside one harness session, which needs no infrastructure and lets you watch and steer. For work that is truly [AFK](https://www.aihero.dev/ai-coding-dictionary/afk), a deterministic loop ([Sandcastle](https://github.com/mattpocock/sandcastle), a shell script, a CI job) is faster, cheaper, and more reliable, because no agent makes the orchestration decisions.

**A ticket's key test was skipped inside its worktree, and it reported green.**

A worktree holds only what git tracks. Tests that read gitignored fixtures, local databases, or credentials can silently skip there. For a ticket whose verification depends on untracked material, tell the orchestrator to run it in the main checkout instead.

## It's working if

- When the run mode, branch state, and task graph are clear, it proceeds without unnecessary confirmation; it only pauses when there is an anomaly or ambiguity.
- Re-running `/implement-spec` on an existing `spec/<slug>` resumes without duplicating the Spec branch or Spec PR, and jumps straight to closeout once all tickets have landed.
- Several implementers are running at once whenever the graph allows, not one after another.
- A ticket starts as soon as its last blocker lands on the **Spec branch**, derived from Spec-branch history rather than closed issues.
- Every ticket's trace shows `tdd` running, with a failing test before the code, reusing existing helpers/dependencies without cutting validation or error handling, and the orchestrator delegates all hands-on work (including debugging) to fresh subagents.
- In PR mode, the **Spec PR** opens as a draft right after the **Spec branch**'s first commit and is updated as each **Ticket PR** lands; branches never force push, so inline review comments stay anchored.
- Every ticket lands serially through its own merged **Ticket PR**, and the local **Spec branch** stays synced after each merge.
- Verified closeout fixes land through a merged **Closing PR**, `code-review` reports are commented on the **Spec PR** as soon as `code-review` finishes, and handled outcomes are persisted in the repository's decision ledger (with inline review threads replied/resolved only when present, and dismissed human threads kept OPEN).
- The **Spec PR** body alone tells you which tickets landed, what closeout changed, and the asynchronous review status of each merged **Ticket PR**; its ready state matches whether all those reviews finished with full coverage and it is not itself reviewed, and the final report closes with 1-2 lines noting anything not checked and any known risks.
- In local mode, merges into the **Spec branch** are fast-forwards and the run ends on the **Spec branch** with every ticket resolved.

## Where it fits

`implement-spec` is the build step of the main chain, as the parallel alternative to running [implement](./implement.md) once per ticket:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

Its neighbours are [to-tickets](./to-tickets.md), which declares the blocking edges it reads as a task graph, and [code-review](./code-review.md), which it runs over the **Spec branch** before closing out. [ask-matt](./ask-matt.md) is the router over the whole set when you are not sure which flow you are in.
