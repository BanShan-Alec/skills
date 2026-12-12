## What it does

`brainstorming` turns a vague idea into a design you have approved in conversation, before a spec, plan, or product exists. It works for both software projects and non-code work (writing, strategy, workflows, creative projects). The first phase is open exploration: one question at a time, a playback of what the agent heard, and two or three concrete approaches with tradeoffs. The second phase hands the remaining decisions to [grilling](./grilling.md), which maps the decision tree and asks the frontier questions in rounds. When working in a repo, [domain-modeling](../engineering/domain-modeling.md) records terms and hard-to-reverse decisions when they qualify.

Its defining constraint is that it writes no design document and no plan. The design lives in the conversation: software work hands off to [to-spec](../engineering/to-spec.md) and [to-tickets](../engineering/to-tickets.md), while non-code work stops cleanly once approved. It is user-invoked.

## When to reach for it

You invoke this by typing `/brainstorming`, and the agent won't reach for it on its own. Reach for it at the start of a change or project when the idea is still vague and no design exists yet. It is the front door for any new feature, new project, or open-ended work whose intent, constraints, or success criteria are still thin.

| What you have | Reach for |
| --- | --- |
| A design or plan that already exists in a repo and needs pressure-testing | [grill-with-docs](../engineering/grill-with-docs.md) |
| A concrete plan, draft, or decision outside a repo (or no files wanted) | [grill-me](./grill-me.md) |
| A conversation that is ready to become a spec | [to-spec](../engineering/to-spec.md) |
| A design question that needs a runnable answer | [prototype](../engineering/prototype.md) |
| An effort too large for one session | [wayfinder](../engineering/wayfinder.md) |

## Prerequisites

The skill itself writes no files and works anywhere, inside a repo or outside one. For software work heading into implementation, its handoff (`to-spec` and `to-tickets`) needs [setup-matt-pocock-skills](../engineering/setup-matt-pocock-skills.md) to have configured an issue tracker once beforehand. Inside a repo, `domain-modeling` may write `GLOSSARY.md` or an ADR when a term or decision qualifies. A runnable visual question goes through [prototype](../engineering/prototype.md), which needs the project's normal tooling.

## Two phases

The skill deliberately splits the conversation in two:

| Phase | Who runs it | What it settles |
| --- | --- | --- |
| Open exploration | `brainstorming` | intent, constraints, success criteria, two or three approaches |
| Decision tree | [grilling](./grilling.md) | the remaining decisions, by frontier and round |

Do not run a second decision tree beside `grilling`. Phase 1 is about what and why; phase 2 is about the decisions that hang off it. When working in a repo and a term or hard-to-reverse decision qualifies, `domain-modeling` records it. That is the only file output in the flow, and it is a glossary or an ADR, not a design brief.

## Common questions

**Is this just `grill-with-docs` or `grill-me`?**
No. `grill-with-docs` and `grill-me` start from a plan, draft, or decision that already has a shape and pressure-test it. `brainstorming` starts from a vague idea, does the open exploration first, then hands the decision tree to `grilling`. If you invoke `/grill-me` with a still-vague idea, it will suggest switching to `/brainstorming` first (while letting you reply to continue directly if you prefer).

**Does it write a design document?**
No. The design is approved in the conversation. For software work, `to-spec` writes the spec after approval; for non-code work, you stop at the approved design (or run `/handoff` if you want a portable summary).

**Can it invoke `to-spec` or `to-tickets`?**
No. Both are user-invoked, and a user-invoked skill cannot call another user-invoked skill. It tells you to run them when your design is software work ready for implementation.

**What happened to the visual companion?**
It is gone. For a mockup, layout, diagram, or side-by-side comparison, the skill uses a text sketch or calls [prototype](../engineering/prototype.md) for a runnable artifact. It never starts a browser companion.

## It's working if

- The design is approved in the conversation before any implementation or final drafting starts.
- The first questions are open, and the options appear only after the agent knows why.
- Fixed choices and approaches are labeled with letters (`A.`, `B.`, `C.`) with a blank line between options and a `➡️` recommendation so you can reply by letter without colliding with question numbers.
- `grilling` owns the decision tree; the agent is not running a second interview beside it.
- No design document and no plan file appear in the repo.
- Software work ends with a clear instruction to run `/to-spec`, then `/to-tickets`; non-code work stops cleanly at the approved design.
- A visual question ends in a text sketch or a `prototype`, never a browser companion.

## Where it fits

`brainstorming` is a user-invoked front door in `productivity/` that works standalone for non-code ideas and feeds straight into the engineering chain when building software:

```txt
brainstorming → to-spec → to-tickets → implement
```

Its closest neighbours are [grill-me](./grill-me.md), which pressure-tests a concrete plan or decision without writing files, [grill-with-docs](../engineering/grill-with-docs.md), which pressure-tests an existing design inside a repo, [grilling](./grilling.md), the decision-tree primitive it calls, [domain-modeling](../engineering/domain-modeling.md), which records terms and ADRs inside a repo, and [prototype](../engineering/prototype.md), which answers a runnable design question. When you are unsure which skill or flow fits, [ask-matt](../engineering/ask-matt.md) routes you.
