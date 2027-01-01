---
name: implement-spec
description: >-
  [matt] 按照 /to-spec 和 /to-tickets 产出的规格与工单实施代码。
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **Spec branch**, with every ticket resolved the way the issue tracker closes work. Settle the run mode from the issue tracker configuration (`Close work through PRs: yes/no`) or an explicit user request before creating any branch or worktree:

- **PR mode** (`Close work through PRs: yes`, or the user asks for PRs): tickets land on the **Spec branch** via **Ticket PRs**, the single **Spec PR** targeting the default branch opens as a draft progress dashboard from the **Spec branch**'s first commit, closeout fixes land via a **Closing PR**, and the **Spec PR** ships the spec.
- **Local mode** (`Close work through PRs: no`, or a local markdown tracker with no PR requested): tickets merge locally into the **Spec branch** and the run ends on that branch.

If the issue tracker is a remote-hosted platform (such as GitHub or GitLab) and its configuration omits `Close work through PRs`, check `AGENTS.md` and `CONTRIBUTING.md` for PR delivery rules; if still ambiguous, ask the user before starting rather than silently falling back to local mode. Note that `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` and never disables PR mode.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them, so there is always a ready **frontier** of tickets whose blockers have landed. Read the static blocking graph once in Step 1 (re-reading from the tracker only after context compaction), and compute the frontier from that graph plus the tickets already landed on the **Spec branch** (`git log <base>..<spec-branch>` via ticket IDs in commit or squash titles, falling back to merged **Ticket PRs** if needed), rather than relying on the tracker's closed state mid-run.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec, tickets, issue tracker configuration, and repository conventions (`AGENTS.md`, `CONTRIBUTING.md`, or relevant repo skills) to capture the static task graph and settle the run mode (**PR mode** or **local mode**). In **PR mode**, read [`PR-MODE.md`](PR-MODE.md) now; it is the single source of truth for all PR-mode rules. Check whether the **Spec branch** `spec/<slug>` (and, in **PR mode**, its **Spec PR**) already exists to determine whether this is a fresh run or a resume. Proceed directly when everything is unambiguous; pause for a brief 2-3 line confirmation before creating branches or PRs only when there is an anomaly or ambiguity (for example, multiple similar `spec/` branches making fresh-vs-resume uncertain, a flat multi-ticket graph with no blocking edges that looks incomplete, or missing PR-mode configuration).

2. (optional) Use a fresh **exploration subagent** to conduct any exploration required by the tickets: relevant codebase files or external documentation. Ensure it can save files; it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Prepare the **Spec branch** named `spec/<slug>` (slug derived from the spec title in kebab-case ASCII):
   - **Fresh run**: create `spec/<slug>` with the spec document snapshot as its first commit at `.agents/specs/<slug>/spec.md`. In **PR mode**, publish the branch and open the single draft **Spec PR** per `PR-MODE.md`.
   - **Resume** (`spec/<slug>` already exists locally or on the remote): switch to and sync the existing **Spec branch** without recreating it or duplicating the spec snapshot commit; in **PR mode**, reuse the existing **Spec PR** (or open one initialized from landed tickets if missing). Compute the remaining ready **frontier** from the static blocking graph and `git log`; if every ticket has already landed, skip Steps 4-6 and proceed directly to Step 7.

4. For each ticket on the ready **frontier**, launch a fresh **implementer subagent** in its own worktree on its own branch. Match task instructions to the conversation language (if conversing in Chinese, instruct and communicate in Chinese). Each implementer subagent:
   - confirms its worktree is based on the **Spec branch** before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket, preferring existing codebase helpers, house components, standard library features, and installed dependencies over unrequested abstractions or new packages, without cutting trust-boundary validation, error handling, or security checks;
   - merges the **Spec branch** tip into its own branch (normal merge commit, no force push) and confirms local verification passes;
   - in **local mode**, includes its ticket ID (for example `#<n>`) in its commit message so landed tickets stay verifiable from `git log`;
   - in **PR mode**, opens its **Ticket PR** per `PR-MODE.md`.

5. Once an **implementer subagent** completes, merge its work to the **Spec branch** with a fresh **merger subagent**. Run merger subagents serially, one ticket at a time:
   - in **local mode**, merge the ticket branch locally into the **Spec branch**;
   - in **PR mode**, execute the platform merge sequence in `PR-MODE.md`.

6. Recompute the ready **frontier** from the static blocking graph and landed tickets on the **Spec branch**. Kick off fresh **implementer subagents** for newly unblocked tickets to maintain maximum concurrency.

7. Once all tickets have landed on the **Spec branch**, call the Skill tool with `code-review` on the **Spec branch**. In **PR mode**, collect unhandled asynchronous remote review findings on merged **Ticket PRs** (respecting any existing repository decision ledger), post the `code-review` reports to the **Spec PR**, land verified fixes through a **Closing PR**, record outcomes in the ledger (and reply/resolve only when real unresolved inline review threads exist), and check the current asynchronous remote review status once, all per `PR-MODE.md`. If there are verified issues to fix, fix all of them in a single fresh **implementer subagent** and confirm local verification passes before landing the fix on the **Spec branch**. If there are no verified issues, skip the fix subagent (in **PR mode**, still record dismissed outcomes in the ledger and handle any real unresolved inline threads per `PR-MODE.md`).

8. Close out the run:
   - in **PR mode**, finalize the **Spec PR** per `PR-MODE.md`;
   - in **local mode**, resolve each ticket the way the issue tracker closes work, and report the **Spec branch**.

   End your final report with 1-2 lines stating what was not checked (skipped checks, unfinished asynchronous reviews, or unverified environments) and any known risks the user should know about.

9. Clean up all **implementer subagent** worktrees.
