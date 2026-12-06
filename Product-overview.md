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
- No subscription for lifters and no data collection. Pricing is now a hypothesis: free for lifters, a paid coach tier (see below).
- No account. Review research on Strong and Hevy found lost data and paywalls are what drive people away, so trust beats features.

## What was cut from v1, and why

| Cut | Reason |
|---|---|
| Social feed, sharing, coaching content | Not part of the journey. Every pixel goes to the workout. |
| Cardio | Stays in Apple Health. Timed holds are now on the roadmap. |
| Starting or editing workouts on the watch | Watch v1 only removes the need to pick up the phone mid-set. Standalone watch workouts are in Later. |
| Automatic progression rules | Programs v1 schedules what to lift, not what weight. Last time plus RPE covers the weight call; simple next-weight hints are in Later ([#86](https://github.com/SaiNissankula/LiftLog/issues/86)). |

## Current plan: free launch with a kill date

LiftLog 0.2.0, with the App Clip, is in App Review (submitted December 6, 2026). It launches free: no ads, no tracking, no account. After release, one month of capped Apple Ads runs as a learning exercise, not a bet that ads can carry the app. The kill review comes at release + 30 days: kill it if fewer than 20% of installs log a workout in week 2, or if there's less than 1 organic install for every 5 paid. Otherwise keep it up and look at the coach tier. The sections below are the earlier thinking that led here.

## Lesson learned: building isn't the bottleneck, distribution is

I set out to prove a better product could win. What I actually proved is that a credible multi-platform app (iPhone, Apple Watch, Mac, iCloud sync, CI, TestFlight) now takes about a weekend of directing agents. That makes building table stakes, not a moat. If I can do it in a weekend, so can anyone with a competing idea.

So the real job is distribution, and the math is unforgiving. A one-time $2.99 sale nets about $2.54 under Apple's 15% small-business rate, while the median Apple Ads cost per install for US Health & Fitness apps was $3.77 in 2025 ([AppTweak](https://www.apptweak.com/aso-blog/apple-ads-benchmarks)). One paid install costs more than a sale earns, before anyone even buys. Ads can't carry this. Strong and Hevy didn't win on features. They won on years of word of mouth, reviews and social features. A better logger with no way to spread is a hobby.

### Business model hypothesis (unvalidated)

*This is the earlier plan, including the $2.99 math above, kept for the record. The current plan at the top of this page replaced it.*

**The growth loop is program sharing.** Lifters already send each other programs, and coaches send them to clients. LiftLog shares a program through iMessage, so every send is a chance to reach someone new.

1. **An App Clip from the shared link.** The receiver taps the link and logs that one workout with no install. The data hands off to the full app through an app group if they install. It's scoped to exactly that, because App Clips have a size cap, have their data cleared, and can't use HealthKit.
2. **Free for lifters.** Logging, history and sync cost nothing. The review research found that paywalls are the top reason people leave Strong and Hevy, and a paywall on the receiver would break the loop.
3. **A paid tier for senders, meaning coaches.** Client progress views, bulk sends and adherence tracking. Few buyers, but they have a real budget and a business reason to pay.
   - *Potential idea, not a commitment:* the coach's view can work without a server. **v1 (M):** the lifter taps "Send to coach", which sends a .liftlog history file over Messages or AirDrop (program sharing in reverse), and the coach's Mac app imports it into a per-client view. It's manual, but it's private by design and enough to test whether coaches care. **v2 (L+):** live sharing with CloudKit record sharing (CKShare) from the lifter's iCloud to the coach's Mac. SwiftData's CloudKit sync doesn't support shared records, so this needs lower-level CloudKit, and it's only worth building if v1 proves demand.
4. **How I'd validate it.** About 20 real lifters and a few coaches on TestFlight. Measure share-to-install (how many receivers log a workout, and how many install), and ask coaches to pay before building the coach tier.

**Rejected: a free App Clip with a paid full app.** It looks like a neat funnel, but it puts the paywall on the person who was just sent a program, which is exactly the churn the review research measured.

None of this is tested. It replaces the one-time $2.99 plan if the TestFlight numbers support it.
