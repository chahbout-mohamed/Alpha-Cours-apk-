# Alpha-Cours — Firebase cloud migration

This branch introduces the first cloud-integration scaffold. The current Android
WebView wrapper and local admin page remain available. The parent portal is a
separate online interface and requires a Firebase project before it can access
real accounts or data.

## Target architecture

- Firebase Authentication: email/password parent sign-in.
- Firebase Realtime Database: shared student, attendance, payment and result records.
- Realtime Database Security Rules: parents can read only students explicitly linked to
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
  active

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
4. Create the Firebase Realtime Database database.
5. Publish `database.rules.json` from the Realtime Database Rules tab.
6. Add `appassets.androidplatform.net` to Firebase Authentication's authorized
   domains if the portal is accessed inside the Android WebView.
7. Create parent accounts through a trusted admin process and link each UID
   to the correct student record's `parentUids`.
8. Assign the admin custom claim only from a trusted server/Admin SDK process.

Firebase web configuration is client-visible and is not a secret. Service
account keys, private keys and Admin SDK credentials must never be committed
to this repository or embedded in the APK.

## Migration sequence

1. Provision Firebase and validate Authentication + Realtime Database rules in the
   Firebase Emulator Suite.
2. Add a trusted admin backend (for example Cloud Functions) to provision
   accounts, link parents, and write student records.
3. Migrate existing local records only after reviewing and cleaning them.
   Do not automatically upload localStorage because it may contain test data
   or records without verified parent identity.
4. Replace admin local-only writes with authenticated cloud operations.
5. Enable parent read-only access and verify cross-account isolation.
6. Add audit logs, backups, retention rules and operational monitoring.
7. Release only after security and device testing.

## Current limitations

- This scaffold does not create a Firebase project or configure billing.
- No live cloud sync is active until valid Firebase client configuration,
  Authentication and Firestore are provisioned.
- The existing admin interface still stores its records locally. It is not yet
  connected to Firestore.
- Parent accounts and UID-to-student links must be created by an authorized
  administrator; the parent portal cannot link itself to a student.
- Security rules should be tested with the Firebase Emulator Suite before
  entering real student or family data.


## V3 database decision — Realtime Database

Alpha-Cours V3 uses Firebase Realtime Database for live chat instead of
Cloud Firestore. Keep Firebase Authentication (Email/Password) in the same
Firebase project. The old `firestore.rules` file is legacy documentation
only and must NOT be deployed for this architecture.

### Client configuration
Add the Realtime Database URL shown in Firebase Console to
`app/src/main/assets/firebase-config.js` as `databaseURL`. Keep the other
Firebase web configuration values from the same Firebase Web App. These
values are public client configuration; never commit service-account JSON.

### Realtime Database paths
- `users/{uid}`: user profile.
- `students/{studentId}`: fullName, level, parentUids (UID-to-true map).
- `conversations/{conversationId}`: studentId, studentName, level,
  parentUid, participantIds (UID-to-true map), lastMessage, updatedAt.
- `conversations/{conversationId}/messages/{messageId}`: senderUid, text,
  createdAt (server timestamp in milliseconds).

### Security and account provisioning
Publish `database.rules.json` to Realtime Database Rules. Admin permissions
require a trusted Firebase Admin SDK process to assign the custom claim
`admin: true`; never set this claim in client code. Each student's
`parentUids` must map only verified parent Firebase UIDs to true. The
admin client creates a conversation only for a parent UID already linked
to that student's record. Parents query only conversations where
`parentUid` equals their authenticated UID.

### Current scope and prerequisites
The integrated `chat.html` page supports text messaging only. The admin
student selector reads cloud records at `students`; existing browser
localStorage records are not automatically migrated. Provision the RTDB,
paste the real web configuration and database URL, enable Email/Password,
publish database rules, create/link parent accounts, and assign the admin
custom claim before testing real conversations. File attachments, push
notifications, read receipts, and cloud migration of admin student CRUD
remain future work. Test rules with the Firebase Emulator Suite before
using real student data.
