# Testing

`testDebugUnitTest` runs `TimerTest`, `PlaybackProgressTest` and `RecipesTest`, covering timer state, playback-stall decisions and recipe data. In **Android checks**, CI runs those tests, `assembleDebug` and lint on pull requests; the push filter is `main` even though the default branch is `master`.

For a manual test, set the debug ADB override from [Setup and Build](https://github.com/sumoward/egg-timer-android/wiki/Setup-and-Build), close or lock the app during cooking, acknowledge the alarm, start the bath and acknowledge its alarm. Also try pause/resume from the notification.

[PR #1](https://github.com/sumoward/egg-timer-android/pull/1) records five Android 15 emulator rounds covering real-duration timing, background and lock-screen alerts, clock changes, reboot, large text and Do Not Disturb. Emulator Doze was also exercised. Sustained alarm audio on a physical phone was not confirmed.
