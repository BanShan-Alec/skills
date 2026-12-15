# PR mode

Loaded by [`SKILL.md`](SKILL.md) when **PR mode** is active. All PR-mode rules live here.

## Repository PR conventions

Follow any repository-defined PR workflow, skill, or `AGENTS.md` / `CONTRIBUTING.md` conventions for creating PRs, checking baseline status, and merging; otherwise use the platform CLI. If a custom repository PR command cannot target `--base <integration-branch>`, surface that gap or follow repository rules rather than falling back to local merges.

## Step 3: Publish the integration branch

Push the integration branch to the remote immediately after creating it so **Ticket PRs** can target it as their base.

## Step 4: Open a Ticket PR

Once local verification passes, the implementer subagent pushes its branch and opens a ready **Ticket PR** targeting the integration branch. Include the ticket reference (for example `#<n>`) in the **Ticket PR** title or body so merged **Ticket PRs** reliably identify landed tickets when recomputing the frontier.

## Step 5: Serial platform merge and Draft Spec PR

Run fresh **merger subagents** serially, one ticket at a time:

1. Merge as soon as required baseline checks pass, independent of slow asynchronous remote reviews.
2. If the remote integration branch has moved ahead, sync the ticket branch with it and push first.
3. Merge the **Ticket PR** through the platform PR merge, preferring squash merge (or following the repository's default or documented strategy when squash is disallowed or overridden).
4. Immediately fetch and fast-forward the local integration branch so subsequent worktrees start from the latest tip.

After the first **Ticket PR** merges into the integration branch, the **orchestrator** creates the single draft **Spec PR** targeting the default branch, listing the spec and every child ticket to close and pointing reviewers to the individual **Ticket PRs** for per-ticket review.

## Step 7: Binary asynchronous remote-review settlement and closeout fix

Follow any repository-defined review check commands, coverage rules, wait limits, or review discipline in `AGENTS.md`, `CONTRIBUTING.md`, or repository skills.

1. **Check whether asynchronous remote reviews exist**: check `AGENTS.md`, `CONTRIBUTING.md`, and repo skills for declared remote reviews. If none are declared, inspect earlier merged **Ticket PRs** (past any trigger window) for non-required review checks or review bot activity. If none exist, record the remote-review verdict as **complete** immediately and skip waiting.
2. **Bounded wait**: when asynchronous remote reviews exist, overlap waiting with `code-review` until every merged **Ticket PR** finishes or hits the repository's wait limit (defaulting to 10-15 minutes after `code-review` finishes when unspecified).
3. **Binary verdict**: classify the overall remote-review result across all merged **Ticket PRs** as:
   - **complete**: every merged **Ticket PR**'s asynchronous remote review finished with full coverage.
   - **incomplete / gaps**: one or more merged **Ticket PRs** timed out still running, failed, or ended with partial coverage. Keep any produced findings and record each gap rather than retrying in a loop.
4. **Verify before fixing**: verify remote review findings against the code and spec (following repository review discipline and any decision ledger), passing only verified issues alongside `code-review` findings and recording evidence when dismissing false positives or spec-conflicting suggestions.
5. **Single-pass closeout fix**: if verified issues exist, fix all of them in a single fresh **implementer subagent**, confirm local verification passes, and push the fix directly to the integration branch. Only if the repository forbids direct pushes to the integration branch, land the fix through one fallback PR targeting the integration branch, merged via platform PR merge as soon as required baseline checks pass (preferring squash and following repository conventions), then fetch and fast-forward the local integration branch. Treat closeout fixes as a single pass and proceed directly to Step 8.

## Step 8: Finalize the Spec PR (strict binary gate)

1. Rewrite the **Spec PR** body (keeping closing references for the spec and every child ticket so the platform closes them when merged into the default branch), link every merged **Ticket PR** (and any fallback closeout PR), and disclose any **incomplete / gaps** items in both the **Spec PR** body and the final report.
2. Comment the `code-review` reports on the **Spec PR**.
3. Apply the binary ready gate:
   - if the asynchronous remote-review verdict is **complete**, mark the **Spec PR** ready for review;
   - if the verdict is **incomplete / gaps**, keep the **Spec PR** in draft so the user can wait for late findings, review the gaps, or intervene.
