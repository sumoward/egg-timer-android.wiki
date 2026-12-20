# AI Lessons Learned — Egg Timer for Android

## The next system alarm is not a private app timer

[Devin Review on PR #1](https://github.com/sumoward/egg-timer-android/pull/1) found that `setAlarmClock` made the egg timer the system's next alarm and displaced an existing Do Not Disturb cutoff. The agent switched to an exact elapsed-realtime alarm. Testing the countdown alone would not have exposed the system-wide interaction.

## CI and emulators expose different problems

The build PR records Maven Central rate limiting on CI runners, which prompted the mirror init script used by the Android check. Unit tests, lint and a debug build do not test audible alarms. The debug-only duration override shortened manual feedback; comparison with the stock Clock app showed the same premature silence on the same emulators. That made the emulator audio result inconclusive, not a pass on physical phones.

[Release PR #3](https://github.com/sumoward/egg-timer-android/pull/3) review flagged signatures and debug-only timer controls in a distributed APK. The tagged workflow publishes a debug APK, not a production-signed upgrade.
