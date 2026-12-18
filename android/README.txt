KCET College Planner - Android app (WebView)

Build the APK
1. Install Android Studio (free): https://developer.android.com/studio
2. File > Open > select this KCETCollegePlanner folder. Let Gradle sync finish
   (first time it downloads Gradle and the Android SDK, takes a few minutes).
3. Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. Click "locate" in the popup: app/build/outputs/apk/debug/app-debug.apk
   Copy it to a phone and install (allow "Install unknown apps").

For Play Store: Build > Generate Signed App Bundle / APK, create a keystore, keep it safe.

Updating the app content
- The whole site is app/src/main/assets/index.html (data is built in).
- Replace that file with a new version, bump versionCode in app/build.gradle, rebuild.

Notes
- Works offline except the Google Fonts (falls back to system fonts) and the UPI QR code.
- UPI, WhatsApp and web links open in the phone's own apps.
