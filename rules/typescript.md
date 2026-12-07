# TypeScript / JavaScript rules

Read this file whenever you edit TypeScript or JavaScript code. `AGENTS.md`
at the repo root still applies.

## Types
- Explicit return types on public functions.
- Interfaces for object shapes; type aliases for unions and intersections.
- Prefer `unknown` over `any` — narrow types before use.
- `as const` for literal types; discriminated unions for state.
- Naming: `camelCase` functions and variables, `PascalCase` types and
  components, `UPPER_SNAKE_CASE` constants.

## Strict mode
- `strict: true` in `tsconfig` — no exceptions.
- `noUncheckedIndexedAccess` for safer array and object access.
- Never `@ts-ignore` — use `@ts-expect-error` with an explanation if needed.

## Patterns
- `satisfies` to validate types without widening.
- `Readonly<T>` for data that shouldn't be mutated.
- Prefer `Record<K, V>` over `{ [key: string]: V }`.
- Use `Extract` / `Exclude` / `Pick` / `Omit` for type transformations.
- Generics for reusable utilities, not for everything; name params
  descriptively (`TItem` over `T` when there are several); constrain with
  `extends` when possible.

## Enums
- Prefer const enums or union types over regular enums.
- Use string values for enums that appear in serialized data.

## Testing
- Tests live next to the file they test; Arrange-Act-Assert structure.
- Test behavior, not implementation details; cover edge cases and error paths.
