# Java rules

Read this file whenever you edit Java code. `AGENTS.md` at the repo root
still applies.

## Style
- Target Java 17+: records, sealed classes, pattern matching, text blocks.
- Follow the Google Java Style Guide; run the formatter, never hand-format.
- Naming: `PascalCase` classes, `camelCase` methods and variables,
  `UPPER_SNAKE_CASE` constants.

## Design
- Favor composition over inheritance; apply SOLID, one responsibility per class.
- Use records for immutable data carriers instead of POJOs.
- Use sealed classes for restricted type hierarchies.
- Make classes immutable by default: `final` fields, no setters.
- `Optional<T>` for return types that may be absent. Never pass `Optional` as a parameter.

## Collections & streams
- `List.of()`, `Map.of()`, `Set.of()` for immutable collections.
- Stream API for transformations, max 4–5 operations per chain.
- Prefer `var` for local variables when the type is obvious.
- `EnumMap` / `EnumSet` for enum-keyed collections.

## Error handling
- Domain-specific exceptions extending `RuntimeException`.
- `try-with-resources` for all `AutoCloseable` resources.
- Log exceptions with full context at the catch site.
- Never catch `Exception` or `Throwable` except at the outermost boundary.

## Testing
- JUnit 5 with `@DisplayName`; Mockito for mocking, AssertJ for assertions.
- Structure tests as Arrange-Act-Assert; one behavior per test.
- `@ParameterizedTest` for data-driven tests.
