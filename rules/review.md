# Code review rules

Use this checklist when reviewing a change — your own or someone else's.

## Order of importance
1. Correctness — does it do what it claims? Check edge cases and error paths.
2. Security — secrets, injection points, auth checks, unsafe input handling.
3. Data loss — anything that deletes, overwrites, or migrates data.
4. Tests — changed behavior has a focused test, or a written reason why not.
5. Scope — changed files match the task. Unrelated refactors get called out.
6. Style — last, and only when it hurts readability.

## How to review
- Comment on the exact file and line. Say what fails and what would fix it.
- Don't ask for broad rewrites or speculative abstractions unless they
  prevent a real defect.
- A review that finds skipped checks, missing tests, or unverified claims
  is not a pass. Say so plainly.
- Don't approve your own change without the checks in `AGENTS.md` §5.
