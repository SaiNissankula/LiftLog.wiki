# Roadmap

[ROADMAP.md](https://github.com/SaiNissankula/LiftLog/blob/main/ROADMAP.md) is the order, and the issues are the source of truth. This page doesn't copy the list, so it can't go stale. It sums up where things stand.

## Recently shipped

- **[Programs v1](https://github.com/SaiNissankula/LiftLog/issues/43):** repeating 1–14 slot cycles of routines and rest days, with Next up, volume balance and adherence. Built on the Mac or the iPhone.
- **iCloud sync** between the iPhone, watch and Mac, with the schema deployed to Production ([#9](https://github.com/SaiNissankula/LiftLog/issues/9), [#23](https://github.com/SaiNissankula/LiftLog/issues/23)).
- **A store that's safe to share:** unit-free weights, no duplicate library, history that doesn't change when an exercise is edited, safe watch commands, no silent save failures ([#65](https://github.com/SaiNissankula/LiftLog/issues/65)–[#68](https://github.com/SaiNissankula/LiftLog/issues/68), [#72](https://github.com/SaiNissankula/LiftLog/issues/72)).
- **iMessage program sharing**, with a .liftlog file fallback ([#60](https://github.com/SaiNissankula/LiftLog/issues/60)).
- **TestFlight upload** on every green build of main ([#3](https://github.com/SaiNissankula/LiftLog/issues/3)).
- Apple Watch complications and Action button, and the Mac app in the same repo.

## Now: a trustworthy TestFlight build that never loses data

Device checks on the real Duo, the watch and Mac ↔ iPhone sync, then trust fixes: the watch shows a tick as pending until the phone confirms it ([#82](https://github.com/SaiNissankula/LiftLog/issues/82)), and deletes get undo ([#84](https://github.com/SaiNissankula/LiftLog/issues/84)). The full list is in ROADMAP.md.

## Why trust comes first

About 2,000 Google Play reviews and 46 App Store reviews of Strong and Hevy say the same thing: people leave over lost data and paywalls, not missing features. Programs didn't come from that research. It's a deliberate bet on a differentiator, and it's labeled as one.

## Changing the roadmap

1. Open or update the issue with a size and an appetite.
2. Move its line in ROADMAP.md in a PR. Lines link to issues and don't duplicate them.
3. Things nobody has decided yet go under "Open decisions" in ROADMAP.md.
