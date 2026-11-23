# Architecture Decision Records

Significant decisions are recorded as short ADRs so the "why" isn't lost. Each is one page: context, decision, options considered and consequences.

**Location:** [`Docs/adr/`](https://github.com/PulithThewmika/Fundtrail-android/tree/main/Docs/adr) · Template: [`0000-template.md`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0000-template.md)

## Index

| # | Decision | Status | Date |
|---|---|---|---|
| [0001](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0001-mvvm-usecases-hilt.md) | MVVM with a use-case layer and Hilt | Accepted | 2026-10-08 |
| [0002](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0002-firestore-structure.md) | Firestore structure: user subcollections and one `transactions` collection | Accepted | 2026-10-08 |
| [0003](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0003-money-and-fx.md) | Money as `Long` minor units, with the LKR value frozen at entry | Accepted | 2026-10-08 |
| [0004](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0004-offline-room-mirror.md) | Offline: Firestore cache for writes, Room mirror for reads | Accepted | 2026-10-08 |
| [0005](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0005-chart-approach.md) | Charts: plain Compose drawing, no chart library | Accepted, superseded in part by the trend-chart ADR | 2026-10-15 |
| [0006](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0006-goal-projection.md) | Goal projection: thresholds, complete-months pace, infeasibility | Accepted | 2026-10-20 |
| [0006](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0006-trend-chart-library.md) | Trend chart: add Vico for the Insights trends card | Accepted | 2026-10-21 |
| [0007](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0007-daily-reminder.md) | Daily reminder: one WorkManager chain, one notification | Accepted | 2026-10-23 |

> Two ADRs share the number 0006 because they were written in parallel. Both are accepted; link them by file name.

## Summaries

### ADR-0001 · MVVM with a use-case layer and Hilt

**Decision:** MVVM with a pure-Kotlin domain layer of single-action use cases (`ui → domain ← data`), and Hilt for dependency injection.

**Why:** calculations about money and goals must be unit-testable without Android, and each screen's logic must be reviewable against one set of rules. See [[Architecture]].

### ADR-0002 · Firestore structure

**Decision:** all data under `users/{uid}` in subcollections, with income, expenses and transfers in **one** `transactions` collection discriminated by `type`.

**Why:** owner-only rules are one simple path check, and a month summary or account history is one query over one collection. See [[Data Model]].

### ADR-0003 · Money and FX

**Decision:** money is `Long` minor units. Every entry stores the LKR actually received or spent as the truth. Foreign entries also keep the original currency, amount and rate, for display only. The LKR value is never recomputed.

**Why:** floating point can't represent money exactly, and recomputing history with a newer rate would change past months. See [[Multi Currency]].

### ADR-0004 · Offline with a Room mirror

**Decision:** Firestore is the source of truth and the only write target; its local cache is the offline write queue. The UI reads from a Room mirror kept current by one-way listeners.

**Why:** entry must work fully offline (A-05) with one path into Room, so the mirror can always be rebuilt. See [[Offline and Sync]].

### ADR-0005 · Charts in plain Compose

**Decision:** draw charts with plain Compose: weighted `Row`s for the stacked bar, `Canvas` for the donut. Charts take ready-made values from `UiState`.

**Why:** the M2 charts were simple proportional shapes, and a library would have cost more than it saved.

### ADR-0006 · Goal projection

**Decision:** AHEAD at pace ≥ 1.1 × required, ON_TRACK at ≥ 0.9 ×, otherwise BEHIND; `NOT_ENOUGH_DATA` before the first complete month. The pace is the average of the last up to 3 complete months, with empty months counted as zero. Infeasible when required > 50% of average income or the pace can't close the gap. Required amounts and dates round up.

**Why:** honest, testable rules that never under-ask or promise an early date. See [[Savings Goal]].

### ADR-0006 · Trend chart library

**Decision:** add **Vico** for the Insights trends card only, themed to Material 3. Simple shapes stay plain Compose.

**Why:** axes, 3/6/12-month ranges and a touch marker would be a lot of custom `Canvas` code. One dependency for one card. See [[Insights]].

### ADR-0007 · Daily reminder

**Decision:** one unique `OneTimeWorkRequest` ("daily-reminder") for the next chosen time. `DailyReminderWorker` picks the message, posts at most one notification, and schedules the next run. Settings live in DataStore.

**Why:** exact daily timing without duplicate notifications or a periodic job that drifts.

## Writing a new ADR

1. Copy `0000-template.md` to `NNNN-short-title.md` with the next free number.
2. Fill in Context, Decision, Options considered and Consequences. Keep it to one page.
3. Add a row to the index in `Docs/adr/README.md`.
4. Never edit an accepted ADR to change the decision. Write a new one and mark the old one superseded.
