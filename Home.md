Welcome to the egg-timer-android wiki!
# Egg Timer for Android — Wiki

Welcome to the documentation Wiki for **Egg Timer for Android** (`com.sumoward.eggtimer`), a Kotlin and Jetpack Compose kitchen timer for large, fridge-cold eggs with a separate 2-minute ice-bath phase, persistent foreground countdown, and repeating three-note alarm bell.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — small, offline, zero-tracking mobile tools built alongside [Egg, exactly (Chrome)](https://github.com/sumoward/egg-timer-chrome).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites (JDK 17, Android SDK 35), Gradle build/lint/test commands, ADB quick-test mode, and CI checks
- **[Architecture](Architecture)** — Jetpack Compose UI, `TimerService` foreground service, `TimerStore`, `TimerBootReceiver`, `AlarmPlayback`, and Mermaid flow diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Cooking presets (6 / 8 / 11 min + 2-min ice bath), permissions, reboot recovery, and known emulator audio limitations

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Monotonic countdowns across reboots, foreground service lifecycle, and cross-platform parity with Chrome

## What Was Explored Here

- Running a monotonic countdown that ignores wall-clock adjustments while Android stays awake
- Persisting timer state across pauses, app restarts, package replacements, and device reboots via `TimerStore` + `TimerBootReceiver`
- Reusing the MIT-licensed three-note bell audio from [`sumoward/egg-timer-chrome`](https://github.com/sumoward/egg-timer-chrome) on Android's alarm volume stream