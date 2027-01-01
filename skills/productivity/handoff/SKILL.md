---
name: handoff
description: >-
  [matt] 把当前对话压缩成交接文档，供另一个代理接手。
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent (or a human colleague) can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows), not the current workspace.

If the user passed arguments, treat them as a description of what the next session will focus on and write the document directly without asking extra questions. If the user invoked `/handoff` with no arguments and the next session's focus or destination is unclear, ask at most **one** brief clarifying round (1-2 questions, each with a recommended default inferred from the conversation so the user can reply "default" to proceed immediately):
- **Next-session focus**: what the next session is trying to accomplish (so you preserve the relevant "why" and drop unrelated detail).
- **Destination / audience**: another agent (new harness, different directory/prototype, or forked side task) vs a human colleague.

Start the document with the date and time you wrote it, and tell the reader that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

Include a "suggested skills" section naming which skills the next agent should call the Skill tool for (omit agent-specific skill invocation instructions when the handoff is for a human colleague).

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.
