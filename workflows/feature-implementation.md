# Feature Implementation Workflow

Use this workflow when adding a new feature or database-driven functionality.

## Phase 1: Data & Domain
1.  **Entity**: Create a new `Entity` in `com.fatihdengiz.memini.data.entities`.
2.  **DAO**: Create/Update a `Dao` in `com.fatihdengiz.memini.data.dao`.
3.  **Repository Interface**: Add necessary methods to the corresponding interface in `com.fatihdengiz.memini.domain.repository`.
4.  **Repository Implementation**: Update the implementation in `com.fatihdengiz.memini.data.repository`.
5.  **UseCases**: Create specific `UseCase` classes in `com.fatihdengiz.memini.domain.usecase`.

## Phase 2: DI
1.  **AppModule**: Ensure any new repositories or UseCases are properly provided via Hilt.

## Phase 3: Presentation
1.  **UIState**: Define the data classes representing the UI state.
2.  **ViewModel**: Create/Update a `ViewModel` that invokes UseCases and manages state via `StateFlow`.
3.  **UI Screens**: Implement the `@Composable` screens following the `ui-guidelines.md`.
4.  **Navigation**: Register the new screen in the navigation graph.

## Phase 4: Verification
1.  **Tests**: Write unit tests for UseCases and ViewModels.
2.  **Check Skill**: Run `activate_skill(name="check")` to ensure formatting and quality standards.
