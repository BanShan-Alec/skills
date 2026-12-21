# Matt Pocock Skills

A collection of agent skills (slash commands and behaviors) loaded by Claude Code. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup-matt-pocock-skills`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues: GitHub Issues, Linear, a local `.scratch/` markdown convention, or similar. Skills like `to-tickets`, `to-spec`, and `triage` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker**: a bug, task, spec, or slice produced by `to-tickets`.
_Avoid_: ticket (use only when quoting external systems that call them tickets, or for a **Decision ticket**, see below)

**Decision ticket**:
A `wayfinder` unit: a child **Issue** of a `wayfinder:map` holding a *question* whose resolution is a decision, not a slice of a build to execute. The **decision** qualifier is what keeps it distinct from an implementation ticket; `wayfinder` introduces the term, then uses "ticket".

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `docs/agents/triage-labels.md`.

**Spec branch**:
The single branch that holds all work for one spec (including the spec document snapshot), in a strict one-to-one mapping with that spec. Named `spec/<slug>`.
_Avoid_: integration branch

**Ticket PR**:
A pull request targeting the **Spec branch** that delivers a single ticket during `/implement-spec` PR mode.
_Avoid_: Issue PR

**Spec PR**:
The single pull request targeting the default branch for one spec, opened as a draft from the first commit on its **Spec branch**, kept as the run's progress dashboard, and marked ready at closeout while carrying the closing keywords for the spec and every child ticket. It is not itself reviewed; per-ticket review lives on **Ticket PRs** and closeout review on the **Closing PR**.
_Avoid_: integration PR, dashboard PR

**Closing PR**:
A pull request targeting the **Spec branch** that carries the verified fixes from `/implement-spec` closeout, and the only non-ticket path into the **Spec branch** in PR mode.
_Avoid_: fallback PR, closeout PR

**Asynchronous remote review**:
A non-blocking remote review or automated code-review job triggered on a pull request that finishes independently of required baseline checks.

**Review coverage**:
Binary verdict across all merged **Ticket PRs**' **Asynchronous remote reviews** at `/implement-spec` closeout: `complete` (every merged **Ticket PR** finished with full coverage, or the repository has no asynchronous remote reviews, allowing the **Spec PR** to turn ready) vs `incomplete / gaps` (any **Ticket PR** timed out still running, failed, or ended with partial coverage, keeping the **Spec PR** in draft with gaps disclosed). **Closing PR** and **Spec PR** reviews are excluded from the verdict.

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- One spec maps to one **Spec branch**
- A **Spec PR** aggregates one or more **Ticket PRs** and at most one **Closing PR** on the **Spec branch**
- A **Closing PR** targets the **Spec branch** and carries closeout fixes

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
- `PRs as a request surface` vs `Close work through PRs` in `docs/agents/issue-tracker.md`. Resolved: `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` (whether external PRs enter the triage queue); `Close work through PRs` controls `/implement-spec` delivery mode (`PR mode` vs `local mode`) and is independent of triage.
- "integration PR" vs "Spec PR", and "Issue PR" vs "Ticket PR". Resolved: use **Ticket PR** for per-ticket PRs into the **Spec branch** and **Spec PR** for the final PR into the default branch.
- "integration branch" vs "Spec branch". Resolved: use **Spec branch** (strict 1:1 with a spec, including the spec document; split the spec if multiple branches are needed), aligning with **Spec PR**.
- "completed remote review comments" in `/implement-spec` step 7 conflated partial/failed jobs and timed-out jobs with full coverage. Resolved: collapse closeout settlement into a binary **Review coverage** verdict (`complete` vs `incomplete / gaps`), keeping the **Spec PR** in draft whenever any gap or timeout remains and disclosing all gaps explicitly.
- Spec PR role and the reintroduction of the **Closing PR**. Resolved: the **Spec PR** opens at Step 3 as a progress dashboard and stays the closing-keyword carrier into the default branch; the **Closing PR** carries closeout fixes into the **Spec branch**, is excluded from **Review coverage**, and findings from its own review go to the next `/implement-spec` run.
