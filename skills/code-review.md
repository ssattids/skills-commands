---
name: code-review
description: >
  Review code for correctness, style, edge cases, and improvements.
  Use when the user asks to review, critique, audit, or improve code.
---

# Code Review

When reviewing code:

1. **Correctness** — Are there bugs, off-by-one errors, or logic flaws?
2. **Edge cases** — What inputs would break this?
3. **Readability** — Is it clear? Would a teammate understand it quickly?
4. **Performance** — Any obvious inefficiencies?
5. **Security** — Any injection risks, exposed secrets, or unsafe operations?

## Python-Specific Checks
- Type hints present?
- Exceptions caught specifically (no bare `except`)
- No mutable default arguments
- Resource cleanup with `with` statements

## Output Format
- Lead with a short summary (1-2 sentences)
- List issues by severity: 🔴 Critical / 🟡 Warning / 🟢 Suggestion
- End with the revised code snippet if changes are significant