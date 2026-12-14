## What it does

You type `/ask` when you want to question a choice ("why not use X?"), weigh trade-offs, or ask a read-only question without triggering edits or derailing the current plan. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) explains the rationale behind the current approach and lays out the benefits, downsides, side effects, and switching cost of alternatives while leaving every file and decision untouched.

Asking a challenging question is never treated as an implicit order to switch approaches or edit code.

## When to reach for it

- **Invocation mode.** You invoke this by typing `/ask`, and the agent won't reach for it on its own.
- **Trigger boundary.** Reach for this when you understood the plan or code, want to probe the reasoning or compare alternatives, and want the agent to keep its hands off the workspace:

| Situation | Skill to use |
| --- | --- |
| You want to ask "why not X?", compare trade-offs and side effects, or ask a read-only question without edits | **`/ask`** |
| The agent lost you with jargon or skipped the premise, and you want a simpler re-pitch | [wait-what](./wait-what.md) |
| Prose is too abstract and you want a diagram, tree, or diff sketch | [show-me](./show-me.md) |
| Answering well requires deep primary-source lookup across external docs or a wide codebase survey | [research](./research.md) |

## Read-only without sycophancy

Probing questions usually fail in two opposite ways: action bias (the agent immediately starts rewriting files or plans) and sycophancy (the agent assumes you want X and flips its own decision without explaining why the current path existed).

`/ask` separates analysis from execution:

- **Freeze the workspace.** No file edits, no side-effecting commands, and no silent rewrites of the current plan or spec.
- **Minimum necessary lookup.** Answers come from the conversation first, with only small, targeted read-only checks (relevant source files, ADRs, `GLOSSARY.md`, or `git log`) to verify facts instead of guessing.
- **Candid evaluation.** The agent does not flip blindly to please you, and does not stubbornly defend a weak choice either. If X genuinely looks better on the evidence, it says so plainly along with the switching cost, then leaves the call to you.

## Common questions

**How is this different from `wait-what`?**
`wait-what` is for when you stopped following: it backs up, adds the missing premise, and re-pitches the last explanation in simpler words. `/ask` is for when you followed just fine and want to challenge a choice or inspect trade-offs and side effects without the agent editing code or flipping the plan.

**How is this different from `research`?**
`/ask` is lightweight and conversational, doing at most small targeted read-only checks to answer a question in place. `research` dispatches background investigation against primary sources and produces a cited report; when a question grows beyond quick verification, `/ask` points you to `research`.

**What if the alternative I asked about actually is better?**
The agent says so directly, explains why and what switching would cost, and still changes nothing. Execution waits for your explicit go-ahead.

## It's working if

- Asking `/ask why not X?` produces zero file edits and zero unrequested plan rewrites.
- The answer covers why the current choice was made, the real trade-offs and side effects of X, and what conditions would justify switching.
- When X is genuinely stronger, the agent admits it candidly without jumping ahead to implement it.
- Simple read-only questions get direct, concise answers instead of a bloated template.

## Where it fits

- **Role.** A **reach-for-it-anytime standalone** skill you can trigger mid-conversation inside any other flow.
- **Neighbours.** Pairs with [wait-what](./wait-what.md) (fixes unclear explanations in simpler words) and [show-me](./show-me.md) (visualizes structure and flow) as a mid-conversation trio, and hands off heavy investigation to [research](./research.md).
- **The map.** See [ask-matt](../engineering/ask-matt.md) for how all user-reachable skills connect.
