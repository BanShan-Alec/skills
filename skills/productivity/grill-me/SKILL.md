---
name: grill-me
description: >-
  [matt] 通过连续追问打磨方案或设计。
disable-model-invocation: true
---

Before calling `grilling`, check whether the user already has a concrete plan, design, draft, or clear decision to stress-test, or whether the idea is still vague (no clear shape, missing intent or "why", goals and constraints still thin).

- **If the idea is still vague** and the user has not already asked to proceed directly with grilling: do not call `grilling` yet. In the user's language, briefly explain why `/brainstorming` fits better here (it does open exploration and lays out two or three approaches before entering `grilling`), and invite them to run `/brainstorming`. End that message with a fixed fallback line, verbatim for these two languages: in Chinese, `如果仍想直接进入追问，回复“继续”即可。`; in English, `To jump straight into questioning here instead, reply "continue".` For other languages, translate the line and its quoted keyword together. When the user replies with that keyword (`继续` or `continue`, or the translated keyword), call the Skill tool with `"grilling"`.
- **Otherwise** (a concrete plan, draft, or decision already exists, or the user wants to continue directly): call the Skill tool with `"grilling"`.
