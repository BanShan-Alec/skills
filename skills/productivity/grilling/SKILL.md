---
name: grilling
description: >-
  [matt] 围绕计划、决策或想法连续追问，压力测试你的思路。
user-invocable: false
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

回复“都按推荐”可接受本轮全部推荐，也可以按题号单独调整。
```

Word each question so "yes" accepts your recommended answer. When a question includes multiple choices, label each choice with a fixed uppercase letter (`A.`, `B.`, `C.`, ...) instead of numbers so options do not collide with question numbers (`Q1`, `Q2`, ...), and leave a blank line between choices for readability.

End every round with that exact closing line verbatim, so `都按推荐` is the single phrase for accepting the whole round. When the user replies `都按推荐`, treat it as accepting every recommended answer in that round unless they also specify per-question overrides.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
