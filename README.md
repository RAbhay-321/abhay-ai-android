# Abhay AI — Native Android APK Project (Connected to `abhay-ai.vercel.app`)

This native Android (Kotlin) project wraps your live **Abhay AI** web app (`https://abhay-ai.vercel.app`) so every web update automatically reflects inside the APK, while adding native Android features:
- **Background `"Hello Bro"` Foreground Service** (`WakeWordService.kt`) — keeps listening even when the app is minimized.
- **Default Digital Assistant Support** — set Abhay AI as your phone's default assistant (`Settings → Apps → Default apps → Digital assistant app`) to launch over any screen or lock screen.
- **Direct Native Phone Call & Microphone/Camera Bridge** (`AbhayNativeBridge`).
- **Vibrant Abhay A.I. App Icon** pre-installed across all mipmap densities.

## Option A: Build APK for FREE on Phone/PC using GitHub (No Android Studio Needed!)
1. Create a new GitHub repository (e.g. `Abhay-AI-Android`).
2. Upload all files from this zip (including `.github/workflows/build-apk.yml`) and Commit to `main`.
3. Open the **Actions** tab on GitHub → click **Build Abhay AI Android APK** → wait ~2 minutes.
4. Download **Abhay-AI-APK** from the Artifacts section, unzip it, and install the `.apk` on your Android phone!

## Option B: Build in Android Studio (PC)
1. Open this folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
