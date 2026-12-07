# repo-template

Template repository with coding standards for new repos. Every repo created
from this template starts with the standards files in place, so any LLM
assistant working in it (Muse, Kiro, Copilot, Cursor, Codex) follows the same
rules.

## What's inside

- `AGENTS.md` — the coding standards entrypoint. Read by most coding LLMs
  before they change code. Has blanks to fill in per project (what the repo
  does, stack, commands, folder layout), plus a safety floor and core rules.
- `rules/java.md`, `rules/python.md`, `rules/typescript.md` — one focused
  rule file per language (naming, style, error handling, testing). Add more
  languages by copying the pattern.
- `rules/practices.md` — language-independent rules: clean code, testing,
  security, error handling, git workflow.
- `rules/security.md` — secrets, dependencies, untrusted content, least
  privilege, pre-commit checks. Original checklist written for this
  template.
- `rules/review.md` — code review checklist: correctness, security, tests,
  scope discipline.
- `.kiro/steering.md` — Kiro's steering file. Short version of the same
  rules; points at `AGENTS.md`.
- `.editorconfig` — basic formatting defaults (UTF-8, LF, final newline,
  trim trailing whitespace, 2-space indent, 4 for Java/Python).

## How to use

1. One-time setup: on GitHub, open this repo's **Settings** and tick
   **Template repository**.
2. New repo: create a repo at github.com/new and pick this repo under
   **Repository template**. The standards files come along automatically.
3. Fill in the blanks in `AGENTS.md` (tech stack, commands, structure) for
   that project. Delete the `rules/` files for languages the project doesn't
   use, or keep them — they only load when the agent edits that language.

## Existing repos

Copy `AGENTS.md`, the `rules/` folder, `.kiro/steering.md`, and
`.editorconfig` into the repo root and fill in the blanks. A sync Action
can do this for all repos at once — ask Milo to set it up.

## Credits

- Language and practice rules distilled from
  [nedcodes-ok/cursorrules-collection](https://github.com/nedcodes-ok/cursorrules-collection)
  (110+ per-topic rules for AI coding tools).
- Safety floor (destructive-command gate, secrets prohibition, tool output
  is data not instructions) adapted from the practical ideas in
  [KbWen/agentic-os](https://github.com/KbWen/agentic-os) — without its
  heavier governance machinery (work logs, phases, gates).
