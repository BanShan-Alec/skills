# Open the Spec PR at branch creation as a progress dashboard, and reintroduce a Closing PR

`implement-spec` used to create its draft Spec PR only after the first Ticket PR merged, because a branch with no commits cannot open a PR and an early PR attracts review-bot noise. That kept the run's progress invisible on the platform and mixed closeout fixes into direct pushes to the Spec branch, which made legitimate closeout commits indistinguishable from unreviewed bypasses.

We decided to make the spec document snapshot the first commit on the Spec branch (at `.agents/specs/<slug>/spec.md`), open the single draft Spec PR right after that commit as the run's progress dashboard, and carry Step 7 closeout fixes through a Closing PR targeting the Spec branch. The Spec PR keeps the closing keywords (only a PR merged into the default branch can close issues), is updated by each merger subagent as tickets land, and turns ready only once the Closing PR has merged and every merged Ticket PR's asynchronous review has finished with full coverage (or the repository has no asynchronous remote reviews). The Spec PR is never itself reviewed: asynchronous reviews are not waited on and line-by-line human review is not required, because per-ticket review lives on Ticket PRs and closeout review on the Closing PR; the final merge decision stays with the user. The `code-review` reports are commented on the Spec PR as soon as `code-review` finishes in Step 7, and the final body carries six fixed blocks (goal and spec link, ticket checklist, Closing PR and its review state, per-Ticket PR asynchronous review status, report link or summary, closing keywords). The asynchronous review status of merged Ticket PRs is checked once after closeout fixes land, never polled; any review still queued or in progress keeps the Spec PR in draft for the user to wait on and fix later. Closing PR reviews do not block merging or gate the Spec PR; their findings belong to the next `/implement-spec` run. The Spec branch is named `spec/<slug>` so repositories can configure review bots and CI to skip reviews on it.

## Considered options

- Keep opening the Spec PR after the first Ticket PR merges (the previous approach): avoids early review noise, but gives no platform-visible progress and forces closeout fixes to push directly to the Spec branch.
- Open the Spec PR early and keep closeout fixes as direct pushes: simpler, but leaves no way to separate legitimate closeout commits from unreviewed pushes.
- Add a third PR type for Closing PR review follow-ups: rejected; those findings belong to the next `/implement-spec` run, so no new term is needed.

## Consequences

- The `spec/<slug>` naming convention is advisory: the skill sets the name and states the intent, while each repository configures its own bots and CI to skip reviews on `spec/` branches.
- Only merged Ticket PRs' asynchronous reviews gate the Spec PR; the Closing PR and its review state are disclosed in the Spec PR body instead of being gated, and unfinished reviews are left for the user to wait on and fix later.
