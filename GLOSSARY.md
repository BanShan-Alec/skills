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

**Ticket PR**:
A pull request targeting the integration branch that delivers a single ticket during `/implement-spec` PR mode.
_Avoid_: Issue PR

**Spec PR**:
The single pull request targeting the default branch that ships an entire spec from the integration branch, links all merged **Ticket PRs** (and any **Closing PR**), and carries the closing keywords for the spec and every child ticket.
_Avoid_: integration PR

**Closing PR**:
A single-pass pull request targeting the integration branch that lands all verified fixes from `/implement-spec` closeout (`code-review` plus verified asynchronous remote review findings).

**Asynchronous remote review**:
A non-blocking remote review or automated code-review job triggered on a pull request that finishes independently of required baseline checks.

**Review coverage**:
Whether a settled **Asynchronous remote review** evaluated the full intended diff (`complete`) or ended with gaps (`partial` or `failed`), distinct from an unsettled review that is still queued or in progress.

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- A **Spec PR** aggregates one or more **Ticket PRs** and at most one **Closing PR** on the integration branch

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
- `PRs as a request surface` vs `Close work through PRs` in `docs/agents/issue-tracker.md`. Resolved: `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` (whether external PRs enter the triage queue); `Close work through PRs` controls `/implement-spec` delivery mode (`PR mode` vs `local mode`) and is independent of triage.
- "integration PR" vs "Spec PR", and "Issue PR" vs "Ticket PR". Resolved: use **Ticket PR** for per-ticket PRs into the integration branch and **Spec PR** for the final PR into the default branch.
- "completed remote review comments" in `/implement-spec` step 7 conflated two things: reviews that happened to finish before polling vs all **Ticket PR** reviews having settled, and a finished job (`partial` or `failed`) vs full **Review coverage**. Resolved: distinguish unsettled (timed out / in progress) from terminal outcomes (`complete`, `partial`, `failed`) and disclose coverage gaps explicitly.
