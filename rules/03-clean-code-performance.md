# Clean Code, Performance & Optimization

## Naming Conventions
- **Classes**: PascalCase (`UserRepositoryImpl`).
- **Functions/Variables**: camelCase (`getUserById`).
- **Constants**: SCREAMING_SNAKE_CASE (`MAX_RETRY_COUNT`).
- **Composables**: PascalCase (`LoginScreen`, `CustomButton`).
- Avoid acronyms or ambiguous abbreviations. Example: Use `UserAuthenticationViewModel` instead of `AuthVM`.

## Coroutines & Flow
- Never block the Main thread. Use `Dispatchers.IO` for database and network operations.
- Prefer `StateFlow` over `LiveData` across the entire project.
- Always use `viewModelScope.launch` in ViewModels and `lifecycleScope` or `collectAsStateWithLifecycle()` in Compose UI.
- Handle structured concurrency carefully. Do not use `GlobalScope`.

## Token Optimization (For Agent/AI)
- Keep imports minimal and organized.
- Do not leave redundant or commented-out code (unless explicitly requested for debugging).
- Avoid deeply nested `if/else` statements. Use early returns and guard clauses.
- Limit context usage by asking the AI to read/write only specific lines or functions (`start_line` / `end_line`) when dealing with large files.
