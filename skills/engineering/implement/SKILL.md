---
name: implement
description: >-
  [matt] 根据规格或工单实施一项工作。
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Prefer existing codebase helpers, house components, standard library features, and installed dependencies before writing new code; avoid unrequested abstractions or new packages, and never cut trust-boundary validation, error handling, or security checks for brevity.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.

End your final summary with 1-2 lines stating what was not checked (skipped tests, environments, or edge cases) and any known risks the user should know about.
