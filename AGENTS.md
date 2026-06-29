# Workspace Guidelines: Employee Management App

## Project Overview

The Employee Management App is a Flutter-based mobile application designed to manage attendances, work logs, leave applications, and food plans for approximately 1,000 employees. The app is offline-first, meaning it saves data locally and relies on background workers to sync with a remote backend.

### Tech Stack
- **Flutter / Dart**: Cross-platform mobile framework.
- **Riverpod (v3)**: State management and dependency injection.
- **go_router**: Declarative routing and deep linking.
- **Isar**: High-performance NoSQL local database for offline storage.
- **Freezed & json_serializable**: Immutable data classes and automated JSON serialization.

---

## Architecture & Directory Structure

The project strictly follows a **Feature-First** architecture. 

```
lib/
├── core/                   # Shared utilities and infrastructure
│   ├── db/                 # Isar database initialization and schema registration
│   ├── network/            # API clients and background sync workers
│   ├── router/             # go_router configuration
│   └── theme/              # App-wide colors, typography, and styling
├── features/               # Feature modules (Feature-Driven Architecture)
│   ├── attendance/
│   ├── work_log/
│   ├── leave_app/
│   ├── food_plan/
│   └── auth/               
└── main.dart               # App entry point, Riverpod ProviderScope
```

### Feature Module Rules
Each feature folder (e.g., `lib/features/attendance/`) should be self-contained and typically structured as:
- `/models/`: Freezed data classes specific to the feature.
- `/providers/`: Riverpod providers, Notifiers, and repositories for this feature.
- `/views/`: UI Screens and pages.
- `/widgets/`: Reusable UI components specific to this feature.

---

## Code Conventions & Standards

### State Management (Riverpod)
- **Do not use BLoC, Provider, or GetIt.** Use `flutter_riverpod` exclusively.
- Prefer `AsyncNotifierProvider` for state that requires asynchronous fetching or initialization.
- Favor `.select()` when listening to providers in UI to prevent unnecessary widget rebuilds.
- Keep business logic inside Riverpod Notifiers, NOT in the UI (Widgets).

### Immutability & Data Classes
- **All data models must be immutable.** Use `freezed` and `freezed_annotation`.
- Do not write manual `fromJson` or `toJson` methods. Use `json_serializable`.
- *CRITICAL*: Always run `dart run build_runner build -d` after modifying a Freezed model or Provider annotated with Riverpod Generator. 

### Local Database (Isar)
- Define Isar collections in the `/models/` directories of their respective features.
- Since data is synced via background workers, all Isar collections should have sync metadata fields (e.g., `lastUpdated`, `syncStatus`).
- Always use asynchronous Isar transactions (`isar.writeTxn`) to avoid blocking the main UI isolate.

### UI & Styling
- Do not hardcode colors or text styles in widgets. Always use `Theme.of(context)`.
- Extract complex UI components into separate `StatelessWidget` classes rather than using large builder methods.

### Dart 3 Features
- Use **dot shorthand syntax** for enums and statics when the type is inferred (e.g., `color: .red` instead of `color: Colors.red`).
- Use **Pattern Matching** and **Records** where applicable to simplify complex conditional logic.

---

## Development & Code Generation

### Running the App
```bash
flutter run
```

### Code Generation
Whenever you modify a `.dart` file containing `@freezed`, `@JsonSerializable()`, `@riverpod`, or `@Collection` annotations, you MUST regenerate the code:
```bash
# Generate once
dart run build_runner build --delete-conflicting-outputs

# Or watch for changes during active development
dart run build_runner watch --delete-conflicting-outputs
```
**CRITICAL**: Never manually edit generated files (`*.g.dart`, `*.freezed.dart`).

---

## Testing Strategy
- **Unit Tests**: Test Riverpod Notifiers and Isar database repositories.
- Mocking: Use Riverpod's `ProviderContainer` to override providers with mocks during testing. Do not use global singletons.
