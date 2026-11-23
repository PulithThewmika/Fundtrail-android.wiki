# Security

Kavindu's whole financial picture sits on his phone and in the cloud. FundTrail protects it on the server with owner-only, field-validated Firestore rules, and on the device with an optional app lock. Neither adds friction to daily use.

**Sources:** [`Docs/design/security.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/security.pdf) · [`Docs/design/rules-indexes.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/rules-indexes.pdf) · [`firestore.rules`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/firestore.rules)

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_app_lock.png" width="200" alt="App lock">

## Authentication

- Firebase Authentication with **email/password** and **Google sign-in** (Credential Manager).
- **Forgot password** sends a reset email; the reset link opens in the app.
- Users stay signed in across restarts.

## Server: Firestore rules

- **Owner-only.** Every read and write under `users/{uid}` requires `request.auth.uid == uid`. No shared data, no collection-group reads.
- **Every collection is validated field by field:**
  - `hasOnly([...])` rejects unknown fields;
  - required fields are type-checked (`reqStr`, `reqInt`, `reqBool`, `reqTs`); optionals may be absent or null;
  - enums are checked against their allowed names.
- **Business invariants on the server:** money is a positive integer (crypto income may be negative); an expense needs a category and spend kind; a transfer needs a different destination and must be `ACTUAL`; currencies are LKR, USD or USDT; a recurring day is 1–28; a recurring cadence is weekly, monthly or yearly.
- **Write-once fields:** `createdAt` and a goal's `startedAt` never change. This also stops a second device re-creating a document under an existing ID.
- **Invoices:** a pending invoice can be settled once; a received invoice can't be settled again or reverted.
- **No hard deletes.** `allow delete: if false`; deleting is a soft delete.

| Attempt | Result |
|---|---|
| Another user's uid in the path | Denied |
| An unknown or misspelled field | Denied |
| A string or float where an integer belongs | Denied |
| A negative expense | Denied |
| A transfer to the same account | Denied |
| Rewriting `createdAt` | Denied |
| A hard delete | Denied |
| A malformed write made offline | Accepted locally, rejected on sync; the cache rolls back and Room corrects itself |

The rules are tested against the emulator; see [[Testing and Quality]].

## Device: app lock

- **Optional and off by default.** More → Security → *App lock*. The setting lives in Preferences DataStore on the device only: a lock on one phone shouldn't follow the account to another.
- **The phone's own authentication.** `BiometricPrompt` with `BIOMETRIC_WEAK or DEVICE_CREDENTIAL`: fingerprint or face, with the PIN, pattern or password as a fallback. Works on API 26+ even with no biometric enrolled.
- **When it locks:** on a cold start and **every time the app comes back from the background**.
- **What locked means:** an opaque, touch-swallowing cover over the app. The back stack survives underneath, but it is removed from the accessibility tree, so TalkBack only announces the lock screen.
- **Screenshots and recents:** while the lock is on, the window has `FLAG_SECURE`. Screenshots and screen recording are blocked and the recents preview is blank.
- **The home-screen widget** shows "FundTrail is locked · Tap to open" instead of money figures.
- **Sign-out** turns the lock off for the next account.

| Case | Behaviour |
|---|---|
| No screen lock set on the phone | The toggle stays off with an explanation; you can't lock yourself out |
| No fingerprint enrolled | Falls back to the PIN, pattern or password |
| Prompt cancelled | Stays locked; *Unlock* reopens the prompt |
| Rotation | No extra lock; state is kept |

## What the app doesn't do

- **No biometric data is stored or sent.** The prompt is the system's; the app only learns "succeeded" or "cancelled".
- **Room is not encrypted by the app.** It is protected by the Android sandbox and the phone's file-based encryption. SQLCipher with a Keystore key is documented as future work.
- **No financial values in logs or analytics** (NFR-12). No ads and no third-party sharing (NFR-13).

## Your data

- **Sign-out** clears Firestore's local cache and Room, so no previous user's data stays on the device.
- **CSV export** of every record (FR-116).
- **Delete account** removes the account and all its data, after a plain-language confirmation (FR-117).

## Secrets

`google-services.json`, `local.properties`, keystores and `keystore.properties` are gitignored. No service-account keys are committed (NFR-11).
