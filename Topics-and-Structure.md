# Topics and Structure

Under `app/src/main/java/com/sumoward/eggtimer/`, `MainActivity.kt` draws the Compose timer and recipe dialog, while `TimerService.kt` owns the foreground timer and completion. `Timer.kt` implements presets, deadlines and transitions. It uses elapsed realtime while the device is on, so calendar clock changes do not move a running deadline.

`TimerStore.kt` persists state. After a reboot, `TimerBootReceiver.kt` restores a running or elapsed timer using the saved wall-clock deadline because elapsed realtime starts over. `AlarmPlayback.kt` loops the bundled bell on the alarm stream. Completion can open a full-screen alert when allowed, or fall back to an ongoing notification.

The debug and release source sets supply separate duration-override implementations; the release version ignores the ADB extra. See the [original architecture diagram](https://github.com/sumoward/egg-timer-android/wiki/Architecture).
