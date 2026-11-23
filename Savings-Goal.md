# Savings Goal

Kavindu's MacBook goal was "emotionally present and financially invisible" (A-19). His income is irregular, so a deadline set in a good month can quietly become impossible (A-24). FundTrail makes the goal a core entity: the required rate, the actual rate and the gap are always visible, and every discretionary expense can be expressed in goal terms.

**Sources:** [`Docs/design/goal.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/goal.pdf) · [ADR-0006 goal projection](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0006-goal-projection.md) · Requirements BR-06…BR-12

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-1-default.png" width="200"><br><sub>Goal detail</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-2-what-if.png" width="200"><br><sub>What-if</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-3-infeasible.png" width="200"><br><sub>Infeasible goal</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S5-4-adjustment-offers.png" width="200"><br><sub>Adjustment offers</sub></td>
  </tr>
</table>

## How progress is computed

Progress is **computed, never stored**. `GetGoalProgressUseCase` derives everything from the goal and the monthly summaries since it started:

| Figure | Rule |
|---|---|
| **Saved to date** | The goal's baseline (money already saved when it started) + actual net saving since it started. Not tied to one account's balance, because savings move between pots (A-21). The creation month doesn't count while it is still the current month, so a new goal isn't inflated by earlier cash flow that month. |
| **Months left** | max(1, ⌈days to deadline ÷ 30.4375⌉) (BR-06) |
| **Required monthly** | remaining ÷ months left, rounded **up**, so the app never under-asks |
| **Actual pace** | Average net saving over the last up to 3 **complete** months |
| **Status** | AHEAD at pace ≥ 1.1 × required · ON_TRACK at ≥ 0.9 × · otherwise BEHIND · `NOT_ENOUGH_DATA` before the first complete month |

> **Check:** target 490,000, saved 11,200, 12 months → required **LKR 39,900 per month**.

A month with no entries still counts as one complete month of zero saving. That keeps the pace honest; the card stays neutral either way.

## Infeasible goals get options, not a permanent "behind"

The goal is marked **infeasible** when either:

- the required monthly saving is more than half of the trailing 3-month average received income, or
- the pace is known and ≤ 0 while something is left to save.

It then suggests:

- a **realistic deadline**: when the remaining amount is reached at the current pace, or at 30% of average income if the pace isn't positive;
- a **realistic target** (saved + pace × months left), only when the pace is positive.

The user picks one, edits the goal, or dismisses. Projected and suggested dates round up, so the app never promises an earlier date than the numbers support.

## Goal cost at entry

In quick add, a **discretionary** expense shows a neutral hint under the amount, for example "~ 1.8 days of MacBook saving":

```
days = amount ÷ (requiredMonthly ÷ 30)        BigDecimal, HALF_UP, 1 decimal
```

It is hidden for committed spending, income, transfers, with no goal, or when nothing is left to save. It never blocks Save.

## Data flow

```text
Dashboard goal card ── DashboardViewModel ──┬─ ObserveActiveGoalUseCase ── GoalRepository ── Room
                                            └─ GetGoalProgressUseCase ──┬─ GoalRepository
                                                                        └─ GetMonthlySummaryUseCase ── Room
Quick add hint ───── QuickAddViewModel ─────┬─ ObserveActiveGoalUseCase, GetGoalProgressUseCase
                                            └─ GoalCostUseCase (pure maths)
Goal setup ───────── GoalSetupViewModel ──── SaveGoalUseCase ── Firestore batch (save + archive previous)
Goal detail ──────── GoalDetailViewModel ─── progress + what-if projection
```

`GetGoalProgressUseCase` re-emits at local midnight, because months left, the pace window and the status all depend on "today".

## Edge cases

| Case | Behaviour |
|---|---|
| First month of a goal | `NOT_ENOUGH_DATA`: the card shows the required saving and no verdict |
| Deadline this month or already past | Months left is at least 1; no division by zero |
| Goal already reached | Required saving is 0; the quick-add hint hides; never infeasible |
| Pace ≤ 0 with money left | No projected date; infeasible, with a deadline suggestion only |
| Goal created offline | `startedAt` is client-set, so progress has a start date before the server syncs |
| Two quick saves of a new goal | Serialised, so the "archive the previous goal" decision isn't made twice |
| One active goal | Saving a new active goal archives the previous one in the same batch |

## Tests

`GetGoalProgressUseCaseTest` (scenario figures and acceptance figures), `GoalCostUseCaseTest`, `QuickAddViewModelTest`, `DashboardViewModelTest`, and mapper round-trip tests for deadlines and start dates across time zones.
