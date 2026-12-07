# Practices — clean code, testing, security, errors, git

Applies to every language. Read this alongside `rules/<language>.md`.

## Clean code
- Names must reveal intent. Booleans read as questions (`isActive`,
  `hasPermission`); functions read as actions (`fetchUser`, `validateInput`).
- One thing per function. Max 3 parameters — use an object for more.
- Guard clauses and early returns instead of deep nesting.
- No side effects in functions that return values.
- Keep files under 300 lines — split when larger. One concept per file.
- Comments explain WHY, not WHAT. Keep TODOs with a ticket number.
- Prefer simple, boring solutions over clever ones. Don't abstract before
  the third instance. Remove dead code aggressively.

## Testing
- Arrange-Act-Assert; one behavior per test; tests stay independent.
- Test behavior, not implementation. Cover happy paths, error paths, and
  edge cases (empty inputs, boundaries, nulls).
- Mock external dependencies (APIs, databases, filesystem) — never mock
  the thing you're testing. Prefer fakes/stubs over mocks.
- Aim for meaningful coverage, not 100%. Critical paths need integration
  tests, not just unit tests.

## Security
- Validate all user input (type, length, format, range). Allowlists over
  denylists. Never trust client-side validation alone.
- Check permissions on every request, not just in the UI. Fail closed —
  deny by default. Validate object ownership.
- Hash passwords with bcrypt/argon2, never MD5/SHA. Rate-limit auth endpoints.
- Encrypt sensitive data in transit (TLS) and at rest. Never log passwords,
  tokens, or personal data. Secrets come from environment variables.
- Keep dependencies updated and pinned in production; audit for known
  vulnerabilities. Fewer dependencies = smaller attack surface.

## Error handling
- Distinguish operational errors (bad input, timeout, not found — handle
  gracefully) from programmer errors (null reference, type error — crash
  and fix). Each error needs a code, a human message, and debug context.
- Catch at module boundaries; translate low-level errors to domain errors.
- Never catch and ignore. At minimum log, then re-throw.
- Retry only idempotent operations and transient failures, with exponential
  backoff and jitter, max 3–5 retries. Timeout every external call.

## Git
- Commits: `type(scope): description`, imperative mood, under 72 chars
  (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`). One logical change
  per commit. Never commit secrets, credentials, or `.env` files.
- Branches: `type/short-description` (e.g. `feature/add-auth`). Short-lived;
  delete after merging. Never force-push a shared branch.
- PRs: focused and reviewable (under 400 lines changed). Describe what
  changed, why, and how to test. Rebase feature branches; protect `main`
  and require CI checks before merge.
