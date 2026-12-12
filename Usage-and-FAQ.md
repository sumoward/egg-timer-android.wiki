# Usage and FAQ

## Cooking Presets

Built for **large, fridge-cold eggs** lowered into already-boiling water (gentle boil):

| Doneness | Cook Time | Next Phase |
| --- | --- | --- |
| **Soft** | 6 minutes | **Start 2-min ice bath** |
| **Medium** | 8 minutes | **Start 2-min ice bath** |
| **Hard** | 11 minutes | **Start 2-min ice bath** |

Only one timer runs at a time. The alarm repeats at the end of cooking or cooling until you stop it or start the 2-minute ice bath. Stopping the bell keeps the completion message visible until you move on.

You can tap **Pause timer** / **Resume timer** in the app or notification shade during either phase; remaining time persists across app restarts.

## Permissions Explained

- `POST_NOTIFICATIONS`: Show live countdown and stop/pause controls in the notification shade
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE`: Keep the user-started egg timer running with the screen off
- `USE_EXACT_ALARM` (and `SCHEDULE_EXACT_ALARM` up to API 32) + `WAKE_LOCK`: Ring reliably at completion
- `USE_FULL_SCREEN_INTENT`: Optionally wake the display on completion if allowed in Android settings
- `RECEIVE_BOOT_COMPLETED`: Restore an active or elapsed timer once Android boots and unlocks

No internet, location, or analytics permissions exist (`allowBackup="false"`).

## Known Limitations

Sustained alarm playback has not yet been confirmed on a physical Android device. On Android emulators, the alarm audio can stop early before **Stop alarm** is tapped (the stock Android Clock timer behaved identically on the same emulators).