# DEBUGGED

Simple Android debug log viewer app.  
Logo: blue terminal-style **BGGR**

This project shows sample debug log entries in a dark terminal aesthetic.  
You can later replace the sample data with real queries from a local Room/SQLite database or a backend.

---

## Requirements

- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17
- Android SDK 34

---

## How to build the APK

1. Unzip this folder.
2. Open **Android Studio**.
3. Choose **Open** and select the root folder of this project (`DEBUGGED`).
4. Wait for Gradle sync to finish.
5. In the top menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. When finished, click the link in the notification or go to:
   `app/build/outputs/apk/debug/app-debug.apk`

That APK is installable on any Android device (API 26+).

### To create a release (signed) APK

1. **Build → Generate Signed Bundle / APK**
2. Choose APK → Create new keystore (or use an existing one)
3. Follow the wizard
4. Select the `release` build variant

---

## Project structure

```
DEBUGGED/
├── app/
│   ├── src/main/
│   │   ├── java/com/debugged/app/MainActivity.kt
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml
│   │   │   ├── mipmap-*/ic_launcher.png   ← BGGR logo
│   │   │   └── values/
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── logo_BGGR_source.jpg
└── README.md
```

---

## Logo

The launcher icon is the blue terminal-style text **BGGR** on a dark background.  
Source image is included as `logo_BGGR_source.jpg`.

---

## Next steps (optional)

- Replace the hard-coded list in `MainActivity.kt` with a real Room database or file-based log reader.
- Add pull-to-refresh or a “Download full JSON dump” button.
- Connect to a backend that supplies the classical + entanglement debug traces described in earlier designs.

---

**DEBUGGED** – local debug log viewer with BGGR terminal identity.
