# Setup and Build

## Prerequisites

- **JDK 17** (CI uses Temurin 17)
- **Android SDK Platform 35** (`compileSdk = 35`, `targetSdk = 35`, `minSdk = 26` / Android 8.0+)
- **Android SDK Build Tools 34.0.0**
- Set `ANDROID_HOME` to your SDK directory or open the repository in Android Studio.

## Build, Test, and Lint

```sh
./gradlew --init-script .github/maven-central-mirror.init.gradle testDebugUnitTest assembleDebug lint
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

You can also transfer `app/build/outputs/apk/debug/app-debug.apk` to an Android 8.0+ device and install it directly.

### Fast Debug-Only Alarm Testing

In **debug APK** builds only, you can override the duration of *new* countdowns to 5 seconds via ADB without affecting an already-running timer:

```sh
adb shell am start --activity-single-top -n com.sumoward.eggtimer/.MainActivity --ei debug_timer_seconds 5
```

Restore normal preset durations:

```sh
adb shell am start --activity-single-top -n com.sumoward.eggtimer/.MainActivity --ei debug_timer_seconds 0
```

## Continuous Integration

`.github/workflows/android.yml` (**Android checks**) runs on pushes to `main` and all pull requests on `ubuntu-24.04`:
- Sets up Temurin JDK 17 and Android SDK Platform 35 + Build Tools 34.0.0
- Executes `./gradlew --no-daemon --init-script .github/maven-central-mirror.init.gradle testDebugUnitTest assembleDebug lint`