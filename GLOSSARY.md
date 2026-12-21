# Matt Pocock Skills

A collection of agent skills (slash commands and behaviors) loaded by Claude Code. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup-matt-pocock-skills`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues: GitHub Issues, Linear, a local `.scratch/` markdown convention, or similar. Skills like `to-tickets`, `to-spec`, and `triage` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker**: a bug, task, spec, or slice produced by `to-tickets`.
_Avoid_: ticket in domain prose; keep it for **Decision ticket**, **Ticket PR**, skill names such as `to-tickets`, and prose that refers to the **Issues** produced by `to-tickets`

**Decision ticket**:
A `wayfinder` unit: a child **Issue** of a `wayfinder:map` holding a *question* whose resolution is a decision, not a slice of a build to execute. The **decision** qualifier is what keeps it distinct from an implementation ticket; `wayfinder` introduces the term, then uses "ticket".

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `docs/agents/triage-labels.md`.

**Orchestrator**:
The main-session agent that runs one `/implement-spec` run: it settles the run mode, computes the **Frontier**, dispatches fresh-context subagents, and owns **Closeout**.
_Avoid_: main agent, coordinator

**Frontier**:
The set of **Issues** whose blocking edges have all landed and which are therefore ready to start; the **Orchestrator** recomputes it from the static task graph plus **Spec branch** history.
_Avoid_: ready queue, next batch

**Closeout**:
The final phase of an `/implement-spec` run after every **Issue** has landed on the **Spec branch**: `code-review`, verified fixes through a **Closing PR**, the single **Asynchronous remote review** status check, and finalizing the **Spec PR**.
_Avoid_: wrap-up, closing phase

**Spec branch**:
The single branch that holds all work for one spec (including the spec document snapshot), in a strict one-to-one mapping with that spec. Named `spec/<slug>`.
_Avoid_: integration branch

**Ticket PR**:
A pull request targeting the **Spec branch** that delivers a single **Issue** during `/implement-spec` PR mode.
_Avoid_: Issue PR

**Spec PR**:
The single pull request targeting the default branch for one spec, opened as a draft from the first commit on its **Spec branch**, kept as the run's progress dashboard, and marked ready at closeout while carrying the closing keywords for the spec and every child **Issue**. It is not itself reviewed; per-ticket review lives on **Ticket PRs** and closeout review on the **Closing PR**.
_Avoid_: integration PR, dashboard PR

**Closing PR**:
A pull request targeting the **Spec branch** that carries the verified fixes from `/implement-spec` closeout, and the only non-ticket path into the **Spec branch** in PR mode.
_Avoid_: fallback PR, closeout PR

**Asynchronous remote review**:
A non-blocking remote review or automated code-review job triggered on a pull request that finishes independently of required baseline checks.

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time
- A **Decision ticket** is an **Issue** (a child of a `wayfinder:map`)
- One spec maps to one **Spec branch**
- An **Orchestrator** runs one `/implement-spec` and dispatches fresh-context subagents
- The **Frontier** is computed from the task graph and the **Spec branch**
- A **Spec PR** aggregates one or more **Ticket PRs** and at most one **Closing PR** on the **Spec branch**
- A **Closing PR** targets the **Spec branch** and carries closeout fixes

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it. Resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager". Resolved: collapsed into **Issue tracker**.
- `PRs as a request surface` vs `Close work through PRs` in `docs/agents/issue-tracker.md`. Resolved: `PRs as a request surface` (or `MRs as a request surface`) applies only to `/triage` (whether external PRs enter the triage queue); `Close work through PRs` controls `/implement-spec` delivery mode (`PR mode` vs `local mode`) and is independent of triage.
- "integration PR" vs "Spec PR", and "Issue PR" vs "Ticket PR". Resolved: use **Ticket PR** for per-ticket PRs into the **Spec branch** and **Spec PR** for the final PR into the default branch.
- "integration branch" vs "Spec branch". Resolved: use **Spec branch** (strict 1:1 with a spec, including the spec document; split the spec if multiple branches are needed), aligning with **Spec PR**.
- "completed remote review comments" in `/implement-spec` step 7 conflated partial/failed jobs and timed-out jobs with full coverage. Resolved: drop the binary verdict term; list each merged **Ticket PR**'s **Asynchronous remote review** status directly in the **Spec PR** body, check it once after closeout fixes land, and keep the **Spec PR** in draft whenever any review is still queued or in progress, failed, or ended with partial coverage.
- Spec PR role and the reintroduction of the **Closing PR**. Resolved: the **Spec PR** opens at Step 3 as a progress dashboard and stays the closing-keyword carrier into the default branch; the **Closing PR** carries closeout fixes into the **Spec branch**, its review does not gate the **Spec PR**, and findings from its own review go to the next `/implement-spec` run.
- "Issue" vs "ticket". Resolved: **Issue** is the canonical term for tracked work; `ticket` stays in skill names (`to-tickets`), **Decision ticket**, **Ticket PR**, and prose that refers to the **Issues** produced by `to-tickets`.
- "统筹 agent" vs "编排 agent" vs "orchestrator". Resolved: **Orchestrator** is the canonical term; Chinese docs render it as 编排 agent.
