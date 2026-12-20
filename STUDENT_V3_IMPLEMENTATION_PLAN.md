# Alpha-Cours V3 — Student App Completion Plan

## Scope and design freeze
Implement the 12 user-approved student-app capabilities without changing the approved student UI: burgundy, gold and white; four approved areas (home, profile, communication/social space, chat). Keep the existing Android WebView architecture. Preserve the protected `main` branch; implement on feature branches and merge only after review and successful CI.

## Architecture decisions
- Firebase Authentication: Email/Password.
- Primary cloud database: Firebase Realtime Database (RTDB), not Cloud Firestore.
- Student photos/files: Firebase Storage with private per-user paths and Storage Rules.
- Trusted role provisioning: admin custom claims and explicit UID-to-student/parent links created only by a trusted admin environment; never from client-side JavaScript.
- Offline: local cache/queue with explicit sync state and conflict handling; do not silently treat local-only data as cloud-saved.
- Android wrapper remains WebView; do not redesign the approved UI.

## Baseline verified on 2026-12-20
- `main` contains approved student interface at `student-app/src/main/assets/index.html`.
- Commit: `d5b1fdfe02853fac08713746b5d3c1d746db4b4c`.
- GitHub Actions run #67 (`50691219373`) completed successfully; both Admin and Student debug APK artifacts were uploaded.
- Student APK artifact: `alpha-cours-student-debug-apk`.
- Current student page contains demo/local-only behavior for profile, photo, social posts and chat. Chat UI explicitly says messages are local and not delivered to other users.
- `firebase-config.js` still contains `REPLACE_...` placeholders.
- Setup guide says RTDB has not been created/published, Authentication and live sync have not been tested.
- Current RTDB rules are a draft and require Firebase Emulator Suite review. Existing chat rules are parent/admin oriented and do not yet establish the approved student-chat workflow.
- A successful Gradle build proves compilation/packaging only, not Firebase readiness or real-device functionality.

## Delivery phases

### Phase 0 — Baseline and safety
- Keep approved UI and colors unchanged.
- Inventory all localStorage/demo handlers and map each to a real data contract.
- Define role matrix: admin, student, parent; parent-child links; teacher access only if explicitly provisioned.
- Establish non-production test accounts and synthetic student records.
- Acceptance: no live student data used during development; existing build remains reproducible.

### Phase 1 — Local-first student foundation (CURRENT)
- Keep Firebase completely out of the critical path until the basic student-app stages are complete.
- Use clearly labelled synthetic/demo data only; do not enter real student records into this unauthenticated local preview.
- Complete and verify the home dashboard, timetable, student profile, photo/bio editing, lessons and homework screens.
- Persist only permitted preview preferences/profile fields locally; compress photos and handle storage errors safely.
- Keep grades and attendance read-only in the student interface; no student-side editing.
- Keep chat and social interactions visibly labelled as local/demo until authentication, moderation and server-side authorization exist.
- Acceptance: navigation works, profile/photo changes survive app restart on the same device, no false claim of cloud sync, and the Android build passes.

### Deferred phase — Firebase and real multi-device identity
- After the basic stages are approved, configure Firebase Authentication Email/Password, RTDB and private Storage.
- Add trusted role provisioning and explicit parent/student links; never assign privileged roles from client-side JavaScript.
- Test RTDB/Storage rules in Emulator Suite before using any real student records.
- Acceptance: automated positive and negative authorization tests pass, and data isolation is verified across separate test accounts.

### Phase 2 — Student core and academic data (local demo first; cloud sync deferred)
- Home and weekly timetable from RTDB.
- Profile: student may edit only approved bio/photo; academic identity fields remain admin-managed.
- Lessons, homework and exercises by level/group/subject; file paths protected.
- Grades and attendance read-only to student and linked parent; writes restricted to admin/authorized staff.
- Acceptance: data updates appear across two authenticated devices; unauthorized reads/writes are denied.

### Phase 3 — Social, chat and notifications (local preview only; real messaging deferred)
- Admin-reviewed posts and announcements; safe comments/reactions and report flow.
- Chat conversations with explicit participant membership, moderation/reporting, rate limits and safe content controls. Student messaging must not be enabled until rules and moderation are tested.
- Notifications for timetable changes, new assignments, announcements and approved messages; permission-aware and privacy-conscious.
- Acceptance: message isolation, blocked/unlinked account denial, moderation and notification tests pass.

### Phase 4 — Offline and engagement
- Cache timetable and downloaded lessons for offline reading.
- Queue permitted student actions (e.g. profile bio update or assignment submission) with visible pending/synced/failed state.
- Resolve conflicts safely; never queue privileged grade/attendance writes.
- Interactive quizzes with server-defined questions, validated attempts and non-sensitive motivational points/badges.
- Acceptance: airplane-mode tests, reconnect/sync tests, duplicate-submit tests and score validation pass.

### Phase 5 — Parent account and central linking (deferred until Firebase)
- Separate parent login, explicit admin-approved link to one or more students.
- Parent view is limited to linked child's approved schedule, homework, grades/attendance and announcements.
- Student account remains separate; parent cannot impersonate student or edit student academic records.
- Acceptance: cross-family isolation tests pass.

### Phase 6 — Release verification
- Automated: JS lint/syntax, Android Gradle build, RTDB/Storage emulator rules tests, unit/integration tests.
- Manual device tests: install/update, first login, logout, password reset, RTL layout, safe-area/navigation, photo upload, timetable, homework, grades, attendance, social feed, chat, notifications, offline mode, parent linking.
- Inspect APK contents/config for placeholders and secrets; verify artifact SHA-256 and package/version.
- Release only when all critical tests pass; report any device-only checks still awaiting user confirmation.

## Acceptance matrix for the 12 approved features
1. Home and timetable — cloud-backed, refreshed, cached for offline.
2. Profile/photo/bio — self-service only for approved fields; private Storage object.
3. Lessons/homework/exercises — scoped to student's level/group.
4. Grades/attendance — visible to student/linked parent; admin-managed writes.
5. Social posts — moderated, reportable, audience-scoped.
6. Chat — authenticated participants only, moderated and tested.
7. Notifications — real events, user permission and preference handling.
8. Parent linked account — separate identity and explicit relationship.
9. Firebase sync — tested with real Firebase project after emulator pass.
10. Offline mode — visible cache/sync status and safe conflict handling.
11. Interactive quizzes/reward points — validated scoring; no public ranking of minors by default.
12. Full test and APK — CI success plus real-device functional/security verification.

## Current blockers / required project-owner actions
- Firebase setup is intentionally deferred by the project owner until the basic student-app stages are complete.
- Continue using synthetic/demo data only. Do not use real student records in the local preview.
- Before Firebase activation, provision student/parent test accounts and pass Firebase Emulator Suite authorization tests.

## Change control
All implementation changes go to feature branches. No direct edits to protected `main`; create PRs with test evidence and preserve the approved student design.
