# DevDiscipline - Project Overview

## 🎯 What is DevDiscipline?

A **60-day developer productivity tracker** app that helps developers build
consistent shipping habits. Users complete daily tasks over 60 days to build a
real Flutter e-commerce app while tracking streaks and progress.

---

## 📱 App Features

- **Today Page**: Shows current day's tasks, quote, streak badge, progress ring
- **Plan Page**: 60-day grid overview showing completed/current/locked days
- **Streak Tracking**: Consecutive days of task completion
- **Offline-First**: All data stored locally with Drift (SQLite)
- **Dark Theme**: Modern dark UI with HSL color tokens

---

## 🏗️ Architecture: Feature-First Clean Architecture

```
lib/
├── main.dart                    # App entry point
├── app.dart                     # Root widget (ProviderScope + MaterialApp.router)
├── flavors.dart                 # Flavor configuration (dev/stg/prod)
└── src/
    ├── core/                    # Shared across all features
    │   ├── theme/               # AppColors, AppTheme
    │   ├── router/              # GoRouter configuration
    │   ├── errors/              # AppException classes
    │   ├── utils/               # DateUtils, helpers
    │   └── widgets/             # Shared widgets (AppShell)
    │
    └── features/
        └── daily_discipline/    # Main feature
            ├── domain/          # Business rules (pure Dart)
            ├── data/            # Data sources & repositories
            ├── application/     # Services (business logic)
            └── presentation/    # UI (controllers, pages, widgets)
```

---

## 🔄 Layer Dependencies (Strict Rules)

```
┌─────────────────────────────────────────────────────────────┐
│  PRESENTATION (UI)                                          │
│  Controllers → only know about Services                     │
│                         ↓                                   │
├─────────────────────────────────────────────────────────────┤
│  APPLICATION (Services)                                     │
│  DisciplineService → depends on abstract Repository         │
│                         ↓                                   │
├─────────────────────────────────────────────────────────────┤
│  DATA (Implementations)                                     │
│  DisciplineRepositoryImpl → implements abstract interface   │
│  Uses: Drift database, asset loading                        │
│                         ↑                                   │
├─────────────────────────────────────────────────────────────┤
│  DOMAIN (Abstractions)                                      │
│  Entities: DayPlan, Task, UserProgress                      │
│  Repository Interface: DisciplineRepository (abstract)      │
└─────────────────────────────────────────────────────────────┘
```

**Key Rule**: UI never talks to Data layer directly. Only through Application
layer using abstract interfaces.

---

## 📂 Detailed Structure

### Domain Layer (`domain/`)

```
domain/
├── entities/
│   ├── day_plan.dart           # DayPlan(day, title, quote, tasks)
│   ├── task.dart               # Task(id, description)
│   └── user_progress.dart      # UserProgress(completedTasks, streak, dates)
└── repositories/
    └── discipline_repository.dart  # Abstract interface
```

### Data Layer (`data/`)

```
data/
├── local/                      # Drift (SQLite) implementation
│   ├── database/
│   │   ├── app_database.dart   # Drift database + provider
│   │   └── app_database.g.dart
│   ├── tables/
│   │   └── progress_table.dart # Drift table definition
│   ├── mappers/
│   │   └── progress_mapper.dart # Table ↔ Entity conversion
│   ├── sources/
│   │   └── plan_data_source.dart # Loads plan.json from assets
│   └── repositories/
│       └── discipline_repository_impl.dart # Implements interface + provider
│
└── remote/                     # Supabase (future, ready but unused)
    └── client/
        └── supabase_client.dart # Generic table operations API
```

### Application Layer (`application/`)

```
application/
└── services/
    └── discipline_service.dart  # All business logic + provider
        - calculateCurrentDay()
        - calculateOverallProgress()
        - toggleTask() with streak logic
        - checkStreakOnLaunch()
        - getDayStatus()
```

### Presentation Layer (`presentation/`)

```
presentation/
├── controllers/
│   ├── discipline_controller.dart  # Main state (DisciplineState)
│   ├── plan_controller.dart        # 60-day plan loading
│   └── progress_controller.dart    # Progress + stream controllers
├── pages/
│   ├── today_page.dart             # Current day view
│   └── plan_page.dart              # 60-day grid view
└── widgets/
    ├── task_item.dart              # Checkbox task row
    ├── progress_ring.dart          # Circular progress indicator
    ├── streak_badge.dart           # Fire streak display
    └── day_card.dart               # Grid day cell
```

---

## 🔌 Riverpod DI Pattern

