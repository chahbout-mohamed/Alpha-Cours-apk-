# Alpha-Cours Student App

A separate Android application module for student and parent accounts.

- Android application ID: `ma.alphacours.student`
- Entry point: local HTML served with AndroidX WebViewAssetLoader.
- Arabic RTL and French LTR.
- Separate student and parent login roles.
- Demo preview is clearly labelled and uses fictitious data only.
- Live sign-in requires the existing `alpha-cours` Firebase project, Realtime Database creation, public Firebase Web App config, deployed reviewed security rules, custom role records and explicit UID-to-student links.

## Build

```bash
gradle --no-daemon :student-app:assembleDebug
```

APK: `student-app/build/outputs/apk/debug/student-app-debug.apk`

The existing admin app module is unchanged. This student app module is built as a separate Android package.