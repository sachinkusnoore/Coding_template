# Python rules

Read this file whenever you edit Python code. `AGENTS.md` at the repo root
still applies.

## Style
- Type hints on all function signatures and return types.
- Prefer f-strings over `.format()` or `%` formatting.
- `pathlib` instead of `os.path` for file operations.
- Prefer comprehensions over `map`/`filter` when readable.
- Use dataclasses or Pydantic models instead of plain dicts for structured data.
- Naming: `snake_case` functions and variables, `PascalCase` classes,
  `UPPER_SNAKE_CASE` constants.

## Functions
- Keep functions under 30 lines — extract helpers.
- Return early to avoid deep nesting.
- Prefer returning values over modifying mutable arguments.
- Use `*args` / `**kwargs` sparingly and document them when used.
- Use generators (`yield`) for large sequences instead of building lists.

## Imports
- Group imports: stdlib, third-party, local, separated by blank lines.
- Absolute imports over relative imports. Never use wildcard imports.

## Error handling
- Specific exception types, never bare `except`.
- `contextlib.suppress()` for expected exceptions.
- Custom exception hierarchy for domain errors.

## Testing
- pytest over unittest.
- Name tests descriptively: `test_<function>_<scenario>_<expected>`.
- Fixtures for shared setup; `parametrize` for multiple cases.
