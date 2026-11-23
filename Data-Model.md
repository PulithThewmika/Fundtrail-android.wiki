# Data Model

Every feature reads and writes data exactly as defined here. Cloud Firestore is the source of truth; Room mirrors it on the device (see [[Offline and Sync]]).

**Sources:** [`Docs/Schema.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/Schema.pdf) · [`firestore.rules`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/firestore.rules) · [`firestore.indexes.json`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/firestore.indexes.json) · ADR-0002, ADR-0003

## Schema diagram

![FundTrail Firestore schema](https://github.com/user-attachments/assets/636ddfac-a13b-421e-8c73-314d8566da05)

## Collection tree

All data lives under the signed-in user. There are no shared collections.

```
users/{uid}                 profile
├── accounts/{id}
├── categories/{id}
├── transactions/{id}       one collection; `type` = EXPENSE | INCOME | TRANSFER
├── invoices/{id}
├── recurring/{id}
└── goals/{id}
```

Income, expenses and transfers share **one** `transactions` collection, so a month summary or an account's history is one query over one collection (ADR-0002).

## Fields on every document

| Field | Type | Notes |
|---|---|---|
| `createdAt` | Timestamp | `serverTimestamp()` on create; immutable afterwards (enforced by the rules) |
| `updatedAt` | Timestamp | `serverTimestamp()` on every write |
| `deletedAt` | Timestamp, optional | Set instead of deleting (soft delete) |

## Collections

### `users/{uid}` — profile

| Field | Type | Notes |
|---|---|---|
| `displayName` | String | |
| `incomeEstimateMinMinor` / `incomeEstimateMaxMinor` | Long, optional | The user's own monthly income estimate, shown beside actual income (A-16) |
| `expectedSalaryMinor` | Long, optional | Expected monthly salary |
| `salaryPayday` | Int | Day of month, 1–28, default 25 |
| `schemaVersion` | Int | The only place a version is stored |

### `accounts/{id}`

| Field | Type | Notes |
|---|---|---|
| `name` | String | "Main bank", "Cash", "MacBook fund" |
| `kind` | Enum | `BANK` · `CASH` · `SAVINGS` · `CRYPTO_EXCHANGE` · `OTHER` |
| `currency` | String | `LKR`, `USDT`, … |
| `openingBalanceLkrMinor` | Long | Balance when tracking started |
| `openingBalanceAt` | Timestamp | Only later transactions affect the balance |
| `archived` · `sortOrder` | Boolean · Int | Hidden from pickers; order in pickers |

### `categories/{id}`

| Field | Type | Notes |
|---|---|---|
| `name` | String | User-controlled (A-11) |
| `defaultSpendKind` | Enum | `COMMITTED` · `DISCRETIONARY`, copied onto each expense |
| `icon` · `sortOrder` · `archived` | String · Int · Boolean | |

### `transactions/{id}`

| Field | Type | Applies to | Notes |
|---|---|---|---|
| `type` | Enum | all | `EXPENSE` · `INCOME` · `TRANSFER` |
| `status` | Enum | all | `EXPECTED` · `ACTUAL`; only `ACTUAL` counts. Transfers are always `ACTUAL` |
| `occurredAt` | Timestamp | all | **Client-set**, so back-dating works (A-03) |
| `accountId` | String | all | For a transfer, the source account |
| `amountLkrMinor` | Long | all | **The stored truth.** Positive, except signed crypto results |
| `original` | Map, optional | all | `{currency, amountMinor, fxRateMicros}` for foreign entries |
| `note` | String, optional | all | Free text, not indexed |
| `categoryId` · `spendKind` | String · Enum | expense | Spend kind copied from the category, overridable |
| `recurringId` | String, optional | expense, income | Set when generated from a template |
| `expectedAmountLkrMinor` | Long, optional | expense, income | Kept when the actual differs (rent + utilities, salary bonus) |
| `incomeSource` | Enum | income | `SALARY` · `FREELANCE` · `ADSENSE` · `CRYPTO` · `OTHER` |
| `invoiceId` | String, optional | income | When it settles an invoice |
| `toAccountId` | String | transfer | Must differ from `accountId` |

### `invoices/{id}`

| Field | Type | Notes |
|---|---|---|
| `clientName` · `projectName` · `milestone` | String | Milestone optional |
| `amountMinor` · `currency` | Long · String | `LKR`, `USD` or `USDT` |
| `issuedAt` · `dueAt` | Timestamp | `dueAt` drives the overdue reminder |
| `status` | Enum | `PENDING` · `RECEIVED`. **Overdue is derived**: pending and past due |
| `receivedTxId` · `receivedAt` | String · Timestamp | Set together when received |
| `lastNotifiedAt` | Timestamp, optional | Last overdue reminder |

### `recurring/{id}`

| Field | Type | Notes |
|---|---|---|
| `name` · `categoryId` · `accountId` | String | |
| `expectedAmountMinor` | Long | LKR |
| `isVariableAmount` | Boolean | Variable templates let the actual differ (utilities) |
| `cadence` | String | `WEEKLY` · `MONTHLY` · `YEARLY`; missing means `MONTHLY` |
| `dayOfMonth` | Int | 1–28 (or 1–7, Monday–Sunday, for weekly), so it never needs clamping |
| `nextDueDate` | Timestamp | **Stored cursor**, advanced by confirm and skip |
| `isPaused` · `lastReviewedAt` | Boolean · Timestamp | A paused template is never due |

### `goals/{id}`

| Field | Type | Notes |
|---|---|---|
| `name` | String | "MacBook Pro M4" |
| `targetLkrMinor` | Long | 49,000,000 for LKR 490,000 |
| `baselineSavedMinor` | Long | Already saved when the goal started |
| `startedAt` | Timestamp | Client-set once; progress is measured from it |
| `deadline` | Timestamp | Stored at UTC midnight of the chosen date |
| `isActive` | Boolean | One active goal; saving a new one archives the old in the same batch |

## Multi-currency model

| Field | Meaning |
|---|---|
| `amountLkrMinor` | LKR actually received or spent. **All totals use only this.** |
| `original.currency` | `USD`, `USDT`, … |
| `original.amountMinor` | Amount in that currency's minor units |
| `original.fxRateMicros` | LKR per 1 unit × 10⁶. **Display only.** |

| Entry | `original` | `amountLkrMinor` | `status` |
|---|---|---|---|
| Coffee, LKR 850.00 | — | `85000` | `ACTUAL` |
| AdSense estimate, USD 50.00 at 298.45 | `{USD, 5000, 298450000}` | `1492250` | `EXPECTED` |
| Same AdSense, credited LKR 14,870.00 | `{USD, 5000, 298450000}` | `1487000` | `ACTUAL` |

See [[Multi Currency]] for the entry flow.

## Document IDs

| Documents | ID | Why |
|---|---|---|
| Entries confirmed from a recurring template | `{recurringId}_{yyyyMM}` | Two devices confirming the same month write the same document, and the rules reject the second |
| Default categories | Fixed, e.g. `cat_coffee_dining`, `cat_rent` | Seeding twice is idempotent |
| Default accounts | `default-main-bank`, `default-secondary-bank`, `default-cash`, `default-binance`, `default-other` | Same |
| Everything else | Firestore auto-ID, generated on the client | No write needs a round trip |

## Invariants

- `amountLkrMinor` > 0, except crypto income, which may be negative.
- If `original` is present, all three of its fields are present.
- A transfer's `toAccountId` ≠ `accountId`, and its status is `ACTUAL`.
- Only `ACTUAL` counts toward totals; `EXPECTED` and pending invoices are shown separately.
- Transfers never count as income or expense. Soft-deleted documents never count.
- **Marking an invoice received** and **confirming a recurring cost** are each one atomic `WriteBatch`.
- Deletes are **soft deletes**; hard deletes are denied by the rules.

### Balances

```
balance(account) = openingBalanceLkrMinor
                 + Σ ACTUAL INCOME   into the account
                 + Σ ACTUAL TRANSFER into the account
                 − Σ ACTUAL EXPENSE  from the account
                 − Σ ACTUAL TRANSFER out of the account
                 (only occurredAt ≥ openingBalanceAt, not deleted)
```

## Indexes

Screens read from **Room**, never Firestore. Firestore is only queried by the sync listeners, one per collection, each **unfiltered**. So:

- **No composite indexes** are needed. The automatic single-field indexes serve the listeners.
- **Free-text fields are exempted** from indexing: `transactions.note`, `invoices.clientName`, `invoices.projectName`, `invoices.milestone`, `invoices.note`.
- Every write is by document ID: creates, updates, soft deletes, and the goal, recurring-confirm and invoice batches.

## Room mirror

Room's tables mirror the collections one to one and hold only the signed-in user's data. Room schema changes use destructive migration: the listeners refill Room from Firestore on the next start. Exported schemas for versions 3–6 live in [`app/schemas/`](https://github.com/PulithThewmika/Fundtrail-android/tree/main/app/schemas/com.fundtrail.data.local.FundtrailDatabase).

## Evolution rules

- **Additive only.** Never rename or retype a field after M2; add a new one.
- Every new field is optional, with a default in the mapper.
- Enums are stored as name strings, never ordinals; unknown values map to a fallback.
- When a collection gains a filtered query, add it to `firestore.indexes.json` in the same PR.
