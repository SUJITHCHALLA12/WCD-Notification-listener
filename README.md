# WCD — Android Application

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-Integrated-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Build-Gradle%20Kotlin%20DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" />
</p>

> A Kotlin-based Android application built with modern Android development practices — Firebase backend, Room local database, and a clean architecture setup using KSP.

---

## 📱 About

**WCD** is an Android application developed using **Kotlin** and **Android Studio**, inspired by terminal-style workflows and directory navigation concepts. It leverages Firebase for backend services and Room (via KSP) for local data persistence.

---

## 📲 Install guide (APK)

1. **Download the APK** — open the [Releases page](https://github.com/SUJITHCHALLA12/WCD-Notification-listener/releases)
   and download `wcd.apk` from the latest build.
2. **Install it** — open the downloaded file. Android may ask you to allow
   installs from your browser/files app ("Install unknown apps"); allow it
   for that app, then install. If Android warns the app is from an unknown
   developer, choose **Install anyway** — WCD is a personal project, not a
   Play Store listing.
3. **Grant notification access (the important step)** — open WCD. If
   notification access is off, the app shows a dialog; tap **Open Settings**
   and enable **WCD** under *Notification access*. Without this, WCD cannot
   see WhatsApp notifications and the list stays empty. (The separate
   "allow notifications" permission prompt is not the same thing.)
4. **First capture check** — from another phone, send a WhatsApp message to
   this phone. It should appear in WCD's chat list within a few seconds.
   If it does not, see Troubleshooting below.
5. **Optional settings** — tap the gear icon on the home screen for the app
   ignore list (stop capturing WhatsApp or WhatsApp Business), CSV export
   of captured notifications (all time / last 7 / last 30 days, save or
   share), and the MIUI checklist below.

> **Screenshots:** coming soon — main screen, notification-access prompt,
> captured messages and PIN lock. (Owner to capture on device; tracked in
> issue #8.)

---

## 🔋 MIUI: keep capture alive

On MIUI, aggressive battery management and autostart restrictions can
silently kill the notification listener, so captures stop with no error.
After installing, check all three:

1. **Autostart ON** — Settings → Apps → WCD → Autostart → enable.
2. **Battery: No restrictions** — Settings → Apps → WCD → Battery saver →
   *No restrictions*.
3. **Lock in Recents** — open Recents, long-press the WCD card, tap the
   lock icon.

Then reboot the phone, wait a few minutes, and send yourself a WhatsApp
message to confirm capture still works after reboot and idle time. The same
checklist is in the app under Settings → "Keep capture alive (MIUI)", with
shortcuts to the relevant system settings screens.

---

## 🩹 Troubleshooting

- **No captures at all** — notification access is almost always the cause.
  Settings → *Notification access* → WCD must be ON. Toggling it off and
  back on rebinds the listener.
- **Captures stopped after a while (especially MIUI)** — do the three MIUI
  steps above. WCD asks Android to rebind when the listener disconnects,
  but OEM battery rules can still block it.
- **Permission revoked after an update/reinstall** — re-grant notification
  access (step 3 of the install guide); Android resets it when the app's
  signing key changes.
- **Only some chats missing** — check Settings → Capture: an app turned off
  there (ignore list) is not stored. Group-summary notifications
  ("N new messages") are skipped on purpose; the individual messages are
  captured separately.
- **Still stuck** — logcat tag `WCD_LOG` shows skips, dedupe, rebinds and
  cloud-sync failures.


---

## ✨ Features

- 🔐 Firebase authentication and backend integration
- 🗄️ Local data persistence using Room Database (via KSP)
- 🧭 Intuitive navigation and directory-style workflow
- ⚙️ Utility-focused interface for practical use
- 📱 Mobile-first design built on AndroidX
- 🔕 App ignore list — stop capturing WhatsApp or WhatsApp Business from Settings
- 📤 CSV export of captured notifications (save or share, with date ranges)
- 🧪 JVM unit tests for the notification parser and CSV exporter (`./gradlew :app:testDebugUnitTest`)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| Platform | Android (AndroidX) |
| Backend | Firebase (Google Services) |
| Local DB | Room (via KSP) |
| Build System | Gradle with Kotlin DSL |
| IDE | Android Studio |

---

## 📦 Dependencies & Plugins

```kotlin
// Root build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)           // Kotlin Symbol Processing (Room)
    alias(libs.plugins.google.services) // Firebase
}
```

**Repositories used:**
- Google Maven
- Maven Central
- JitPack (`https://jitpack.io`)

---

## 🚀 Getting Started

### Prerequisites

- Android Studio (latest stable)
- JDK 11 or higher
- Android SDK installed
- A Firebase project (for backend features)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/SUJITHCHALLA12/WCD-Notification-listener.git
   cd WCD-Notification-listener
   ```

2. **Open in Android Studio**
   - File → Open → select the project folder

3. **Add Firebase config**
   - Go to [Firebase Console](https://console.firebase.google.com)
   - Download `google-services.json`
   - Place it in the `/app` directory

4. **Build and run**
   ```bash
   ./gradlew assembleDebug
   ```
   Or press ▶️ Run in Android Studio.

---

## 📁 Project Structure

```
WCD/
├── app/                    # Main application module
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/       # Kotlin source files
│   │   │   ├── res/        # Layouts, drawables, strings
│   │   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml  # Version catalog
├── build.gradle.kts        # Root build file
├── settings.gradle.kts     # Project settings
└── gradle.properties       # Gradle configuration
```

---

## ⚙️ Gradle Configuration

- **JVM Heap:** `2048m` (optimized for Android builds)
- **AndroidX:** Enabled
- **Kotlin Code Style:** Official
- **Non-transitive R classes:** Enabled (faster builds)
- **Build System:** Kotlin DSL (`.kts`)

---

## 🧪 Build Commands

```bash
# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Run unit tests
./gradlew :app:testDebugUnitTest

# Clean build
./gradlew clean
```

---

## 📚 What I Learned

- Modern Android development with **Kotlin**
- **Firebase** integration in Android (Auth, Realtime DB / Firestore)
- **Room Database** setup using KSP annotation processing
- **Kotlin DSL** for Gradle build scripts
- **AndroidX** library management and version catalogs
- Activity lifecycle, navigation, and UI structuring

---

## 🙋 Author

**Sujith Challa**
- GitHub: [@SUJITHCHALLA12](https://github.com/SUJITHCHALLA12)
- Project: WCD-app

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  <i>"Learn deeply. Build consistently. Improve endlessly."</i>
</p>
