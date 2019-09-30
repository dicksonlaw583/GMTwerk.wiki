Welcome to the official GMTwerk Wiki!

## Basic Concepts

- [[Installing GMTwerk]]
- [[Central Idea for GMTwerk]]
- [[Selectors]]
- [[Concept of Payloads]]
- [[Helper-Hosted vs. Self-Hosted]]

## Actors

### Timing
- [[Delayer]]: Run an action once after a certain period of time. Designed to replace one-time alarms.
- [[Repeater]]: Run an action periodically. Designed to replace self-restarting alarms.
- [[Timekeeper]]: Keep an internal countdown or countup clock, and optionally execute scripts at certain time points. Designed to replace timelines.

### Animation
- [[Tweener]]: Smoothly animate a variable to a new value over time.
- [[Twerker]]: Animate a variable to and from a target value over time.

### Variable Handling
- [[Tracker]]: Synchronize pairs of values by smoothly transitioning one value to the other when they become unequal.
- [[Logger]]: Record historical values of a variable over time.

### Background Work
- [[Worker]]: Run an action every step in the background.
- [[Responder]]: Run a condition check every step in the background, and execute a payload when it becomes true.
- [[Collector]]: Capture callbacks from other sources, and fire a single callback when any or all of them have responded.

## For Contributors

- [[The Test Suite]]
- [[Low-Level Format]]
- [[Contribution Policy]]