**Each class has its provider in the same file:**

```dart
// app_database.dart
class AppDatabase extends _$AppDatabase { ... }

@Riverpod(keepAlive: true)
AppDatabase appDatabase(Ref ref) { ... }
```

**DI Chain:**

```
appDatabaseProvider
       ↓
planDataSourceProvider
       ↓
disciplineRepositoryProvider  (implements abstract DisciplineRepository)
       ↓
disciplineServiceProvider
       ↓
planControllerProvider / progressControllerProvider / disciplineControllerProvider
```

---

## 📦 Key Dependencies

```yaml
dependencies:
  flutter_riverpod: ^2.6.1      # State management
  riverpod_annotation: ^2.6.1   # Code generation
  go_router: ^14.6.2            # Navigation
  drift: ^2.18.0                # Local database (SQLite)
  sqlite3_flutter_libs          # SQLite binaries
  google_fonts: ^6.2.1          # Inter + JetBrains Mono
  gap: ^3.0.1                   # Spacing widget

dev_dependencies:
  riverpod_generator            # Provider code gen
  drift_dev                     # Drift code gen
  build_runner                  # Code generation
```

---

## 🎨 Design System

```dart
// Colors (HSL-based dark theme)
AppColors.background    // HSL(220, 20%, 6%)  - Near black
AppColors.surface       // HSL(220, 20%, 10%) - Cards
AppColors.primary       // HSL(142, 72%, 50%) - Green accent
AppColors.streakGold    // HSL(45, 100%, 60%) - Streak fire
AppColors.textPrimary   // HSL(0, 0%, 95%)    - White text

// Typography
- Inter: Body text
- JetBrains Mono: Code/numbers
```

---

## 📋 60-Day Plan Structure

`assets/data/plan.json`:

```json
{
    "planName": "60-Day Flutter E-Commerce App",
    "days": [
        {
            "day": 1,
            "title": "Project Setup",
            "quote": "Every journey begins with a single step.",
            "tasks": [
                "Create new Flutter project",
                "Run on physical device",
                "Commit initial code to GitHub"
            ]
        }
        // ... 60 days total
    ]
}
```

---

## 🔀 Backend Flexibility

**Current**: Drift (local SQLite) **Future**: Supabase (cloud) - code ready,
just uncomment

Switch backends in ONE place:

```dart
@riverpod
DisciplineRepository disciplineRepository(Ref ref) {
  // return DisciplineRepositoryImpl(...);  // Local
  // return DisciplineRepositorySupabase(); // Cloud (ready)
}
```

---

## 🚀 Flavors

- `dev` - Development
- `stg` - Staging
- `prod` - Production

Run with: `flutter run --flavor dev -t lib/main_dev.dart`

---

## ✅ Architecture Quality

| Aspect               | Status                 |
| -------------------- | ---------------------- |
| Clean Architecture   | ✅ 4-layer separation  |
| Dependency Inversion | ✅ Abstract interfaces |
| Riverpod DI          | ✅ Providers colocated |
| Testability          | ✅ Easy to mock        |
| Backend Agnostic     | ✅ Swap local/remote   |
| Type Safety          | ✅ Strong typing       |
| Offline-First        | ✅ Drift SQLite        |

---

## 🧪 To Run

```bash
# Install dependencies
flutter pub get

# Generate code (Drift + Riverpod)
dart run build_runner build --delete-conflicting-outputs

# Run app
flutter run --flavor dev -t lib/main_dev.dart

# Analyze
flutter analyze
```

---

## 🧭 Current Implementation Overview

### App Purpose

- 60-day “Dev Discipline” app to build consistent coding and shipping habits.
- Each day has tasks toward building a real Flutter e‑commerce app.
- Tracks task completion, streaks, and overall progress using local storage (offline‑first).

### High-Level Architecture

- Feature-first clean architecture under `lib/src`:
  - `core/` – shared systems: theme, router, shared widgets, data utilities, errors.
  - `features/daily_discipline/` – main habit-tracking feature.
  - `features/settings/` – settings screen & theme selection.
  - `onboarding/` – onboarding flow and related models/providers.
- Within `features/daily_discipline/`:
  - `domain/` – entities (`DayPlan`, `Task`, `UserProgress`) and abstract `DisciplineRepository`.
  - `data/` – Drift database, tables, mappers, `plan_data_source` for `plan.json`, repository implementation.
  - `application/` – `DisciplineService` containing core business rules.
  - `presentation/` – Riverpod controllers, pages (`TodayPage`, `PlanPage`), and widgets.

