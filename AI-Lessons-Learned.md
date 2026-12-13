# AI & Agent Lessons Learned (Egg Timer for Android)

This page records what we learned about working with AI and autonomous coding agents while building **Egg Timer for Android** (`sumoward/egg-timer-android`).

## How AI & Agents Interacted with Android Foreground Services & Compose

- **Monotonic clock vs. wall-clock persistence needs clear separation:** Using elapsed-realtime monotonic math while awake and persisting recovery state in `TimerStore` + `TimerBootReceiver` across restarts and reboots prevented subtle drift bugs when wall-clock time shifts.
- **ADB quick-test mode accelerates agent verification:** Exposing a short-duration test mode lets developers and agents verify the full boil → alarm → 2-minute ice-bath transition in seconds instead of waiting 6–11 real minutes.
- **Reusing proven assets across platforms keeps UX consistent:** Sharing the MIT-licensed three-note bell audio and exact 6 / 8 / 11 + 2-minute presets from `egg-timer-chrome` ensured identical behavior across desktop and mobile.

## Verification Boundaries

- **Gradle build/unit/lint vs. real device alarm audio:** State persistence and countdown logic verify cleanly on the JVM, while Android's alarm volume stream, Doze-mode wakeups, and emulator audio quirks require real-device verification.

## Practical Takeaways

- **Always build a fast-forward or short-duration test mode for timers:** Real-time waits slow down both manual and automated end-to-end checks.
- **Treat reboot and process-death recovery as core requirements:** Persist timer deadlines immediately on state transitions, not on `onDestroy`.
- **Keep sibling-platform presets in sync:** Shared constants and assets make cross-platform apps feel cohesive.
