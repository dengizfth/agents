# Clean Architecture & SOLID Principles

## Layer Separation Strictness
- **Domain Layer (`com...memini.domain`)**: Must remain 100% Android-free. No `android.*` or `androidx.*` imports allowed. Contains only data classes, domain interfaces, and UseCases.
- **Data Layer (`com...memini.data`)**: Implements domain interfaces. Handles Room (SQLite), DataStore, Network (Google APIs). Maps Data Transfer Objects (DTOs) or Entities to Domain Models.
- **Presentation Layer (`com...memini.presentation`)**: Contains ViewModels and Compose screens. Never interacts with repositories directly; always uses UseCases.

## Dependency Injection (Koin)
- Use standard Koin modules (`single`, `factory`, `viewModelOf`).
- Never use `@Inject` or Dagger annotations.
- Keep `AppModule.kt` clean by splitting logic into `DataModule.kt`, `DomainModule.kt`, and `PresentationModule.kt` if it gets too large.

## SOLID & Patterns
- **Single Responsibility Principle (SRP)**: ViewModels should not handle business logic; they delegate to UseCases.
- **Liskov Substitution Principle**: Do not throw `NotImplementedError` in repository interfaces.
- **Interface Segregation Principle**: Avoid massive repositories. Prefer smaller, focused interfaces (`UserPreferencesRepository`, `UserAuthRepository`).
- **Dependency Inversion Principle**: Higher layers depend on abstractions (interfaces) from lower layers, not implementations.

## Error Handling
- Use `Result` or a custom `ResultState` sealed class for domain and data boundaries.
- Never let exceptions crash the app; catch `Exception` or `CancellationException` inside coroutines gracefully.
