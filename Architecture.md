# Architecture

Egg Timer for Android pairs a pure Kotlin timer model (`Timer.kt`) with a `specialUse` Android foreground service (`TimerService.kt`) and persisted state (`TimerStore.kt`) so countdowns and alarms continue reliably with the screen off or across reboots.

## Runtime & Lifecycle Flow

```mermaid
flowchart TD
    UI["MainActivity.kt (Jetpack Compose + Material 3)"] -->|Start / Pause / Resume / Stop / Ice Bath| SVC["TimerService.kt (Foreground Service: specialUse)"]
    SVC --> LOGIC["Timer.kt (Presets & Monotonic Countdown Logic)"]
    SVC <--> STORE["TimerStore.kt (Persisted Timer State)"]
    SVC --> PLAY["AlarmPlayback.kt (Repeating 3-Note Bell on Alarm Stream)"]
    BOOT["TimerBootReceiver.kt (BOOT_COMPLETED / MY_PACKAGE_REPLACED)"] -->|Restores active or elapsed timer| SVC
```

## Source & Test Files (`com.sumoward.eggtimer`)

| File | Responsibility |
| --- | --- |
| `MainActivity.kt` | Single-activity Compose UI, runtime notification permission flow, and debug `debug_timer_seconds` intent extra handling |
| `Timer.kt` | Cooking presets (Soft 6m, Medium 8m, Hard 11m, Ice bath 2m) and pure countdown state transitions |
| `TimerService.kt` | `specialUse` foreground service managing countdown ticks, exact alarms, pause/resume notification actions, and completion alerts |
| `TimerStore.kt` | Persistent storage for active/paused/ringing timer deadlines across process kills and reboots (`allowBackup="false"`) |
| `TimerBootReceiver.kt` | Broadcast receiver for `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` to resume countdowns or ring elapsed timers after unlock |
| `AlarmPlayback.kt` | Repeating alarm playback of the MIT-licensed 3-note bell audio (`app/src/main/assets/chrome-alarm-license.txt`) |
| `app/src/test/.../TimerTest.kt`, `PlaybackProgressTest.kt` | JVM JUnit 4 tests for timer state and playback progress logic |