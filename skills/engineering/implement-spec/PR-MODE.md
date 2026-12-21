# PR mode

Loaded by [`SKILL.md`](SKILL.md) in Step 1 when **PR mode** is active. All PR-mode rules live here.

## Repository PR conventions

Follow any repository-defined PR workflow, skill, or `AGENTS.md` / `CONTRIBUTING.md` conventions captured in Step 1 for creating PRs, checking baseline status, and merging; otherwise use the platform CLI. If a custom repository PR command cannot target `--base <spec-branch>`, surface that gap or follow repository rules rather than falling back to local merges.

## Setup and Spec PR dashboard

- Push the **Spec branch** immediately so **Ticket PRs** can target it as their base.
- The **orchestrator** opens the single draft **Spec PR** targeting the default branch right after that first commit. Its initial body carries a one-line goal and a link to the spec document snapshot, an unchecked checklist of all tickets (ticket ID, title; the **Ticket PR** link is added when the ticket lands), the closing keywords for the spec and every child ticket, and the line telling reviewers that line-by-line review lives on **Ticket PRs** and the **Closing PR**. It stays in draft as the run's progress dashboard and is marked ready only at closeout.
- Leave child tickets open throughout the run so the **Spec PR** closes the spec and every child ticket when merged into the default branch.
- If the repository conventions captured in Step 1 declare review bots or required checks on default-branch PRs, remind the user once before starting to configure `spec/` branch review skip; this never blocks the run.
- A repository may configure its review bots or CI to skip reviews on `spec/` branches. The skill only sets the naming convention; it never toggles platform review settings itself.
- The **Spec PR** is never itself reviewed: it is not subject to any review gate, its asynchronous reviews are not waited on, and it does not require line-by-line human review. Per-ticket review lives on **Ticket PRs** and closeout review on the **Closing PR**; the final merge decision stays with the user.

## Ticket PR delivery

Once local verification passes, the implementer subagent pushes its branch and opens a ready **Ticket PR** targeting the **Spec branch**. Put the ticket ID (for example `#<n>`) in the **Ticket PR** title (and reference it in the body) so squash merges preserve the ticket ID in local `git log` for zero-network frontier computation.

## Platform merge sequence and dashboard updates

Each serial **merger subagent** lands one **Ticket PR** onto the **Spec branch** in this order:

1. If the ticket branch has merge conflicts with the remote **Spec branch** or repository rules require branches to be up to date before merging, sync the ticket branch with the remote **Spec branch** and push first.
2. Wait until required baseline checks pass, independent of slow asynchronous remote reviews.
3. Merge the **Ticket PR** through the platform PR merge, preferring squash merge (or following the repository's default or documented strategy when squash is disallowed or overridden).
4. Immediately fetch and fast-forward the local **Spec branch** so subsequent worktrees start from the latest tip and local `git log` stays current.
5. Update the **Spec PR** dashboard body to record that ticket as merged: edit only that ticket's line (ticket ID, title, **Ticket PR** link, merged status) and leave the other blocks intact.

## Closeout and asynchronous review status

Follow any repository-defined review check commands, review discipline, or review status reporting already captured in Step 1. Never poll, retry, or wait for asynchronous remote reviews.

1. **Post the code-review reports**: as soon as `code-review` finishes, comment its reports (Standards and Spec axes) verbatim on the **Spec PR**. If verified fixes follow, add a short follow-up comment linking the **Closing PR** and the resolved items.
2. **Verify and fix available findings**: verify findings from `code-review` and from any already-completed asynchronous remote reviews on merged **Ticket PRs** against the code and spec (following repository review discipline and any decision ledger), passing only verified issues and recording evidence when dismissing false positives or spec-conflicting suggestions. Findings from reviews still queued or in progress are left for the user.
3. **Single-pass closeout landing**: when there are verified issues to fix, the single fix subagent pushes its branch and opens a **Closing PR** targeting the **Spec branch** (title carries the closeout reference, body uses `Refs #<n>` for traceability) once local verification passes. A fresh **merger subagent** lands the **Closing PR** through the same platform merge sequence (baseline checks only, preferring squash, fast-forward local **Spec branch**), without waiting for the **Closing PR**'s own asynchronous review. Findings from that review belong to the next `/implement-spec` run. When there are no verified issues, skip the fix subagent and the **Closing PR**. The **Closing PR** is the only non-ticket path into the **Spec branch** in PR mode, so every closeout fix commit is PR-backed; this is a process convention, not a machine-enforced check.
4. **Single status check**: once any closeout fixes have landed on the **Spec branch**, check the current asynchronous remote review status of every merged **Ticket PR** exactly once. If the repository conventions captured in Step 1 declare no asynchronous remote reviews and the single earliest merged **Ticket PR** shows no non-required review checks or review bot activity, record the Spec PR as having no asynchronous remote reviews and skip this check. Report each merged **Ticket PR**'s current state in plain language (queued, in progress, finished with full coverage, failed, or partial coverage). **Closing PR** and **Spec PR** asynchronous reviews are excluded. Any findings from reviews that finished after step 2 are disclosed in the Spec PR body for the user to follow up.

## Finalizing the Spec PR

1. Rewrite the **Spec PR** body with these six fixed blocks:
   - one-line goal and a link to the spec document snapshot / spec issue;
   - ticket checklist: ticket ID, title, **Ticket PR** link, merged status;
   - **Closing PR** link and its review state (finished, pending, or not declared), or `none` when there were no verified issues;
   - per-**Ticket PR** asynchronous review status: one line per merged **Ticket PR** with its link and current state (queued, in progress, finished with full coverage, failed, or partial coverage), or `no asynchronous remote reviews` when the repository has none; list every unfinished **Ticket PR** and note that the user waits for the review and opens a fix PR later;
   - `code-review` report link or summary (full reports are posted as comments when `code-review` finishes);
   - closing keywords for the spec and every child ticket.

   Then add a line telling reviewers that line-by-line review lives on the **Ticket PRs** and the **Closing PR**, and the **Spec PR** itself is not line-by-line reviewed.
2. Apply the ready gate: mark the **Spec PR** ready for review only when every merged **Ticket PR**'s asynchronous review has finished with full coverage, or the repository has no asynchronous remote reviews. If any merged **Ticket PR** is still queued or in progress, failed, or ended with partial coverage, keep the **Spec PR** in draft and list each such **Ticket PR** and its current state in the body for the user to wait on and fix later.
