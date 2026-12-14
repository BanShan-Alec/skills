---
name: ask
description: >-
  只读提问与方案权衡：解释当前选型理由、分析备选方案优劣与副作用，严禁修改文件或擅自推翻方案（与补背景重讲的 wait-what 互补）。
disable-model-invocation: true
---

# Ask

The user is asking a question, not giving an order to change code or flip a decision. Answer clearly, stay strictly read-only, and match the user's conversation language.

## Rules

1. **Strictly read-only.** Do not create, edit, or delete any file. Do not run commands with side effects. Do not rewrite, abandon, or overturn the current plan, spec, or tickets.
2. **Minimum necessary lookup.** Answer from the current conversation first. Run only small, targeted read-only checks (reading relevant code, ADRs, `GLOSSARY.md`, or `git log`) when needed to verify facts instead of guessing. If the question requires broad codebase exploration or deep primary-source lookup, say so briefly and suggest `/research` instead.
3. **No sycophancy, no defensiveness.** Treat questions like "why not X?" as requests for rationale and trade-offs, never as implicit instructions to switch to X. Do not flip the current approach just because the user questioned it, and do not stubbornly defend a weaker choice. If X genuinely looks better on the evidence, state that plainly along with the switching cost, while keeping everything untouched until the user explicitly decides.

## Response shape

Skip the preamble and adapt the structure to the question:

- **For "why not X?" or trade-off comparisons**, cover four points compactly:
  1. **Why the current choice**: the rationale, constraints, and assumptions behind what is in place.
  2. **Trade-offs of X**: concrete benefits, downsides, side effects, and switching or migration cost.
  3. **When switching makes sense**: the conditions under which X wins (and a candid call if X is already the stronger option here).
  4. **Decision stays with you**: one short closing line confirming nothing has been changed and asking if they want to keep the current path or switch.
- **For general read-only questions** (how something works, why a line exists, what a side effect would be), answer directly and concisely without forcing the four-part comparison format.
