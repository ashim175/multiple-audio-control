# SmartVol — Multiple Audio Control

SmartVol is an Android app that replaces the standard volume popup with a compact floating panel. When multiple apps are playing audio, it can control their media volume independently.

## Features

- Floating volume panel with compact and expanded views.
- Separate controls for alarm, notification, ring, and media volume.
- Per-app media volume controls for active audio apps, ordered by which started playing first.
- Optional volume-button interception, including press-and-hold adjustment.
- Option to hide common system apps from the active-app list.
- Uses Shizuku for per-app audio control; it does not add third-party software audio gain.

## Requirements

- Android 10 (API 29) or later.
- Shizuku installed and running for per-app volume controls.
- Display-over-other-apps permission for the floating panel.
- SmartVol enabled in Android Accessibility settings to intercept volume buttons.

## Getting started

1. Install SmartVol.
2. Start Shizuku and grant SmartVol permission from the app.
3. Allow SmartVol to display over other apps.
4. To use volume buttons with the SmartVol panel, enable **SmartVol** in Accessibility settings and turn on **Use SmartVol on volume buttons**.
5. Play audio in multiple apps to see per-app controls in the expanded panel.

Per-app controls require Shizuku. Without it, the panel can still control the device’s standard audio streams.

## Build from source

The Android Studio project is provided in `SmartVol-Android.zip`. Extract it, open the `SmartVol` directory in Android Studio, and build the app. The project uses JDK 17 and Gradle 8.10.2; its minimum Android SDK is 29.

The repository’s GitHub Actions workflow also builds a debug APK. Download the build artifact from a completed workflow run.

## Permissions

SmartVol uses overlay permission to display its volume panel and Accessibility key-event filtering to handle hardware volume buttons. Shizuku permission is used for per-app audio controls.
