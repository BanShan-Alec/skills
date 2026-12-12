## What it does

You type `/show-me` when prose is too abstract to follow and you want to see the shape of what is being discussed. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) skips the preamble, keeps text brief, and renders the smallest visual view that makes the point clear: pseudocode, a call tree, a component tree, a shallow file tree, a Mermaid diagram, a `diff` sketch, or a focused HTML page under `.scratch/`.

It picks the smallest view that settles the current question rather than dumping every file or diagram at once.

## When to reach for it

- **Invocation mode.** You invoke this by typing `/show-me`, and the agent won't reach for it on its own.
- **Trigger boundary.** Reach for this when the shape, flow, or structure is hard to picture in prose:

| Situation | Skill to use |
| --- | --- |
| You want to see control flow, component boundaries, file layout, or a diff shape | **`/show-me`** |
| The agent lost you with jargon or skipped the premise in prose | [wait-what](./wait-what.md) |
| You need runnable throwaway code to test state or UI behaviour | [prototype](../engineering/prototype.md) |

## Picking the smallest view

Each visual format fits a different kind of confusion:

| What is unclear | Visual format |
| --- | --- |
| Algorithm or branching logic | Pseudocode |
| Runtime execution order | Call tree |
| UI hierarchy and state ownership | Component tree |
| Module or folder responsibilities | Shallow file tree |
| Component interaction or data flow | Mermaid diagram |
| What changes against an existing shape | `diff` sketch |
| Dense layout, UI comparison, or architecture too rich for Mermaid | Focused HTML file in `.scratch/` |

## Common questions

**How is this different from `wait-what`?**
`wait-what` repairs a confusing explanation in words: it backs up, adds missing context, and re-pitches using plain language and `GLOSSARY.md` terms. `show-me` switches the medium to structure and visuals so you can inspect the shape directly.

**How is this different from `prototype`?**
`show-me` explains the current topic or design option with minimal sketches (and at most a static or focused HTML diagram). `prototype` writes runnable throwaway code on a `prototype/` branch to answer an engineering design question empirically.

## It's working if

- The response leads with a concise diagram, tree, or code shape instead of paragraphs of setup.
- Only the calls, files, props, or states needed for the current question appear in the view.
- Any generated HTML artifact lands in `.scratch/show-me-*.html` and opens cleanly on your OS.

## Where it fits

- **Role.** A **reach-for-it-anytime standalone** skill you can trigger mid-conversation inside any other flow.
- **Neighbours.** Pairs with [wait-what](./wait-what.md) when an explanation fails (one fixes the words, the other shows the structure), and stays lighter than [prototype](../engineering/prototype.md) when you only need to see a shape rather than run code.
- **The map.** See [ask-matt](../engineering/ask-matt.md) for how all user-reachable skills connect.
