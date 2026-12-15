---
name: implement-spec
description: >-
  [matt] 按照 /to-spec 和 /to-tickets 产出的规格与工单实施代码。
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work. Settle the run mode from the issue tracker configuration (`Close work through PRs: yes/no`) or an explicit user request before creating any branch or worktree:

- **PR mode** (`Close work through PRs: yes`, or the user asks for PRs): tickets land on the integration branch via **Ticket PRs**, and the spec ships via one **Spec PR** targeting the default branch. When PR mode is active, read [`PR-MODE.md`](PR-MODE.md) before Step 3; it defines Ticket PR delivery, serial platform merging, the Spec PR, and closeout.
- **Local mode** (`Close work through PRs: no`, or a local markdown tracker with no PR requested): tickets merge locally into the integration branch and the run ends on that branch.

If the issue tracker is a remote-hosted platform (such as GitHub or GitLab) and its configuration omits `Close work through PRs`, check `AGENTS.md` and `CONTRIBUTING.md` for PR delivery rules; if still ambiguous, ask the user before starting rather than silently falling back to local mode. Note that `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` and never disables PR mode.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them, so there is always a ready **frontier** of tickets whose blockers have landed. Compute the frontier from the issue tracker's blocking graph and the tickets already landed on the integration branch (merged **Ticket PRs** in PR mode, or integration-branch commits in local mode), rather than relying on the tracker's closed state mid-run.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec, tickets, and issue tracker configuration to understand the task graph and settle the run mode (**PR mode** or **local mode**). In **PR mode**, read [`PR-MODE.md`](PR-MODE.md) now and leave child tickets open during the run so the **Spec PR** closes them on merge into the default branch.

2. (optional) Use a fresh **exploration subagent** to conduct any exploration required by the tickets: relevant codebase files or external documentation. Ensure it can save files; it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. In **PR mode**, follow [`PR-MODE.md`](PR-MODE.md) to publish the integration branch as the base for **Ticket PRs**.

4. For each ticket on the ready **frontier**, launch a fresh **implementer subagent** in its own worktree on its own branch. Match task instructions to the conversation language (if conversing in Chinese, instruct and communicate in Chinese). Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch, confirms local verification passes, and references its ticket ID (for example `#<n>`) in its commit message (local mode) or **Ticket PR** title/body (PR mode) so landed tickets remain verifiable from repository history;
   - in **PR mode**, completes the Ticket PR handoff defined in [`PR-MODE.md`](PR-MODE.md).

5. Once an **implementer subagent** completes, merge its work to the integration branch with a fresh **merger subagent**. Run merger subagents serially, one ticket at a time:
   - in **PR mode**, follow the platform merge, local fast-forward, and Draft **Spec PR** steps in [`PR-MODE.md`](PR-MODE.md);
   - in **local mode**, merge the ticket branch locally into the integration branch.

6. Recompute the ready **frontier** from the issue graph and landed tickets on the integration branch. Kick off fresh **implementer subagents** for newly unblocked tickets to maintain maximum concurrency.

7. Once all tickets have landed on the integration branch, call the Skill tool with `code-review` on the integration branch. In **PR mode**, also run the closeout remote-review check in [`PR-MODE.md`](PR-MODE.md). If there are verified issues to fix, fix all of them in a single fresh **implementer subagent**, confirming local verification passes before landing the fix on the integration branch (following [`PR-MODE.md`](PR-MODE.md) in PR mode). If there are no verified issues, skip the fix subagent.

8. Close out the run:
   - in **PR mode**, finalize the **Spec PR** following [`PR-MODE.md`](PR-MODE.md);
   - in **local mode**, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
