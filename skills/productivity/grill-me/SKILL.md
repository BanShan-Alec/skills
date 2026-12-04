---
name: grill-me
description: >-
  [matt] 通过连续追问打磨方案或设计。
disable-model-invocation: true
---

Before calling `grilling`, check whether the user already has a concrete plan, design, draft, or clear decision to stress-test, or whether the idea is still vague (no clear shape, missing intent or "why", goals and constraints still thin).

- **If the idea is still vague** and the user has not already asked to proceed directly with grilling: do not call `grilling` yet. In the user's language, briefly explain why `/brainstorming` fits better here (it does open exploration and lays out two or three approaches before entering `grilling`), and invite them to run `/brainstorming`. Add a short fallback line telling them that if they still want to jump straight into questioning here, they can just reply to continue (for example, in Chinese: "如果仍想直接进入追问，回复继续即可。"). If they reply to continue, call the Skill tool with `"grilling"`.
- **Otherwise** (a concrete plan, draft, or decision already exists, or the user wants to continue directly): call the Skill tool with `"grilling"`.
