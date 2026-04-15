# UI & Jetpack Compose Guidelines

## General UI
- **Styling**: All colors, typography, and shapes MUST come from the project's `Theme`.
- **Material 3**: Use Material 3 components ONLY. No legacy Material 2 or raw Views.
- **Icons**: Use `Icons.Default` or `Icons.Rounded`.

## Compose Patterns
- **State Hoisting**: Screens should be "stateless" by passing in values and event callbacks.
- **ViewModels**: ViewModels manage UI state (usually as a single `StateFlow` or multiple `StateFlow`s).
- **Navigation**: Use the standard Compose Navigation library. Keep destination routes as constants or a Sealed Class.
- **Previews**: Every `@Composable` screen/component must have a `@Preview`.

## State Management
- Prefer a single `UIState` data class for screens to reduce state fragmentation.
- Use `collectAsStateWithLifecycle()` when collecting flows in Composables.
- Use `derivedStateOf` to optimize computations dependent on other states.
