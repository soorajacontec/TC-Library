# TC Library 2.5 (Android)

An offline terminal command reference for **Linux, Windows, macOS and ADB**, packaged as an Android app with [Capacitor](https://capacitorjs.com/). Browse commands, copy them or their syntax, and keep them on hand without a network connection.

- **App ID:** `com.tclibrary.app`
- **Version:** 2.5
- **Min SDK:** 24 (Android 7.0) · **Target SDK:** 36
- **Permissions:** `INTERNET` only

## Features

- Command reference for Linux, Windows, macOS and ADB
- One-tap **Copy command** and **Copy syntax** buttons
- Dark terminal-style UI
- Works offline (service worker, PWA manifest)
- Installable as a PWA or as a native Android APK

## Download

Prebuilt APKs are in the repository root:

- `TC-Library-2.5.apk` (latest)
- `TC-Library-2.0.apk`

Enable "Install unknown apps" on your device, then open the APK to install it.

## Project structure

```
.
├── www/                  # Web app (index.html, manifest.json, sw.js, icons)
├── android/              # Capacitor-generated Android project
├── capacitor.config.json # Capacitor configuration
└── package.json
```

## Building from source

Requirements: Node.js 18+, JDK 17+, Android SDK.

```bash
npm install
npx cap sync android
cd android
./gradlew assembleDebug      # APK: android/app/build/outputs/apk/debug/
```

Or open the `android/` folder in Android Studio and run it.

After editing anything in `www/`, run `npx cap sync android` again.

## Tech stack

- HTML / CSS / JavaScript (single-file web app)
- Capacitor 8 (`@capacitor/android`, `@capacitor/core`)
- Gradle / Android SDK

## License

Released under the [MIT License](LICENSE).
