# PR mode

Loaded by [`SKILL.md`](SKILL.md) in Step 1 when **PR mode** is active. All PR-mode rules live here.

## Repository PR conventions

Follow any repository-defined PR workflow, skill, or `AGENTS.md` / `CONTRIBUTING.md` conventions captured in Step 1 for creating PRs, checking baseline status, and merging; otherwise use the platform CLI. If a custom repository PR command cannot target `--base <integration-branch>`, surface that gap or follow repository rules rather than falling back to local merges.

## Setup and integration branch

- Leave child tickets open throughout the run so the **Spec PR** closes the spec and every child ticket when merged into the default branch.
- Push the integration branch to the remote immediately after creating it so **Ticket PRs** can target it as their base.

## Ticket PR delivery

Once local verification passes, the implementer subagent pushes its branch and opens a ready **Ticket PR** targeting the integration branch. Put the ticket ID (for example `#<n>`) in the **Ticket PR** title (and reference it in the body) so squash merges preserve the ticket ID in local `git log` for zero-network frontier computation.

## Platform merge sequence and Draft Spec PR

Each serial **merger subagent** lands one **Ticket PR** onto the integration branch in this order:

1. If the ticket branch has merge conflicts with the remote integration branch or repository rules require branches to be up to date before merging, sync the ticket branch with the remote integration branch and push first.
2. Wait until required baseline checks pass, independent of slow asynchronous remote reviews.
3. Merge the **Ticket PR** through the platform PR merge, preferring squash merge (or following the repository's default or documented strategy when squash is disallowed or overridden).
4. Immediately fetch and fast-forward the local integration branch so subsequent worktrees start from the latest tip and local `git log` stays current.

After the first **Ticket PR** merges into the integration branch, the **orchestrator** creates the single draft **Spec PR** targeting the default branch, listing the spec and every child ticket to close and pointing reviewers to the individual **Ticket PRs** for per-ticket review.

## Closeout and Review coverage

Follow any repository-defined review check commands, coverage rules, wait limits, or review discipline already captured in Step 1.

1. **Detect whether asynchronous remote reviews exist**: check the repository conventions captured in Step 1. If none are declared, inspect the single earliest merged **Ticket PR** (already past any trigger window) for non-required review checks or review bot activity. If none exist, record **Review coverage** as `complete` immediately and skip waiting.
2. **Bounded backoff wait**: when asynchronous remote reviews exist, run one batch check across all merged **Ticket PRs** once `code-review` finishes. If any remain queued or in progress, poll only the unsettled **Ticket PRs** on a backoff interval (such as 60-120 seconds) until all finish or the repository's wait limit is reached (defaulting to 10-15 minutes after `code-review` finishes when unspecified).
3. **Binary Review coverage**: classify the overall remote-review result across all merged **Ticket PRs** as:
   - `complete`: every merged **Ticket PR** finished with full coverage (or the repository has no asynchronous remote reviews).
   - `incomplete / gaps`: one or more merged **Ticket PRs** timed out still running, failed, or ended with partial coverage. Keep any produced findings and record each gap rather than retrying in a loop.
4. **Verify before fixing**: verify remote review findings against the code and spec (following repository review discipline and any decision ledger), passing only verified issues alongside `code-review` findings and recording evidence when dismissing false positives or spec-conflicting suggestions.
5. **Single-pass closeout landing**: once the fix subagent confirms local verification passes, push the fix directly to the integration branch. Only if the repository forbids direct pushes to the integration branch, land the fix through one fallback PR targeting the integration branch using the **Platform merge sequence** above. Do not wait for any asynchronous remote review on that fallback PR; proceed directly to **Finalizing the Spec PR** using the **Review coverage** verdict already determined in item 3.

## Finalizing the Spec PR

1. Rewrite the **Spec PR** body (keeping closing references for the spec and every child ticket so the platform closes them when merged into the default branch), link every merged **Ticket PR** (and any fallback closeout PR), and disclose any `incomplete / gaps` items in both the **Spec PR** body and the final report.
2. Comment the `code-review` reports on the **Spec PR**.
3. Apply the binary ready gate:
   - if **Review coverage** is `complete`, mark the **Spec PR** ready for review;
   - if **Review coverage** is `incomplete / gaps`, keep the **Spec PR** in draft so the user can wait for late findings, review the gaps, or intervene.
