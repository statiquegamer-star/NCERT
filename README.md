# NCERT LineSense — Android APK Project

This project packages the offline-ready **NCERT LineSense** mobile app (`app/src/main/assets/www/index.html`) into a native Android WebView APK.

## Option 1: Build APK in the Cloud (No Android Studio Needed)
1. Create a free GitHub repository and upload the contents of this folder.
2. Open the **Actions** tab → select **Build Android APK** → click **Run workflow**.
3. Once complete (~2 minutes), download **NCERT-LineSense-APK** (`app-debug.apk`) and install it on your Android phone.

## Option 2: Build APK Locally with Android Studio
1. Extract this ZIP and open the folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the compiled APK at `app/build/outputs/apk/debug/app-debug.apk`.
