# Jetpack Compose & UI Guidelines

## State Management
- **Statelessness**: Every screen should have a Stateful wrapper (that collects ViewModel state) and a Stateless UI Composable (that accepts state and callbacks).
- **Hoisting**: Hoist state up. Pass generic lambdas (e.g., `onSaveClick: () -> Unit`) instead of passing ViewModels down the composable tree.
- **Performance**:
    - Use `derivedStateOf` when composing based on scroll state or heavily calculated variables to avoid unnecessary recompositions.
    - Avoid passing unstable objects (like Lists without `@Immutable` wrappers) as state parameters if they don't change frequently.
    - Use `key` inside `LazyColumn` / `LazyRow` items to prevent UI jank.

## Styling (Material 3)
- Stick strictly to Material 3 tokens.
- Do not hardcode colors (e.g., `#FF0000`). Use `MaterialTheme.colorScheme.error`.
- Typography and Spacing should always reference `MaterialTheme.typography` or a standardized `Spacing` object.

## Side Effects
- Use `LaunchedEffect` for one-time operations (e.g., showing a Snackbar, triggering a navigation event from a Flow).
- Prefer using `ViewModel` for managing event flows (e.g., `Channel<UIEvent>`) to survive configuration changes.
