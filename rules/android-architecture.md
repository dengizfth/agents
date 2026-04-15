# Android Architecture & DI Rules

## Layers
- **Domain**: Pure Kotlin. Models, UseCases, and Repository Interfaces. No Android dependencies.
- **Data**: Repository Implementations, Room DAOs, Entities, Mappers.
- **Presentation**: ViewModels (with StateFlow/SharedFlow), UI Screens (Compose), Navigation.

## Hilt (DI)
- Always provide interfaces via `@Module` and `@Binds` (or `@Provides` for Room/External libs).
- Use `@Inject` for ViewModel constructors instead of manual factories.
- Use `@ApplicationContext` or `@ActivityContext` qualifiers appropriately.

## Repository Pattern
- Repositories are the single source of truth for the app's data.
- They handle the coordination between multiple data sources (Room, Remote API, etc.).
- Always return `Flow<ResultState<T>>` or direct `Flow<T>` where appropriate for reactive updates.
