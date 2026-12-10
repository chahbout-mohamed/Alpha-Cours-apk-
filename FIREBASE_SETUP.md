# Alpha-Cours V3 — Firebase setup

This guide is for the `develop/android-webview-local` branch. The protected
`main` branch is not part of this workflow.

## Approved architecture

- Android app: existing HTML/CSS/JavaScript pages served by AndroidX
  WebViewAssetLoader.
- Authentication: Firebase Authentication, Email/Password.
- Primary database: Firebase Realtime Database (JSON tree and realtime sync).
- Student photos: Firebase Storage; store only the Storage object path in RTDB.
- Authorization: Realtime Database Security Rules plus trusted admin custom
  claims. Never rely on hidden buttons or client-side role values.

Cloud Firestore is not used by the V3 implementation. The old
`firestore.rules` file is legacy and must not be deployed.

## 1. Create the Firebase database

1. Open the existing `alpha-cours` Firebase project.
2. Open Build > Realtime Database > Create Database.
3. Choose the database region carefully; its location cannot be changed later.
4. Choose Locked mode.
5. After creation, copy the database URL shown in the console.
6. Open Authentication > Sign-in method and enable Email/Password.
7. Register a Firebase Web App in Project settings if one does not already
   exist. Use its web configuration values in the app.

Do not switch to Test mode and do not enter real student information until
the rules have been reviewed and tested.

## 2. Client configuration

Update `app/src/main/assets/firebase-config.js` using the Web App config
from the same Firebase project. Set the exact `databaseURL` displayed by
Realtime Database; the URL format varies by database region.

The Firebase web config is public client configuration. It is not an admin
credential. Never add a service-account JSON file, private key, Admin SDK
credential, or password to this repository or APK.

## 3. Realtime Database structure

The V3 rules file, `database.rules.json`, defines these paths:

- `roles/{uid}`: role metadata maintained by a trusted admin process.
- `userAccess/{uid}/students/{studentId}`: explicit UID-to-student access
  map, maintained by a trusted admin process.
- `users/{uid}`: basic user profile.
- `studentProfiles/{studentId}`: student name, level, group, bio and photo
  storage path.
- `privateStudentInfo/{studentId}`: parent phone/email and address fields.
- `attendance/{studentId}/{recordId}`: attendance records.
- `payments/{studentId}/{paymentId}`: payment records.
- `homework/{studentId}/{itemId}`: homework records.
- `conversations/{conversationId}`: parent/admin chat metadata and messages.

The existing chat page currently reads the legacy `students/{studentId}`
path to select students and resolve parent links. That path remains in the
rules for compatibility during migration. Before live chat is enabled,
either populate that compatibility path from trusted admin tooling or update
the chat page and its rules together to use `studentProfiles` and
`userAccess`. Do not create inconsistent duplicate records manually.

## 4. Security model

- Admin access is granted by the Firebase custom claim `admin: true`.
- Custom claims must be assigned only by a trusted Firebase Admin SDK
  environment (for example, a protected Cloud Function or secure admin
  workstation). Never assign admin privileges from browser JavaScript.
- Each student account and parent account must be explicitly linked by
  `userAccess/{uid}/students/{studentId}: true`.
- Parent access to private contact/address data is limited to linked students.
- Student self-service edits are limited by the rules to the student's bio
  and photo path. Academic level, group, parent contact details and address
  remain admin-managed.
- The `roles` and `userAccess` records are not client-writable.
- The root database rules deny access by default.

The current rules are a starting implementation and must be tested in the
Firebase Emulator Suite before publishing. Pay special attention to list
queries, parent-child isolation, custom claims, chat writes, and validation.
Do not publish untested rules or use real student/family data during tests.

## 5. WebView authentication

The app loads local assets through
`https://appassets.androidplatform.net`. If Firebase Authentication
requires an authorized domain for the WebView origin, add
`appassets.androidplatform.net` under Authentication > Settings >
Authorized domains. Keep external SDK requests on HTTPS.

## 6. Student photos

Enable Firebase Storage only when ready to implement photo upload. Store
photos under a per-student path such as
`students/{studentId}/profile/{filename}`, apply Storage Security Rules
using the same verified UID-to-student relationship, and store the object
path in `studentProfiles/{studentId}/photoPath`. Do not make student photos
public by default.

## 7. Migration and release sequence

1. Create the Realtime Database and enable Email/Password Authentication.
2. Add the real Web App config and database URL to the local config file.
3. Test the database rules in the Firebase Emulator Suite.
4. Set up a trusted admin provisioning process for custom claims and
   parent/student links.
5. Connect the admin student form to authenticated RTDB operations.
6. Add Storage upload and profile-photo display.
7. Add reviewed Excel import with duplicate detection and validation.
8. Migrate local-only records only after verifying their accuracy and the
   correct parent/student identities. Never automatically upload unknown
   localStorage records.
9. Test admin, student and parent accounts on Web and Android WebView.
10. Build and inspect the APK; release only after security and functional
    tests pass.

## Current implementation status

- Realtime Database rules and this setup guide are prepared on
  `develop/android-webview-local`.
- The Firebase client config still contains placeholders because the
  database has not yet been created and its actual URL/config are not known.
- The existing student list still uses device-local `localStorage`; it is
  not yet cloud-synchronized.
- The existing chat page has an initial RTDB integration scaffold, but it
  cannot operate until valid config, database rules, admin claim, and verified
  parent/student links are provisioned.
- No database has been created, no rules have been published, and no APK
  build or live Firebase test has been performed by this change.
