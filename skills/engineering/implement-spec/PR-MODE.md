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

## Closeout and Review coverage

Follow any repository-defined review check commands, coverage rules, wait limits, or review discipline already captured in Step 1.

1. **Post the code-review reports**: as soon as `code-review` finishes, comment its reports (Standards and Spec axes) verbatim on the **Spec PR**. If verified fixes follow, add a short follow-up comment linking the **Closing PR** and the resolved items.
2. **Detect whether asynchronous remote reviews exist**: check the repository conventions captured in Step 1. If none are declared, inspect the single earliest merged **Ticket PR** (already past any trigger window) for non-required review checks or review bot activity. If none exist, record **Review coverage** as `complete` immediately and skip waiting.
3. **Bounded backoff wait**: when asynchronous remote reviews exist, run one batch check across all merged **Ticket PRs** once `code-review` finishes. If any remain queued or in progress, poll only the unsettled **Ticket PRs** on a backoff interval (such as 60-120 seconds) until all finish or the repository's wait limit is reached (defaulting to 10-15 minutes after `code-review` finishes when unspecified).
4. **Binary Review coverage**: classify the overall remote-review result across all merged **Ticket PRs** as follows; **Closing PR** and **Spec PR** asynchronous reviews are excluded from **Review coverage**:
   - `complete`: every merged **Ticket PR** finished with full coverage (or the repository has no asynchronous remote reviews).
   - `incomplete / gaps`: one or more merged **Ticket PRs** timed out still running, failed, or ended with partial coverage. Keep any produced findings and record each gap rather than retrying in a loop.
5. **Verify before fixing**: verify remote review findings against the code and spec (following repository review discipline and any decision ledger), passing only verified issues alongside `code-review` findings and recording evidence when dismissing false positives or spec-conflicting suggestions.
6. **Single-pass closeout landing**: when there are verified issues to fix, the single fix subagent pushes its branch and opens a **Closing PR** targeting the **Spec branch** (title carries the closeout reference, body uses `Refs #<n>` for traceability) once local verification passes. A fresh **merger subagent** lands the **Closing PR** through the same platform merge sequence (baseline checks only, preferring squash, fast-forward local **Spec branch**), without waiting for the **Closing PR**'s own asynchronous review. Findings from that review belong to the next `/implement-spec` run. When there are no verified issues, skip the fix subagent and the **Closing PR**. The **Closing PR** is the only non-ticket path into the **Spec branch** in PR mode, so every closeout fix commit is PR-backed; this is a process convention, not a machine-enforced check.

## Finalizing the Spec PR

1. Rewrite the **Spec PR** body with these six fixed blocks:
   - one-line goal and a link to the spec document snapshot / spec issue;
   - ticket checklist: ticket ID, title, **Ticket PR** link, merged status;
   - **Closing PR** link and its review state (finished, pending, or not declared), or `none` when there were no verified issues;
   - **Review coverage** verdict and gap details;
   - `code-review` report link or summary (full reports are posted as comments when `code-review` finishes);
   - closing keywords for the spec and every child ticket.

   Then add a line telling reviewers that line-by-line review lives on the **Ticket PRs** and the **Closing PR**, and the **Spec PR** itself is not line-by-line reviewed.
2. Apply the binary ready gate once any closeout fixes have landed on the **Spec branch** through a **Closing PR** (or immediately when there were no verified issues to fix):
   - if **Review coverage** is `complete`, mark the **Spec PR** ready for review;
   - if **Review coverage** is `incomplete / gaps`, keep the **Spec PR** in draft so the user can wait for late findings, review the gaps, or intervene.
