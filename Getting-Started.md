# Getting Started

This page takes you from a fresh clone to a running debug build. For signing a release APK, see [[Build and Release]].

## Requirements

| Tool | Version |
|---|---|
| JDK | 21 (or the JDK bundled with the latest Android Studio) |
| Android SDK | Compile and target SDK 37, min SDK 26 |
| Android Studio | Latest stable |
| Node.js | Only for the Firestore rules tests (`rules-tests/`) |
| Firebase CLI | Only for deploying rules and running the emulator |

All library versions live in one place: [`gradle/libs.versions.toml`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/gradle/libs.versions.toml). Firebase libraries come through the Firebase BOM.

## 1. Clone

```bash
git clone https://github.com/PulithThewmika/Fundtrail-android.git
cd Fundtrail-android
```

`main` holds released code. Day-to-day work happens on `Dev` (see [[Development Workflow]]).

## 2. Add `google-services.json`

The app talks to the Firebase project **FundTrail** (ID `fundtrail-5632e`). Its config file is **not committed**.

1. Ask the project owner for access. Teammates get the **Firebase Viewer** role, which is enough to download the file but can't change anything.
2. Firebase console → Project settings → General → Your apps → *FundTrail Android* (`com.fundtrail`) → download `google-services.json`.
3. Put it at `app/google-services.json`, next to `app/build.gradle.kts`.

> **Why isn't it committed?** It ties a build to our Firebase project. Keeping it out of a public repo stops other people's builds pointing at our project. Data is protected by the Firestore rules, not by hiding this file.

Without the file the project still builds (CI writes a placeholder), but sign-in and sync need the real one.

## 3. Google sign-in (optional)

"Continue with Google" needs three things in Firebase:

1. **Owner:** Authentication → Sign-in method → enable **Google**.
2. **You:** add the SHA-1 of your debug keystore to the *FundTrail Android* app. Get it with:
   ```bash
   ./gradlew signingReport
   ```
   Use the `debug` variant's `SHA1`.
3. **Owner:** re-download `google-services.json`. It now contains the web OAuth client the app uses as `default_web_client_id`.

Without step 3 the Google button explains that it isn't set up yet, and email sign-in keeps working. On an emulator, use a **Google Play** system image with a Google account signed in.

## 4. Build and test

Run the same three tasks CI runs:

```bash
./gradlew assembleDebug testDebugUnitTest lintDebug
```

A local pass is the first gate before every push. Then install the debug APK from Android Studio or with:

```bash
./gradlew installDebug
```

## 5. Try it with demo data

Debug builds have **More → Demo data (debug only)**, which seeds a realistic month for the persona Kavindu: salary, AdSense in USD, freelance invoices, recurring rent, and a MacBook goal. Release builds strip this control.

## 6. Firestore rules tests (optional)

The rules suite runs against the local Firestore emulator and needs no Firebase login:

```bash
cd rules-tests
npm install
npm run test:rules
```

See [[Testing and Quality]] for what it covers.

## Project layout

```
Fundtrail-android/
├── app/                      Android app module
│   ├── src/main/java/com/fundtrail/
│   │   ├── ui/               Compose screens + ViewModels, one package per feature
│   │   ├── domain/           Pure Kotlin models, repository interfaces, use cases
│   │   ├── data/             Room, Firestore, repository implementations, sync
│   │   └── di/               Hilt modules
│   ├── src/test/             Unit tests (mirror the main packages)
│   ├── src/androidTest/      Instrumented Compose UI tests
│   └── schemas/              Exported Room schemas (versions 3–6)
├── Docs/                     SRS, architecture, schema, ADRs, designs, wireframes, test evidence
├── rules-tests/              Firestore security-rules tests (Node + emulator)
├── firestore.rules           Security rules (source of truth, deploy from here)
├── firestore.indexes.json    Index config
├── firebase.json             Firebase CLI config
└── .github/                  CI workflow, PR and issue templates
```

## Next steps

- New to the code? Read [[Architecture]] first, then [[Data Model]].
- Making a change? Follow [[Development Workflow]].
