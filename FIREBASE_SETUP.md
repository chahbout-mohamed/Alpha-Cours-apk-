# Alpha-Cours — Firebase cloud migration

This branch introduces the first cloud-integration scaffold. The current Android
WebView wrapper and local admin page remain available. The parent portal is a
separate online interface and requires a Firebase project before it can access
real accounts or data.

## Target architecture

- Firebase Authentication: email/password parent sign-in.
- Cloud Firestore: shared student, attendance, payment and result records.
- Firestore Security Rules: parents can read only students explicitly linked to
  their Firebase UID; only trusted admin accounts can write records.
- Admin role: Firebase custom claim `admin: true`, assigned only by a trusted
  Admin SDK environment. Never assign this claim from browser code.
- Android app: continues to serve local assets using AndroidX WebViewAssetLoader.

## Firestore data model

```
users/{uid}
  displayName
  role                 // informational only; authorization uses custom claims

students/{studentId}
  fullName
  level
  groupId
  parentUids: [uid, ...]

students/{studentId}/attendance/{recordId}
  date
  status               // present | absent | late
  note

students/{studentId}/payments/{paymentId}
  month                // YYYY-MM
  amount
  currency             // MAD
  status               // paid | pending
  paidAt

students/{studentId}/results/{resultId}
  subject
  assessment
  score
  maxScore
  date
```

Each parent-child relationship is an explicit UID link in `parentUids`.
Do not use a phone number alone as authorization.

## Firebase project setup

1. Create a Firebase project in the Firebase Console.
2. Register a Web app and copy its client configuration into
   `app/src/main/assets/firebase-config.js`.
3. Enable Authentication > Email/Password.
4. Create the Cloud Firestore database.
5. Publish the repository's `firestore.rules` rules.
6. Add `appassets.androidplatform.net` to Firebase Authentication's authorized
   domains if the portal is accessed inside the Android WebView.
7. Create parent accounts through a trusted admin process and link each UID
   to the correct student record's `parentUids`.
8. Assign the admin custom claim only from a trusted server/Admin SDK process.

## Verified repository-specific details

The current Android wrapper serves local assets at
`https://appassets.androidplatform.net/assets/` through AndroidX
WebViewAssetLoader. The parent portal already imports Firebase JavaScript SDK
modules from Google's CDN and imports the local `firebase-config.js` module.
That config file currently contains placeholders, so Firebase is not connected.

The parent portal has an initial email/password sign-in and read-only Firestore
queries. The admin page still uses localStorage for its password and records;
it is not yet connected to Firebase. Do not treat its local password as secure
authentication or expose real student records through it.

The current Android Gradle applicationId is `ma.alphacours.app`; the debug
build adds the suffix `.debug`. The uploaded Android
`google-services.json` identifies package `Alpha.cours`, which does not match
either current application ID. Do not copy that file into this Android project.
For the current WebView-based JavaScript integration, the Web app configuration
is the required client configuration; the Android JSON is not used by the
existing WebView JavaScript SDK. If native Firebase Android SDK integration is
added later, register Android app entries matching the exact application IDs.

## Firebase client configuration

Copy the configuration generated for the registered **Web app** from Firebase
Console into `app/src/main/assets/firebase-config.js`. The Web config is public
client configuration, not a secret. Do not place service-account JSON, private
keys or Admin SDK credentials in this file or in the APK.

The Web app config must contain the real values for `apiKey`, `authDomain`,
`projectId`, `storageBucket`, `messagingSenderId` and `appId`. Do not
reuse the Android app ID as the Web app ID.

## Migration sequence

1. Provision Firebase and validate Authentication + Firestore rules in the
   Firebase Emulator Suite.
2. Confirm the Web app configuration and test the parent sign-in flow in the
   WebView origin.
3. Add a trusted admin backend (for example Cloud Functions) to provision
   accounts, link parents, and write student records.
4. Migrate existing local records only after reviewing and cleaning them.
   Do not automatically upload localStorage because it may contain test data
   or records without verified parent identity.
5. Replace admin local-only writes with authenticated cloud operations.
6. Enable parent read-only access and verify cross-account isolation.
7. Add audit logs, backups, retention rules and operational monitoring.
8. Release only after security and device testing.

## Current limitations

- This scaffold does not create a Firebase project or configure billing.
- No live cloud sync is active until valid Web client configuration,
  Authentication and Firestore are provisioned.
- The existing admin interface still stores its records locally. It is not yet
  connected to Firestore.
- Parent accounts and UID-to-student links must be created by an authorized
  administrator; the parent portal cannot link itself to a student.
- Security rules should be tested with the Firebase Emulator Suite before
  entering real student or family data.
