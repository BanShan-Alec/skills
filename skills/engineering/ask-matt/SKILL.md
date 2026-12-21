---
name: ask-matt
description: >-
  [matt] 不知道该用哪个技能时，帮你挑选合适的技能或流程。
disable-model-invocation: true
---

# Ask Matt

You don't remember every skill, so ask.

Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

A **flow** is a path through the skills. Most paths run along one **main flow**, and several **on-ramps** merge onto it. Everything else is standalone, or a vocabulary layer that runs underneath.

## The main flow: idea → ship

The route most work travels. You have an idea and want it built.

1. **Sharpen the idea.** Start with **`/brainstorming`** when the idea is still vague and no design exists (it works for both software projects and non-code work): it explores intent in conversation, runs the decision tree through `/grilling`, and stops at an approved design, then hands software work off to `/to-spec`. Start with **`/grill-with-docs`** when a design or plan already exists in a repo: it is stateful, retaining what it learns in `GLOSSARY.md` and ADRs. Have a concrete plan or decision outside a repo (or want no files)? Use `/grill-me` instead, covered under Standalone. All three run the same `grilling` primitive; the difference is whether a design already exists, whether there is a repo to leave a paper trail in, and whether you want open exploration before the decision tree.
2. **Branch: can you settle every question in conversation?** If a question needs a runnable answer (state, business logic, a UI you have to see), detour through a prototype, bridged by **`/handoff`** in both directions (a prototype lives in its own directory, which is exactly what `/handoff` is for; see Phase boundaries):
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back what you learned, and reference it from the original idea thread.
3. **Branch: is this a multi-session build?**
   - **Yes** → **`/to-spec`** (turn the thread into a spec), then **`/to-tickets`** to split it into tracer-bullet tickets, each declaring its **blocking edges**. Then work the tickets one of two ways:
     - **`/implement`** per ticket, **`/clear`ing context between each one**. On a local tracker that's one file per ticket under `.scratch/<feature>/issues/`, worked blockers-first by hand; on a real tracker the edges become native blocking links, so any ticket whose blockers are done can be grabbed. Each run needs only its ticket and the spec, so the last one's context is disposable.
     - **`/implement-spec`** for the whole spec in one run. It reads the tickets as a **task graph**, runs implementer subagents across the ready **frontier** in parallel, and lands everything on one **Spec branch** (via per-ticket **Ticket PRs** into the **Spec branch**, a draft **Spec PR** progress dashboard, and a **Closing PR** for closeout fixes in PR mode, or local merges offline). Reach for it when you'd rather orchestrate the build than drive each ticket yourself.
   - **No** → **`/implement`** right here, in the same context window.

   Either way, the code gets built by driving **`/tdd`** (one red-green slice at a time) and closes out with **`/code-review`**, a read-only two-axis review (**Standards**, covering Quality, Reuse, and Efficiency across 1-2 subagents, plus **Spec**) of the changes since a fixed point, including uncommitted work. `/implement` runs both per ticket; `/implement-spec`'s implementers each drive `/tdd`, and it runs one `/code-review` over the **Spec branch** (in PR mode, also checking the current asynchronous remote review status of merged **Ticket PRs** once, landing verified fixes via a **Closing PR**, and marking the **Spec PR** ready only when every Ticket PR review has finished with full coverage). Reach for **`/tdd`** on its own when you just want to build a concrete behaviour test-first without a full spec, and **`/code-review`** on its own whenever you want to review a branch, PR, or work in progress against a fixed point.

   When the work goes up as a pull request, **`/pr`** shapes the body: the smallest visual that shows the change, before/after evidence that it works, and a one-way or two-way door call. It's model-invoked, so the agent reaches for it whenever it writes a PR.

4. **`/retro`** closes the loop. After a build, and especially one that went sideways, it looks back over the session and suggests changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. Mechanical mistakes become deterministic checks; judgement calls become coding standards. The next build then starts from a better environment.

### Context hygiene

