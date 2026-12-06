# Architecture

- SwiftUI for iOS 27 and watchOS 27, plus a macOS app. SwiftData for storage.
- **LiftLogKit**, a Swift package, holds the shared data model and routine editing. The iPhone and Mac apps both build on it, so a model change reaches both at their next build. The Mac app now lives in this repo.
- One observable `WorkoutSession` owns the pane state machine, the rest timer, PR detection and watch sync, so the views stay thin.
- **Watch sync** uses WatchConnectivity. The phone pushes a small state snapshot and the watch sends back commands (tick, ±rest, ±reps, ±weight). Heart rate comes from a HealthKit workout session on the watch.
- **iCloud:** Debug builds keep data on the device. Release builds turn on CloudKit sync through one container shared by the iPhone and the Mac.
- Sounds are short tones synthesized for the app, with no third-party assets.

## Targets

| Target | What it is |
|---|---|
| LiftLog | iPhone app |
| LiftLogWatch | Apple Watch app |
| LiftLogWidgets | Rest timer Live Activity |
| LiftLogTests | Unit tests (Swift Testing) |
| Mac app | Routine builder on LiftLogKit |

## Tests and CI

Unit tests cover the lifting math, auto-fill, L/R sets, carries, PRs, and Strong/Hevy import and export. GitHub Actions runs them on every pull request and every push to main. `main` is branch-protected: changes go through a PR with passing tests. Views and layout are checked by screenshots in `docs/screenshots/`.

## Running it

Open the project in Xcode 27 or later, set your own Team in Signing & Capabilities, and run the **LiftLog** scheme. In Debug, the `-demo` launch argument seeds four weeks of history; add `-shot rest`, `-shot picker`, `-shot summary` or `-shot home` to open a screen for screenshots, or `-importCSV /path/to/export.csv` to test an import.
