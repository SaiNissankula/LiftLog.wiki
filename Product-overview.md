# Product overview

## The job

Between sets, a lifter does four or five things at once: fixes the set they just logged, watches the rest clock, checks last time, works out what to load next, and maybe skips a song. Strong and Hevy stack those jobs as screens and popups, so each one hides the others. A foldable can show them side by side.

## Who it's for

Lifters who log every set, on an iPhone Duo first, then any iPhone (the closed single-column layout is the whole app there). The first user is the builder, which keeps the feedback loop to one workout.

## The user journey

A session has five moments: **set up, lift, rest, load the next set, wrap up.**

| Moment | Where Strong and Hevy break | What LiftLog does |
|---|---|---|
| Set up | Adding exercises takes several screens | One-screen picker, numbered selection, one big Add button |
| Lift | Phone layout stretched across the unfolded screen | Two panes split at the hinge |
| Rest | Timer is a popup over the log | Timer lives in the right pane; the log stays editable |
| Load next set | Plate math in your head; last session on another screen | Plates, bells or stack drawn for the next set; last time one glance away |
| Throughout | Flat taps, little feedback | Instant haptics and sound; save happens after |

## Decisions

- Two panes when wide, never one stretched layout.
- The right pane has a fixed top (40%, whole workout) and a live bottom (60%, the next thing you need).
- Closed is a first-class layout, not a fallback.
- The watch is a remote, not a second app. The phone is the source of truth.
- One-time price, no subscription, no data collection.
- No account. Review research on Strong and Hevy found lost data and paywalls are what drive people away, so trust beats features.

## What was cut from v1, and why

| Cut | Reason |
|---|---|
| Social feed, sharing, coaching content | Not part of the journey. Every pixel goes to the workout. |
| Cardio | Stays in Apple Health. Timed holds are now on the roadmap. |
| Starting or editing workouts on the watch | Watch v1 only removes the need to pick up the phone mid-set. Standalone watch workouts are in Later. |
| Automatic progression rules | Programs v1 schedules what to lift, not what weight. Last time plus RPE covers the weight call; simple next-weight hints are in Later ([#86](https://github.com/SaiNissankula/LiftLog/issues/86)). |
