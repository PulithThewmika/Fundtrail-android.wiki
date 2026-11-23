# Testing and Quality

Quality is enforced at four levels: CI on every PR, unit tests for every use case and ViewModel, Firestore rules tests against the emulator, and manual regression on real devices.

**Sources:** [`.github/workflows/ci.yml`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/.github/workflows/ci.yml) · [`Docs/testing/`](https://github.com/PulithThewmika/Fundtrail-android/tree/main/Docs/testing) (offline, regression and rules evidence)

## Continuous integration

| | |
|---|---|
| **Workflow** | `CI`, job **Build & Test** |
| **Triggers** | Every PR into `Dev` or `main`, and every push to them |
| **Runner** | `ubuntu-latest`, JDK 21 |
| **Command** | `./gradlew assembleDebug testDebugUnitTest lintDebug` |
| **Firebase** | Writes a placeholder `google-services.json` (or decodes a secret); never talks to Firebase |
| **Concurrency** | Per ref, `cancel-in-progress`: a new push cancels the previous run |

Run the same command locally before every push. If CI fails where your machine passed, treat it as a real race (CI runners are slower) and pin it in a test; don't just re-run.

## Unit tests

- **94 test classes** in `app/src/test`, mirroring the main packages.
- **Use cases and ViewModels always get tests:** JUnit 4, `kotlinx-coroutines-test`, a `MainDispatcherRule`, and **fakes over mocks**.
- **Scenario figures are the fixtures:** 490,000 and 11,200 give 39,900; 24,000 gives 4.9% and 60.2%.
- Shared fakes live in a `sharedTest` source set used by both unit and instrumented tests, so nothing test-only ships in `main`.
- Robolectric covers code that needs Android classes (Room mappers, WorkManager).

Notable suites: `GetGoalProgressUseCaseTest`, `GetSafeToSpendUseCaseTest`, `RecurringRepositoryImplTest`, `InvoiceRepositoryImplTest`, `SyncManagerTest`, `DtoMappingTest`, `RoomMappersTest`, `AppLockViewModelTest`, `SignOutUseCaseTest`.

## Instrumented tests

Compose UI tests in `app/src/androidTest` cover critical flows such as the quick-add sheet.

## Firestore rules tests

`rules-tests/` runs `@firebase/rules-unit-testing` against the local emulator. Every valid fixture mirrors the app's real DTO `toMap()` output (explicit nulls, server timestamps), so a rule that only passes on a hand-trimmed payload is caught.

```bash
cd rules-tests && npm install && npm run test:rules
```

| # | Case | Expected |
|---|---|---|
| 1–3 | Owner reads own profile · another user · unauthenticated | allow · deny · deny |
| 4–11 | A valid create in every collection | allow |
| 12 | Unknown field on create | deny |
| 13 | Negative non-crypto expense | deny |
| 14 | Crypto realised loss | allow |
| 15 | Transfer to the same account | deny |
| 16 | Expense without a category | deny |
| 17 | Recurring `dayOfMonth` 31 | deny |
| 18 | Income estimate min > max | deny |
| 19–20 | Hard delete · soft delete | deny · allow |
| 21 | Changing `createdAt` | deny |
| 22–25 | Settle a pending invoice · settle twice · revert · soft-delete a received invoice | allow · deny · deny · allow |
| + | Weekly recurring · recurring without cadence · unknown cadence | allow · allow · deny |

## Offline verification

The airplane-mode sequence (save offline, force-stop, reopen, reconnect, sign out and back in) is documented with screenshots on [[Offline and Sync]].

## Regression plan (M4)

[`Docs/testing/regression.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/testing/regression.pdf) lists **116 test cases** for a device matrix spanning API 26 to API 37 (a Pixel emulator on API 37 and a Samsung phone on API 30 were run).

| Suite | Cases | Suite | Cases |
|---|---|---|---|
| REG-AUTH · auth and onboarding | 9 | REG-REC · recurring costs | 6 |
| REG-QA · quick add and categories | 12 | REG-INS · dashboard and insights | 11 |
| REG-TXN · history, accounts, transfers | 10 | REG-NOTIF · notifications | 4 |
| REG-INC · income | 7 | REG-WID · home-screen widget | 5 |
| REG-FX · multi-currency and crypto | 6 | REG-LOCK · app lock | 6 |
| REG-INV · projects and invoices | 5 | REG-NET · network and offline | 5 |
| REG-GOAL · savings goal | 9 | REG-INT · interrupts and config changes | 5 |
| REG-STS · safe to spend | 6 | REG-INST · install and release build | 5 |
| | | REG-A11Y · accessibility | 5 |

## Final QA (2026-11-05)

An automated end-to-end pass on an API 37 emulator found **no crashes**. Its findings were all fixed before the final build:

| Finding | Fix |
|---|---|
| App lock didn't re-prompt on a quick return | Re-authenticates every time the app comes back |
| Expenses had no FX fields | FX fields offered on expenses too |
| Goal progress counted cash flow from before the goal existed | Creation month excluded while current |
| Required-per-month counted 13 months for a 12-month goal | Months counted by days, per BR-06 |
| Onboarding was a placeholder | The three-step FR-08 flow |
| No CSV export, no delete account | Both added (FR-116, FR-117) |
| No weekly/yearly recurring | Cadence added (FR-65) |
| History had no search | Search and filters (FR-101, FR-102) |
| Stale "unsynced changes" warning on sign-out | Pending-write check given more time |

## Reporting a bug

Use the **Bug** issue template, title `[BUG] <screen>: <what goes wrong>`, labels `bug` + an `area:*` + a priority:

- **P0** crash, data loss, wrong money figure, security issue, or blocks the demo;
- **P1** feature broken with a workaround, or a wrong non-money UI state;
- **P2** cosmetic.

Fixes go on `fix/<issue>-short-name` with a test that reproduces the bug where feasible. The **reporter** closes the bug after re-testing on the same device.

## Code review

Every PR is reviewed by **CodeRabbit** and needs one approval. Reviews check the [[Architecture]] rules, the ADRs and the schema.
