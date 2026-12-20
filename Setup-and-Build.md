# Setup and Build

Install JDK 17, Android SDK Platform 35 and Build Tools 34.0.0. Set `ANDROID_HOME` or open the repository in Android Studio. The app runs on Android 8.0 (API 26) or later.

```sh
./gradlew --init-script .github/maven-central-mirror.init.gradle testDebugUnitTest assembleDebug lint
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The tagged `v*` release workflow publishes a **debug** APK to GitHub Releases when run successfully; the command above builds one independently. An APK built with a different debug signing key cannot update an existing install.

## Shorten a manual test

In the debug APK only, this changes *new* countdowns to five seconds. It does not change an already-running timer. Pass `0` instead of `5` to restore the normal durations.

```sh
adb shell am start --activity-single-top -n com.sumoward.eggtimer/.MainActivity --ei debug_timer_seconds 5
```