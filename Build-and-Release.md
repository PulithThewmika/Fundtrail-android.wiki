# Build and Release

How to produce a signed release APK and deploy the Firebase backend. For a debug build, see [[Getting Started]].

## Versions

| | |
|---|---|
| Application ID | `com.fundtrail` |
| Version name | `1.0.0` (`appVersionName` in `gradle/libs.versions.toml`) |
| Min / target / compile SDK | 26 / 37 / 37 |
| Minification | Off (see below) |

## Release signing

The release APK is signed with a key only the project lead holds. Keystores and `keystore.properties` are gitignored and never committed.

1. **Create the keystore once, outside the repo**, and back it up. Losing it means a new key and new Firebase fingerprints.

   ```bash
   keytool -genkeypair -v -keystore fundtrail-release.jks -alias fundtrail -keyalg RSA -keysize 2048 -validity 10000
   ```

2. **Add `keystore.properties`** to the repo root:

   ```properties
   storeFile=C:/path/outside/the/repo/fundtrail-release.jks
   storePassword=...
   keyAlias=fundtrail
   keyPassword=...
   ```

3. **Build and verify:**

   ```bash
   ./gradlew assembleRelease
   apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
   ```

   The certificate must be the release one, and `aapt2 dump badging` should show `versionName='1.0.0'`.

Without `keystore.properties` (CI, a fresh clone) the same command builds an **unsigned** APK, so nothing breaks.

### Register the release fingerprints

Google sign-in fails on the release APK until its fingerprints are registered:

1. `keytool -list -v -keystore <your .jks>` (or `./gradlew signingReport` with the properties file present).
2. Add the **SHA-1 and SHA-256** under Project settings → *FundTrail Android*.
3. Re-download `google-services.json` on the machine that builds the release.

### Why minification is off

`isMinifyEnabled = false` on purpose. R8 can strip or rename the reflection-based Firestore DTOs and Hilt entry points in ways that only fail at runtime, and a shrunk build was never regression-tested. Turning it on is future work.

### Debug-only controls

*Demo data (debug only)* and other developer tools are stripped from release builds.

## Firebase deploy

| | |
|---|---|
| Project | `FundTrail` (`fundtrail-5632e`), Spark plan |
| Services | Authentication (email/password, Google) and Cloud Firestore |
| Who deploys | The project owner only. Teammates have the Viewer role. |

Deploy from an up-to-date `Dev` after the PR that changes rules or indexes merges:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only firestore
```

`.firebaserc` sets the default project, so no `--project` flag is needed. Use `--only firestore:rules` when only the rules changed.

## Android App Links

`public/.well-known/assetlinks.json` lets password-reset links open directly in the app.

## Releasing a milestone

1. Make sure every issue in the milestone is Done and CI is green on `Dev`.
2. Open a PR `Dev → main` titled `[M<n>] <Milestone name>`.
3. Merge after CI passes and it's approved.
4. Tag the merge commit and publish a GitHub release with the notes and the APK.
5. Close the milestone.

## Releases

| Tag | Milestone | Date |
|---|---|---|
| [`v1.0.0-m1`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v1.0.0-m1) | M1 – Design & Foundation | 2026-10-11 |
| [`v0.2.0-m2`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v0.2.0-m2) | M2 – Core flows | 2026-10-19 |
| [`v0.3.0-m3`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v0.3.0-m3) | M3 – Full features | 2026-11-03 |
| [`v1.0.0`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v1.0.0) | M4 – Harden & Ship | 2026-11-05 |
