# Architecture

FundTrail follows **strict MVVM with a pure-Kotlin domain layer**, Hilt for dependency injection, and Room mirroring Firestore for offline support. PR review checks every change against the rules on this page.

**Sources:** [`Docs/Architecture.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/Architecture.pdf) · [[Architecture Decision Records]] (ADR-0001, ADR-0004)

## The big picture

![FundTrail MVVM architecture](https://github.com/user-attachments/assets/fcf261ac-ab01-406b-afc3-a68074a85135)

Data flows **up** as `Flow`; commands flow **down** as `suspend` calls. Room is the read source, so screens work offline. Writes go to Firestore, whose snapshot listener syncs changes back into Room.

### Write and sync path

![Write and sync path](https://github.com/user-attachments/assets/88884e8a-e5d8-4ad1-9f14-06d5b9158861)

Details are on [[Offline and Sync]].

## Packages

![Package structure and dependency direction](https://github.com/user-attachments/assets/212f4a2f-3e78-48b0-bd17-f78296e1da62)

```
com.fundtrail
├── ui                  Screens (Composables) and ViewModels, grouped by feature
│   ├── navigation      NavHost, typed routes
│   ├── theme           Material 3 theme, Inter type, shapes, motion
│   ├── common          UiState, MoneyFormatter, DateFormatter, shared components
│   └── <feature>       splash, welcome, auth, onboarding, dashboard, quickadd, history, income,
│                       goal, insights, recurring, accounts, categories, reminders, lock, more
│
├── domain              Pure Kotlin: no Android, Firebase or Room imports
│   ├── model           Money, Account, Category, Transaction, Invoice, RecurringTemplate, Goal, …
│   ├── repository      Repository interfaces (incl. AuthRepository)
│   └── usecase         One class per business action, grouped by feature
│
├── data                Implementations of the domain interfaces
│   ├── local           Room database, DAOs, entities
│   ├── remote          Firestore access and DTOs
│   ├── repository      *RepositoryImpl classes and mappers
│   └── sync            Firestore listeners that update Room
│
└── di                  Hilt modules; the only package that knows both sides
```

**Dependency direction:** `ui → domain ← data`. `ui` never imports `data`.

## Core domain models

| Model | What it carries |
|---|---|
| `Money` | LKR amount in minor units (`Long`), the stored truth, plus the optional original currency, amount and rate (display only) |
| `Account` | Bank, cash, savings, crypto exchange or other, with an opening balance |
| `Category` | Name and default committed or discretionary type; each expense keeps its own copy |
| `Expense` / `Income` | Money, date, account, status `EXPECTED` or `ACTUAL`; expenses have a category, income has a source |
| `Transfer` | Movement between the user's own accounts, never income or expense |
| `Invoice` | Freelance project and milestone, pending or received; overdue is derived |
| `RecurringTemplate` | Rent, gym, subscriptions; a stored next-due cursor and a cadence |
| `Goal` | Target, deadline and baseline saved amount; progress is computed (ADR-0006) |

Field-level definitions are on [[Data Model]].

## The rules

### 1. No logic in Composables

- Each screen splits into `XRoute` and `XScreen`. `XRoute` gets the ViewModel with `hiltViewModel()` and collects state; `XScreen` is stateless and previewable.
- ViewModels only map domain results to UI state and check input format. Any rule about money, goals, transfers or currency lives in a **use case**.

### 2. ViewModels expose `StateFlow` only

- One public `StateFlow` of screen state per ViewModel; every `MutableStateFlow` is private.
- No `LiveData`, `Channel`, `SharedFlow` or exposed Compose `MutableState`.
- One-off outcomes ("saved", a snackbar) are state fields the UI acknowledges through a callback.
- ViewModels call use cases only, never repositories.

### 3. Structured concurrency

- ViewModels launch only in `viewModelScope`. No `GlobalScope`, no `runBlocking`.
- Long-lived data work (sync listeners) runs in the Hilt-provided `@ApplicationScope` scope.

### 4. Layer rules

- Use cases are named `VerbNounUseCase` with one `operator fun invoke`. Reads return `Flow` (`Observe*` passes through, `Get*` derives); writes are `suspend`.
- Repository interfaces return domain models only. Room entities and Firestore DTOs never leave `data`.
- `AuthRepository` exposes `currentUserId: Flow<String?>`; nobody passes a user id around.
- Repository writes don't wait for the server: Firestore's local cache applies them at once, even offline.

### 5. Domain rules every use case respects

- The stored LKR amount is the truth; the original currency and rate are display only.
- Transfers are excluded from income and expense totals.
- Only `ACTUAL` entries count toward summaries and saving.
- Marking an invoice received writes the invoice update and the income entry in one batch.

## UI state

Load-and-display screens share one state type and one helper, so every screen behaves the same online, offline and on first launch:

```kotlin
sealed interface UiState<out T> {
    data object Loading : UiState<Nothing>
    data object Empty : UiState<Nothing>
    data class Error(@StringRes val message: Int) : UiState<Nothing>
    data class Success<T>(val data: T) : UiState<T>
}
```

## A screen end to end (simplified)

```kotlin
@HiltViewModel
class DashboardViewModel @Inject constructor(
    observeMonthSummary: ObserveMonthSummaryUseCase,
    observeGoalProgress: ObserveGoalProgressUseCase,
    observeSyncStatus: ObserveSyncStatusUseCase,
) : ViewModel() {
    val uiState: StateFlow<UiState<DashboardContent>> =
        combine(observeMonthSummary(), observeGoalProgress(), observeSyncStatus()) { summary, goal, sync ->
            uiStateOf(hasData = !summary.hasNoEntries || goal != null, sync) { DashboardContent(summary, goal) }
        }
            .catch { emit(UiState.Error(R.string.error_dashboard)) }
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)
}

@Composable
fun DashboardRoute(viewModel: DashboardViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    DashboardScreen(state = state)
}
```

## Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin, Coroutines & Flow |
| UI | Jetpack Compose, Material 3, Navigation Compose, Glance (widget), Vico (trend chart), Coil (profile photo) |
| DI | Hilt (KSP) |
| Data | Room, Cloud Firestore, Preferences DataStore |
| Auth | Firebase Authentication, Credential Manager (Google sign-in) |
| Background | WorkManager |
| Tests | JUnit 4, kotlinx-coroutines-test, Robolectric, Compose UI tests, Firebase emulator |
| Build | Gradle Kotlin DSL, version catalog, KSP |
