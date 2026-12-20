# Alpha-Cours Android

Initial Android wrapper for the existing Alpha-Cours website.

## Architecture
- Kotlin Android Activity hosting the existing site in Android WebView.
- Local HTML is served through AndroidX WebViewAssetLoader.
- JavaScript and DOM storage are enabled for the current registration form and local browser storage.
- External links (including WhatsApp and telephone links) are handed to Android.
- The original root `index.html` is kept unchanged; the app uses a copy at `app/src/main/assets/index.html`.

## Build a debug APK
Requirements: JDK 17, Android SDK with API 36, and Gradle 8.13.

```bash
gradle --no-daemon assembleDebug
```

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

A GitHub Actions workflow is included at `.github/workflows/android-debug.yml`. Run it from the Actions tab or push a commit to this development branch, then download the workflow artifact.

## Data handling
The first version uses WebView DOM storage (localStorage) on this device. It does not yet provide cloud synchronization or a shared multi-device database. Any Google Sheets integration in the original page remains a separate optional web integration and is not treated as verified by the Android app.

## Important
This is an initial debug build setup, not a signed production release. Review the app behavior, package ID, privacy requirements, and signing configuration before publishing.
