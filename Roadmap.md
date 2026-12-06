# Roadmap

[ROADMAP.md](https://github.com/SaiNissankula/LiftLog/blob/main/ROADMAP.md) is the order, and the issues are the source of truth. This page doesn't copy the list, so it can't go stale. It sums up where things stand.

## Recently shipped

- **App Store submission:** 0.2.0, free, in App Review since December 6, 2026.
- **App Clip for shared routines:** a friend taps a routine shared in iMessage and runs it with no install ([#97](https://github.com/SaiNissankula/LiftLog/issues/97), [#108](https://github.com/SaiNissankula/LiftLog/pull/108)).
- **[Programs v1](https://github.com/SaiNissankula/LiftLog/issues/43):** repeating 1–14 slot cycles of routines and rest days, with Next up, volume balance and adherence. Built on the Mac or the iPhone.
- **iCloud sync** between the iPhone, watch and Mac, with the schema deployed to Production ([#9](https://github.com/SaiNissankula/LiftLog/issues/9), [#23](https://github.com/SaiNissankula/LiftLog/issues/23)).
- **A store that's safe to share:** unit-free weights, no duplicate library, history that doesn't change when an exercise is edited, safe watch commands, no silent save failures ([#65](https://github.com/SaiNissankula/LiftLog/issues/65)–[#68](https://github.com/SaiNissankula/LiftLog/issues/68), [#72](https://github.com/SaiNissankula/LiftLog/issues/72)).
- **iMessage program sharing**, with a .liftlog file fallback ([#60](https://github.com/SaiNissankula/LiftLog/issues/60)).
- **TestFlight upload** on every green build of main ([#3](https://github.com/SaiNissankula/LiftLog/issues/3)).
- Apple Watch complications and Action button, and the Mac app in the same repo.

## Now: 0.2.0 in App Review

0.2.0 (build 347700343387), free and with the App Clip, went to App Review on December 6, 2026. It's Waiting for Review, set to manual release. After release comes one month of capped Apple Ads as a learning exercise, then a kill review at release + 30 days: kill it if fewer than 20% of installs log a workout in week 2, or if there's less than 1 organic install for every 5 paid ([plan](https://github.com/SaiNissankula/LiftLog#launch-plan-and-kill-criteria)). The device checks and trust fixes ([#82](https://github.com/SaiNissankula/LiftLog/issues/82), [#84](https://github.com/SaiNissankula/LiftLog/issues/84)) wait on that review.

## Why trust comes first

About 2,000 Google Play reviews and 46 App Store reviews of Strong and Hevy say the same thing: people leave over lost data and paywalls, not missing features. Programs didn't come from that research. It's a deliberate bet on a differentiator, and it's labeled as one.

## Changing the roadmap

1. Open or update the issue with a size and an appetite.
2. Move its line in ROADMAP.md in a PR. Lines link to issues and don't duplicate them.
3. Things nobody has decided yet go under "Open decisions" in ROADMAP.md.
