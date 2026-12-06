# Design: two panes

## Layouts

| Posture | Layout |
|---|---|
| Open, held wide | Two panes split at the hinge. Log left, context right. |
| Open, held tall | The closed single-column design, scaled up |
| Closed, or any regular iPhone | One column, with the context in a strip on top that you tap to expand |

The split uses the system's fold region (`reservedRegions(kind: .division)`) and falls back to the middle of the screen. No control crosses the fold, on any screen, including home, history and settings.

## The right pane

**Top 40%, fixed:** sets done of planned, elapsed time, volume, a progress bar per exercise, and muscles worked so far against plan. Closed, the same numbers sit in the top strip.

**Bottom 60%, live.** It's a small state machine, not tabs:

| State | Shows | Entered when |
|---|---|---|
| Load | Target weight, last session, plates per side, the bells to grab, or the stack with the pin | Before a set |
| Switch sides | Short orange timer (20 s default, per exercise, 0 skips) | Left side of a unilateral set ticked |
| Rest | Rest timer with −15 / +15 / Skip | A set (or the right side) ticked |
| Next | What's next, warm-up ramp, e1RM trend | Exercise finished |
| Summary | PRs and volume by muscle | Workout finished |

Swiping pins a view (plate loader, last session, trend). The next tick releases the pin.

## Feel

Firm haptic and pop on tick. Beeps for the last three seconds of rest, then a chime. A fanfare for a PR. Sounds follow the silent switch and play over music; both sounds and haptics can be turned off. Pane changes cross-fade rather than cut.
