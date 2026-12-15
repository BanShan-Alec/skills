---
name: implement-spec
description: >-
  [matt] 按照 /to-spec 和 /to-tickets 产出的规格与工单实施代码。
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work. Determine the run mode from the issue tracker configuration (`Close work through PRs: yes/no`) or an explicit user request:

- **PR mode** (when `Close work through PRs: yes`, or the user asks for PRs): every ticket lands on the integration branch through its own **Ticket PR**, and the run ships through one **Spec PR** targeting the default branch. Follow any repository-defined PR workflow, skill, or `AGENTS.md` / `CONTRIBUTING.md` conventions for creating PRs, checking baseline status, and merging; otherwise use the platform CLI. If a custom repository PR command cannot target `--base <integration-branch>`, surface that gap or follow repository rules rather than falling back to local merges.
- **Local mode** (when `Close work through PRs: no`, or the configured tracker is local markdown and no PR was requested): tickets merge locally and the run stops on the integration branch.

If the issue tracker is a remote-hosted platform (such as GitHub or GitLab) and its configuration omits `Close work through PRs`, check the repository's `AGENTS.md` and `CONTRIBUTING.md` for PR delivery rules; if still ambiguous, ask the user before starting instead of silently falling back to local mode. Note that `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` and never disables PR mode.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed. Track which tickets have merged into the integration branch yourself to compute the frontier rather than relying on the issue tracker's closed state mid-run.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec, tickets, and issue tracker configuration to understand the task graph and settle the run mode (**PR mode** or **local mode**) before creating any branch or worktree. In **PR mode**, leave child tickets open during the run so the **Spec PR** closes them when merged into the default branch rather than closing them manually mid-run.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets: relevant codebase files or external documentation. Ensure the exploration subagent can save files; it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. In **PR mode**, push the integration branch to the remote immediately so **Ticket PRs** can target it as their base; after the first merge in step 5, open a draft **Spec PR** targeting the default branch, listing the spec and every ticket to close and pointing reviewers to the individual **Ticket PRs** for per-ticket review.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Task requirements and implementer instructions should match the conversation language (if conversing in Chinese, communicate and instruct in Chinese). Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch and confirms local verification passes before reporting done;
   - in **PR mode**, pushes its branch once verification passes and opens a ready **Ticket PR** targeting the integration branch, referencing its ticket in the PR body for traceability.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a fresh **merger subagent**:
   - in **PR mode**, wait for required baseline checks (proceed without waiting for slow asynchronous remote reviews). If the remote integration branch has moved ahead, sync the ticket branch with it and push first. Merge the **Ticket PR** through the platform PR merge, preferring squash merge (or following the repository's default or documented strategy when squash is disallowed or overridden), then immediately fetch and fast-forward the local integration branch so subsequent worktrees start from the latest tip;
   - in **local mode**, merge the ticket branch locally into the integration branch.

6. Record the merged ticket in your own frontier state. If this unblocks new tickets, kick off more **implementer subagents** for them to maintain maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch. In **PR mode**, settle asynchronous remote reviews across all merged **Ticket PRs** (following any repository-defined review check commands, coverage verdict rules, wait limits, or review discipline in `AGENTS.md`, `CONTRIBUTING.md`, or repository skills):
   - overlap waiting with `code-review`: if any merged **Ticket PR** still has an asynchronous remote review queued or in progress, wait until it reaches a terminal state or hits the repository's wait limit (defaulting to up to 10-15 minutes after `code-review` finishes when unspecified);
   - classify every merged **Ticket PR**'s remote review outcome as **complete** (full coverage), **partial / failed** (terminal state without full coverage: keep any produced findings, record the coverage gap rather than retrying in a loop), or **timed out** (still in progress after the wait limit: record as unsettled);
   - verify remote review findings against the code and spec before acting (following repository review discipline and any decision ledger), passing only verified issues alongside the `code-review` findings and recording evidence when dismissing false positives or spec-conflicting suggestions.
   If there are verified issues to fix, fix all of them in a single fresh **implementer subagent**. In **PR mode**, land those fixes through one **Closing PR** targeting the integration branch, merged via platform PR merge after required baseline checks pass (preferring squash and following repository conventions), then fetch and fast-forward the local integration branch; route every change to the integration branch through a PR rather than pushing directly. Treat the **Closing PR** as a single closeout pass: proceed without waiting for the **Closing PR**'s own asynchronous remote review, and note its pending status in the final report. If there are no verified issues, skip the fix subagent and **Closing PR**.

8. In **PR mode**, confirm the draft **Spec PR** links every merged **Ticket PR** (and the **Closing PR**, if any), lists the spec and every ticket to close (so the platform closes them when the **Spec PR** merges into the default branch), and records any remote review coverage gaps (partial, failed, or timed-out **Ticket PRs**) plus the unawaited **Closing PR** review status in both the **Spec PR** body and the final report. If any merged **Ticket PR** still has an unsettled (timed-out / in-progress) asynchronous remote review, keep the **Spec PR** in draft so the user can wait for late findings or intervene; once every merged **Ticket PR**'s asynchronous remote review has reached a terminal state (including partial or failed, with coverage gaps explicitly disclosed), mark the **Spec PR** ready for review so the user can review and decide whether to merge or re-run. In **local mode**, resolve each ticket the way the issue tracker closes work, and report the integration branch.

9. Clean up all **implementer subagent** worktrees.
