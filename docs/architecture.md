# Architecture

## High-Level Overview

The app follows a modular, layered architecture to ensure maintainability, scalability, and testability. The main layers are:

- **Presentation Layer**: Blazor components (MudBlazor + Tailwind CSS), responsible for UI and user interaction.
- **Application Layer**: Handles business logic, use cases, and state management.
- **Domain Layer**: Contains core entities, value objects, and domain services.
- **Infrastructure Layer**: Data access, API integration, local storage, and platform-specific services.

## Diagram

```
+---------------------+
|   Presentation      |
|  (Blazor, MudBlazor,|
|   Tailwind CSS)     |
+----------+----------+
           |
+----------v----------+
|   Application       |
|  (ViewModels,       |
|   State, Logic)     |
+----------+----------+
           |
+----------v----------+
|   Domain            |
|  (Entities,         |
|   Value Objects)    |
+----------+----------+
           |
+----------v----------+
|   Infrastructure    |
|  (Data, APIs,       |
|   Storage)          |
+---------------------+
```

## Key Architectural Patterns

- MVVM (Model-View-ViewModel) for UI logic separation
- Dependency Injection for service management
- Repository pattern for data access
- Command/Query separation for business logic
- Platform abstraction for hybrid features

## Project Structure

- `/Platforms` - Platform-specific code (Android, iOS, Windows, Mac)
- `/wwwroot` - Static web assets (Tailwind CSS, images)
- `/Pages` - Blazor pages (UI)
- `/Components` - Reusable Blazor components
- `/ViewModels` - State and logic for UI
- `/Services` - Application and domain services
- `/Models` - Domain entities and DTOs
- `/Data` - Data access, repositories
- `/Resources` - Localization, themes

## Data Flow

1. User interacts with UI (Blazor + MudBlazor)
2. UI triggers ViewModel actions
3. ViewModel invokes services/repositories
4. Data is fetched/saved via infrastructure
5. UI updates via data binding

## Security & Best Practices

- Use secure storage for sensitive data
- Validate all user input
- Follow best practices for authentication and authorization
- Ensure accessibility and responsive design
