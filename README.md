<div align="center">

<img src="assets/icon.png" alt="TC Library icon" width="120" />

# TC Library 2.5

**A pocket-sized terminal command reference for Linux, Windows, macOS and ADB.**
Search, browse and copy commands, all offline.

[![Release](https://img.shields.io/github/v/release/soorajacontec/TC-Library?style=for-the-badge&color=3fb950)](https://github.com/soorajacontec/TC-Library/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-8-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)

[**⬇ Download APK**](https://github.com/soorajacontec/TC-Library/releases/latest/download/TC-Library-2.5.apk)

<br />

<img src="screenshots/overview.png" alt="TC Library on Linux, Windows, Mac and ADB tabs" width="100%" />

</div>

---

## ✨ Features

- 📚 **1,200+ commands** across four platforms
- 🔍 **Instant search** over command names, descriptions and tags
- 🗂️ **Category filters** (Files, System, Network, Text and more)
- 📋 **One-tap copy** of a command or its syntax
- 🌙 **Dark terminal-style UI** that is easy on the eyes
- ✈️ **Works offline**, with no account and no tracking
- 🪶 **Tiny**: about 4 MB, and the only permission is `INTERNET`

## 📦 Command coverage

| Platform | Commands |
| :-- | :--: |
| 🐧 Linux | 721 |
| 🪟 Windows (CMD and PowerShell) | 664 |
| 🍎 macOS | 305 |
| 🤖 ADB | 220 |

Counts are as shown in the app and include commands that appear on more than one platform.

## 📸 Screenshots

<div align="center">
<table>
  <tr>
    <td align="center"><img src="screenshots/linux.png" width="220" /><br /><sub><b>Linux</b></sub></td>
    <td align="center"><img src="screenshots/windows.png" width="220" /><br /><sub><b>Windows</b></sub></td>
    <td align="center"><img src="screenshots/search.png" width="220" /><br /><sub><b>Search</b></sub></td>
    <td align="center"><img src="screenshots/adb.png" width="220" /><br /><sub><b>ADB</b></sub></td>
  </tr>
</table>
</div>

## 🚀 Install

1. Download [`TC-Library-2.5.apk`](https://github.com/soorajacontec/TC-Library/releases/latest/download/TC-Library-2.5.apk) from the [latest release](https://github.com/soorajacontec/TC-Library/releases/latest).
2. Allow **Install unknown apps** for your browser or file manager.
3. Open the APK and tap **Install**.

Requires Android 7.0 (API 24) or newer.

## 🛠️ Build from source

Requirements: Node.js 18+, JDK 17+, Android SDK.

```bash
git clone https://github.com/soorajacontec/TC-Library.git
cd TC-Library
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/`. You can also open the `android/` folder in Android Studio.

After editing anything in `www/`, run `npx cap sync android` again.

## 🗂️ Project structure

```
.
├── www/                  # Web app: index.html, manifest, service worker, icons
├── android/              # Capacitor-generated Android project
├── assets/               # README images
├── screenshots/          # App screenshots
├── capacitor.config.json
└── package.json
```

## 🧰 Tech stack

HTML, CSS and JavaScript (single-file web app), [Capacitor 8](https://capacitorjs.com/), Gradle and the Android SDK.

## 🙌 Credits

Created by **SSK-BLUM**.

## 📄 License

Released under the [MIT License](LICENSE).
