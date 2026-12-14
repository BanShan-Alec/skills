# Productivity

General workflow tools, not code-specific.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[ask](./ask/SKILL.md)**: Read-only questioning and trade-off analysis: explain why the current choice was made and weigh an alternative's pros, cons, side effects, and switching cost without editing files or flipping decisions. Complements `/wait-what`.
- **[brainstorming](./brainstorming/SKILL.md)**: Sharpen a vague idea (code or non-code) into an approved design in conversation, handing software work off to `/to-spec` and `/to-tickets`.
- **[grill-me](./grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved; nudges still-vague ideas to `/brainstorming` first.
- **[handoff](./handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[show-me](./show-me/SKILL.md)**: Visualize the current topic with the smallest clear view (pseudocode, call/component/file trees, Mermaid diagrams, diff sketches, or a focused HTML page under `.scratch/`). Complements `/wait-what`.
- **[teach](./teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can (filled in async, or together over a meeting).
- **[wait-what](./wait-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[grilling](./grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved.
- **[research](./research/SKILL.md)**: Investigate code or non-code questions against high-trust primary sources and deliver a cited report (default single background subagent; tiered 2 to 4 parallel subagents with step budgets and straggler handling for broad surveys).
- **[writing-for-agents](./writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.
