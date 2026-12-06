# LiftLog wiki

LiftLog is a native SwiftUI strength-training logger built for the iPhone Duo, Apple's foldable. Open and held wide, the left half is the workout log and the right half is a context pane that switches on its own: rest timer, plates or weight stack, last session, progress. Nothing pops up over the log. An Apple Watch app works as a remote, and a Mac app builds routines from the same data.

This wiki is for people building or contributing to LiftLog. It explains why the app works the way it does. The code, [README](https://github.com/SaiNissankula/LiftLog#readme) and [issues](https://github.com/SaiNissankula/LiftLog/issues) hold the detail.

## Pages

- [[Product overview|Product-overview]]: what it is, who it's for, and the decisions that shape it
- [[Friction method|Friction-method]]: how problems are found and ranked
- [[Design: two panes|Design-two-panes]]: the layout rules and the right-pane state machine
- [[Features]]: what ships today, with its Kano class
- [[How we prioritize|How-we-prioritize]]: north star, RICE, Kano, appetite
- [[Roadmap]]: what's in Now, and where the full list lives
- [[Architecture]]: targets, data flow, tests and CI

## Rules that don't bend

1. Nothing covers the log. Every parallel job between sets gets a permanent place.
2. No control crosses the fold.
3. Folding never loses your place: a half-typed weight, scroll position and a running timer survive it.
4. CSV in and out. No lock-in.