### Entry Point & App Shell

- `lib/main.dart`:
  - Initializes Flutter and reads `user_onboarded` from `SharedPreferences`.
  - Runs `App(isOnboarded, sharedPreferences)`.
- `lib/app.dart`:
  - Wraps the app with `ProviderScope` (Riverpod root).
  - Sets up `ThemeProvider` with `AppTheme.uniform` (light + dark ApparenceKit themes).
  - Uses `MaterialApp.router` with GoRouter and flavor-based title (`F.title`).
- `lib/src/core/widgets/app_shell.dart`:
  - Provides a shared `Scaffold` with:
    - App bar showing “Dev Discipline”.
    - Leading settings icon that pushes the settings page.
    - Bottom navigation bar for Today / Plan routes.

### Navigation (GoRouter)

- `lib/src/core/router/app_router.dart`:
  - Enum `AppRoute { onboarding, today, plan, settingsPage }`.
  - Initial route:
    - Not onboarded → `/onboarding`.
    - Onboarded → `/` (Today).
  - Routes:
    - `/onboarding` → `OnboardingPage`.
    - `ShellRoute` with `AppShell`:
      - `/` → `TodayPage`.
      - `/plan` → `PlanPage`.
    - `/settings` → `SettingPage` (fullscreen dialog, opened from the shell using `pushNamed` so a back arrow appears).

### State Management (Riverpod)

- Riverpod + `riverpod_annotation` with codegen:
  - `DisciplineController`:
    - Builds `DisciplineState` (plan, progress, currentDay, overallProgress).
    - Depends on `DisciplineService`.
    - Watches `planControllerProvider` (loads 60-day plan) and `progressStreamControllerProvider` for live updates.
    - Exposes `toggleTask` to mark tasks completed and recalculate progress.
  - `DisciplineService`:
    - Encapsulates business logic like `calculateCurrentDay`, `calculateOverallProgress`, streak handling, and `getDayStatus`.
  - Drift DB and plan providers are defined in `data/local/...` and `data/local/sources/plan_data_source.dart`.
- Settings:
  - Uses `packageInfoProvider` (`FutureProvider<PackageInfo>`) to load app metadata.

### Persistence & Data

- Local DB using Drift:
  - Tables for progress (`progress_table.dart`).
  - Mappers for converting table rows ↔ domain entities.
- Plan data:
  - `assets/data/plan.json` (+ beginner/intermediate variants) define the 60‑day plan: day number, title, quote, and list of tasks.
  - Loaded via `plan_data_source` in the data layer.
- Remote backend (future):
  - `data/remote/supabase_client.dart` prepared for a future Supabase backend.
  - Backend can be switched in the `disciplineRepository` provider.

### Main UI Screens

- **Today feature** (`presentation/day_page`):
  - `TodayPage`:
    - Watches `disciplineControllerProvider`.
    - Shows loading, error (`TodayErrorView`), or loaded state (`TodayContent`).
  - `TodayContent`:
    - `TodayHeader` with progress ring, current day, title, and streak badge.
    - `QuoteCard` showing the current day’s quote.
    - “Today’s Tasks” header.
    - Sliver list of `TaskItem`s wired to `toggleTask`.
- **Plan feature** (`presentation/plan_page`):
  - `PlanPage`:
    - Same `AsyncValue` pattern; uses `PlanContent` on success.
  - `PlanContent`:
    - `PlanHeader` with 60-day plan title/subtitle.
    - `PlanProgressSummary` with overall stats.
    - Grid of 60 `DayCard`s showing status (locked/current/completed) using `DayStatus`.
    - Tapping open days shows `DayDetailsSheet` bottom sheet with more info.

### Settings & Theme

- `lib/src/features/settings/setting_page.dart`:
  - Uses `ResponsiveCenterScrollable` + `ListView`.
  - Shows app icon (`assets/app-icon/ios-icon.png`), flavor-aware app title, and version/build number.
  - Uses `packageInfoProvider` with `AsyncValue.when` to handle loading/error states.
  - Contains `ThemeSelectorListTile`:
    - Reads current mode from `ThemeProvider.of(context)`.
    - Uses `SegmentedButton<ThemeMode>` for Light/Dark options.
    - Calls `theme.toggle()` when the selected mode changes and persists mode via `SharedPreferences`.
- Global theme:
  - `ThemeProvider` + `AppTheme` in `core/theme/providers`:
    - Manages `ThemeMode`, light/dark `ThemeData`, and system bar colors.
    - Exposes `toggle()` for switching modes and persists the choice.