Keep steps 1–3 in **one unbroken context window** (don't compact or clear until after `/to-tickets`) so the grilling, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh, working from the ticket and its spec. Run `/retro` in the session it's looking back on, before you clear; after clearing, point it at that session's log instead.

The limit on this is the **[smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**: the window (~150k tokens on state-of-the-art models) within which the model still reasons sharply. If a session approaches it before `/to-tickets`, don't push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **A vague idea with no design yet** → **`/brainstorming`**. It works for both software and non-code ideas: it explores intent in conversation, hands the decision tree to `grilling`, records terms and ADRs through `domain-modeling` when in a repo and they qualify, and stops at an approved design. For software work, merge onto the main flow at **`/to-spec`**, then **`/to-tickets`**. Use **`/grill-with-docs`** instead when a design or plan already exists in a repo; use **`/grill-me`** when you already have a draft or decision outside a repo (or want no paper trail).

- **Bugs and requests piling up** → **`/triage`**. It moves issues through triage roles and produces agent-ready issues, which **`/implement`** later picks up.

  Triage is only for issues **you didn't create**: bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` produced are already agent-ready, so **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**. For the hard ones: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop** (one command that already goes red on *this* bug), then fixes with a regression test. Once the fix is in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that there's no good seam to lock it down, that's a job for **`/improve-codebase-architecture`**.

- **A huge, foggy effort: a greenfield project or a huge feature build, too big for one session** → **`/wayfinder`**, the most cognitively demanding flow here. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back and the way is clear. Where **`/grill-with-docs`** sharpens an idea you can hold in one session, wayfinder is for the idea you can't, and it's slower and denser, so save it for exactly that, never a well-scoped feature.

  When the map clears, **it hands off, it doesn't build**: merge onto the main flow at **`/to-spec`**, which collapses the map's linked decisions into a buildable plan, then `/to-tickets` and `/implement` as usual. Looping the map straight into `/implement` skips that collapse and throws the linked detail away, so go straight to `/implement` only when the effort turned out genuinely small.

## Choosing between brainstorming, grill-me, and grill-with-docs

These three are the closest neighbours in the set. They all run the `grilling` primitive; the choice is about what exists before you start and what should exist after.

| What you have | Skill | What it leaves behind |
| --- | --- | --- |
| A vague idea, no design yet (code or non-code) | **`/brainstorming`** | An approved design in the conversation, plus any `GLOSSARY.md` or ADR that qualifies in a repo; software work then runs `/to-spec` |
| A design or plan that already exists, inside a repo | **`/grill-with-docs`** | A sharper `GLOSSARY.md` and ADRs, when they qualify |
| A plan, draft, or decision outside a repo, or you want no files | **`/grill-me`** | Nothing on disk; if the idea is still too vague, it suggests `/brainstorming` first (with an option to continue straight into `grilling`) |

`/brainstorming` is the front door for vague ideas across both engineering and productivity. It starts with open exploration (why, for whom, what success looks like) and two or three approaches. `/grill-with-docs` starts with a design that already exists and pressure-tests it. `/grill-me` is the same interview with no repo and no paper trail, and nudges vague ideas toward `/brainstorming` first. If a skill needs the interview with no wrapper, it calls **`grilling`** directly; as a user, use **`/grill-me`** or **`/grill-with-docs`**. `brainstorming` never writes a design document or a plan; `/to-spec` and `/to-tickets` own those artifacts for software work.

## Codebase health

Not feature work, just upkeep.

- **`/improve-codebase-architecture`** runs whenever you have a spare moment to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; picking one _generates an idea_ you can take into the main flow at `/grill-with-docs`. It's the survey that finds the candidates; **`/codebase-design`** (below) is the bench you design the chosen one on.

## Vocabulary underneath

Two model-invoked references that run *beneath* the other skills, each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem; or let the skills above pull them in.

- **`/domain-modeling`**: sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline `/grill-with-docs` drives to keep `GLOSSARY.md` a clean glossary.
- **`/codebase-design`** is the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: a lot of behaviour behind a small interface at a clean seam. `/tdd` and `/improve-codebase-architecture` both speak it.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options, and picking between them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **`/handoff`** writes a portable markdown file. Narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. What it buys is portability.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`** compresses this context and seeds a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow entirely.

- **`/grill-me`**: the same relentless interview as `/grill-with-docs`, but **stateless**: it saves nothing locally and builds no `GLOSSARY.md`. Reach for it when you have a concrete plan, draft, or decision and are **not working in a working directory** (or want no repo files). If you are in a working directory with a design, use `/grill-with-docs` instead: it runs the same interview and leaves a paper trail, so it is strictly the better one. If the idea is still vague and no design exists, `/grill-me` will pause and suggest **`/brainstorming`** first (while letting you continue directly into `grilling` if you reply to proceed).
- **`grilling`** is the model-only interview primitive: rounds, the frontier, facts are the agent's job and decisions are yours. `/grill-me` and `/grill-with-docs` are the two named ways in, and `/triage`, `/wayfinder` and `/improve-codebase-architecture` all run it internally. The model calls it; users reach it through `/grill-me` or `/grill-with-docs`.
- **`/prototype`** is a small, throwaway program that answers one design question: does this state model feel right, or what should this UI look like. Throwaway is a constraint on how the code is written, not a promise to destroy it: the answer folds into the real code, and the prototype itself is kept as a **primary source** on a `prototype/<name>` branch out of main, pointed at from the implementation issue. It's the detour in step 2 of the main flow, but reach for it any time a design question is hard to settle on paper.
- **`/research`**: delegate code or non-code reading legwork against **primary sources** without cluttering your main thread. Focused lookups stay single-agent; broad surveys or multi-angle comparisons scale to parallel subagents with bounded effort and an explicit Unresolved section for conflicts or gaps. Inside a workspace it writes a cited Markdown file and returns a short summary plus the path; outside a workspace it replies directly in chat. Take its findings *into* `/brainstorming`, `/grill-me`, or `/grill-with-docs`, since research feeds the thinking rather than replacing it.
- **`/to-questionnaire`** comes in when the thing blocking you isn't in your head or the codebase but in **someone else's**, and it writes them a questionnaire to fill in. It's the inverse of `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** (who it's going to, what you need back) and aims the questions at the gap. What comes back is material for `/grill-with-docs` or `/to-spec`.
- **`/wizard`** is for the steps only a **human** can take: provisioning infrastructure, setting up credentials or CI secrets, clicking through an unfamiliar third-party dashboard, running a one-off migration or cutover. It generates an interactive bash script that opens each URL, captures each value, and writes it into `.env` and GitHub secrets, so the procedure stops being something you re-explain to an agent every time. Model-invoked, so the agent reaches for it the moment it hits a wall only you can pass. If the agent could just do it itself, it should; this is for where a human is genuinely in the loop.
- **`/ask`** is for read-only questioning and option trade-offs mid-conversation (such as "why not use X?"): it forbids file edits, side-effecting commands, and sycophantic plan flips, doing at most small targeted read-only checks to explain the rationale behind the current choice plus the alternative's benefits, downsides, side effects, and switching cost, while leaving the decision to you. Use `/ask` when you understood the plan and want to challenge or compare options without changing anything; use `/wait-what` when you stopped following and need a simpler re-pitch; use `/show-me` when you need a visual view of structure or flow; use `/research` when answering well requires a broad primary-source investigation.
- **`/wait-what`** is the corrective for a message that didn't land. Use it mid-conversation, inside any other skill, and the agent re-pitches what it just said with the context you were missing, in plain English, using the `GLOSSARY.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early is what stops the jargon arriving at all.
- **`/show-me`** complements `/wait-what` when prose is too abstract to picture: use it mid-conversation to see the smallest visual view of the current topic (pseudocode, call tree, component tree, shallow file tree, Mermaid diagram, `diff` sketch, or a focused HTML page under `.scratch/`). Use `/wait-what` when the words or premise are missing; use `/show-me` when you want to inspect the structure or flow visually; use `/ask` when you want read-only rationale and trade-offs without edits.
- **`/teach`**: learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **`/writing-for-agents`** is the reference for writing documents agents consume: skills, AGENTS.md, pointed-at docs.

## Precondition

**`/setup-matt-pocock-skills`**: run before your first engineering flow to configure the issue tracker, triage labels, and doc layout the other skills assume. Custom issue trackers also work.
