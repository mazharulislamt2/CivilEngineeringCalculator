# Civil Engineering Calculator — Android project

Offline Android WebView wrapper for the Civil Engineering Calculator HTML.

## Build APK with Android Studio
1. Install Android Studio (latest stable) and Android SDK Platform 35.
2. Open this `CivilEngineeringCalculator` folder as an existing project.
3. Allow Gradle sync/downloads to finish (JDK 17 recommended).
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be generated at `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfer that APK to your Android phone and install it. If prompted, allow installing apps from that file manager/browser.

Package: `com.aliftheme.civilcalculator`
Minimum Android: 6.0 (API 23)
Version: 1.0

The calculator HTML is bundled under `app/src/main/assets/index.html`, so calculations work offline. This is an estimation utility; verify engineering design and code-dependent values with a qualified engineer.
