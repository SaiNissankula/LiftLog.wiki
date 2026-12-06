# Architecture

One repo holds everything: the iPhone, watch and Mac apps and the shared **LiftLogKit** package.

```
LiftLogKit/       Shared Swift package: data model, routines, programs, store safety (at the repo root)
LiftLog/          iPhone app
LiftLogWatch/     Apple Watch app
LiftLogWidgets/   Rest timer Live Activity
LiftLogTests/     App tests (Swift Testing)
Mac/              Mac routine and program builder (Mac/LiftLogMac.xcodeproj)
```

- SwiftUI for iOS 27, watchOS 27 and macOS, with SwiftData for storage.
- **LiftLogKit** is a local package for both the iPhone and Mac projects, so a model change builds and tests against both in the same pull request.
- One observable `WorkoutSession` owns the pane state machine, the rest timer, PR detection and watch sync, so the views stay thin. Moving it into LiftLogKit is planned before standalone watch workouts ([#69](https://github.com/SaiNissankula/LiftLog/issues/69)).
- **Watch sync** uses WatchConnectivity. The phone pushes a small state snapshot, and the watch sends back commands (tick, ±rest, ±reps, ±weight). Commands run once, only while fresh, and only on the set shown. Heart rate comes from a HealthKit workout session on the watch.
- **iCloud:** one container, `iCloud.com.sainissankula.liftlog`, shared by the iPhone, watch and Mac. The schema is deployed to CloudKit Production, and from now on changes to it must be additive only. Simulator builds keep data local.
- **Store safety:** each workout stores the unit it was logged in, built-in exercises merge by a stable key, and finished workouts keep exercise details as they were. If the store can't open, the app shows a recovery screen instead of crashing.
- Sounds are short tones synthesized for the app, with no third-party assets.

## Tests and CI

- **App tests** (61, `LiftLogTests/`): calculations, models, the workout session, programs, CSV, the Action button, watch commands.
- **Kit tests** (60, `LiftLogKit/Tests/`): the CloudKit schema snapshot, store safety, routines, programs, muscle tags, store maintenance and store health. An additive-only check fails if a field in the Production schema is removed, renamed or retyped.
- One GitHub Actions run builds and tests everything on every PR and every push to main: LiftLogKit tests, the Mac build, and the iPhone and watch tests. It also checks that deployment targets don't need a beta OS.
- `main` is branch-protected: changes go through a PR with passing tests.
- Every green build of main uploads to **TestFlight**. TestFlight and App Store builds use the release Xcode, because App Store Connect refuses uploads from a beta.
- Views and layout are checked by screenshots in `docs/screenshots/`.

## Running it

- **iPhone:** open `LiftLog.xcodeproj` in Xcode 27, set your Team, and run the **LiftLog** scheme. In Debug, `-demo` seeds four weeks of history. `-shot rest|picker|summary|home` opens a screen for screenshots, and `-importCSV /path` tests an import.
- **Mac:** open `Mac/LiftLogMac.xcodeproj` and run **LiftLogMac**. `-sample` opens an in-memory store with sample routines and a program, and `-syncReport` prints iCloud sync events.
- **Kit:** `cd LiftLogKit && swift test`.
