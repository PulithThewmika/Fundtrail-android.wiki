# Safe to Spend

Before an impulsive purchase Kavindu asks: *how much can I spend this month without hurting the MacBook goal?* (A-23, A-19). His income is irregular, so the answer can't be a fixed budget bar (A-07). The dashboard's **Safe to spend** card answers it with one number and a per-day figure.

**Source:** [`Docs/design/safe-to-spend.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/safe-to-spend.pdf)

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/bg_welcome_safe.jpg" width="320" alt="Safe to spend">

## Formula

All figures are LKR minor units for the current month in Asia/Colombo.

```text
safeToSpend = receivedIncome − committed − goalSaving − discretionarySpent
committed   = committed expenses recorded this month
            + expected amount of every recurring template due this month and not yet confirmed
perDay      = safeToSpend ÷ daysLeft          (daysLeft counts today; BigDecimal, HALF_UP)
```

| Term | Source | Rule |
|---|---|---|
| Received income | `GetMonthlySummaryUseCase` | Actual income only; a crypto loss lowers it |
| Committed (recorded) | `GetSpendingBreakdownUseCase` | The committed share of actual expenses |
| Committed (reserved) | `RecurringRepository` | Unpaused templates due this month, held back before the bill is paid |
| Goal saving | `GetGoalProgressUseCase` | What the goal still needs per remaining month, counting only what was saved before this month, rounded up; 0 with no goal |
| Discretionary spent | `GetSpendingBreakdownUseCase` | The discretionary share of actual expenses |

Transfers are never income or expense, so they never move the figure.

## States

Checked in this order:

| State | When | Card copy |
|---|---|---|
| `NOT_ENOUGH_DATA` | No income this month and no expected salary set | A first-run hint |
| `AVAILABLE` | Safe to spend > 0 | "LKR 18,400 safe to spend · approx LKR 2,300/day for 8 days" |
| `WAITING_FOR_SALARY` | ≤ 0, an expected salary is set, no salary recorded yet | "Waiting for salary · we'll update this when it's in" |
| `FULLY_USED` | Anything else ≤ 0 | "This month's plan is fully used · LKR 3,200 over" |

Every state uses normal card colours. Nothing is alarm red, even when the month is used up. `WAITING_FOR_SALARY` exists so a bill reserved early in the month doesn't show a scary negative number.

## On the dashboard

- Directly under the *This month* card, including the empty first month.
- Hidden while paging to a past month; a failure hides only this card.
- Tapping it opens a sheet: received − committed − goal − spent = result, with one plain line per term.
- It re-emits after any entry, recurring confirm or goal change, and at each midnight.

## Edge cases

| Case | Behaviour |
|---|---|
| Fixed recurring bill confirmed | Moves from reserved to recorded; the figure doesn't change |
| Variable bill confirmed at a different amount | The figure moves by the difference only |
| Paused template, or due next month | Not reserved |
| Exactly zero left | `FULLY_USED`, over by 0 |
| Last day of the month | `daysLeft` = 1; per day equals the whole amount |

## Tests

`GetSafeToSpendUseCaseTest` covers every state, no goal, a reserved bill, a confirmed bill not counted twice, transfers, a crypto loss, the last day, rounding and live updates.
