# 700 Root

A native Android dashboard project with a purple Quest-inspired interface.

## Included
- Device/model/product/codename and Android build information
- Read-only `su -c id` root-status probe
- Local diagnostic log
- GitHub Actions workflow that builds a debug APK

## Important boundary
This project is a dashboard, not a kernel exploit. It does not contain Tiramisu's
rooting engine, exploit offsets, kernel writes, or SukiSU installation code.
The disabled root-engine button is intentionally non-functional; the app will
not claim to root a headset when no rooting engine is present.

## Build an APK
1. Create a GitHub repository and upload this folder's contents.
2. Open **Actions** and run **Build 700 Root APK** (or push to `main`).
3. Download the `700-Root-debug-apk` artifact from the workflow run.
4. The APK is at `app-debug.apk` inside the downloaded artifact.

For local Android Studio builds, open this folder as an existing Gradle project
and run the `assembleDebug` Gradle task.
