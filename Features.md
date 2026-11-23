# Features

A tour of everything FundTrail v1.0.0 does. Each feature links to its deep-dive page where there is one.

https://github.com/user-attachments/assets/d57ece8d-14c4-47fa-8241-902a94e24962

## Feature map

| Area | What it does | Deep dive |
|---|---|---|
| **Quick add** | Bottom-sheet entry for expenses, income and transfers. Amount first, date = now, last-used account, a suggested category, and a "this costs your goal N days" hint before you save. | [[Savings Goal]] |
| **Multi-currency** | Income and expenses in LKR, USD or USDT. The LKR value and rate are locked at entry, so history never changes when rates do. | [[Multi Currency]] |
| **Dashboard** | This month's received, spent and saved; safe to spend; the goal card; due recurring costs; committed vs discretionary split; top categories. | [[Insights]] |
| **Savings goal** | Target, deadline, required per month, actual pace, status, projected date, infeasibility offers and a what-if slider. | [[Savings Goal]] |
| **Safe to spend** | How much is left this month after committed costs and goal saving, with a per-day figure. | [[Safe to Spend]] |
| **Income & invoices** | Expected salary on the 25th; AdSense estimates you confirm later; freelance invoices with overdue tracking and "mark received". | [[Income and Invoices]] |
| **Recurring costs** | Weekly, monthly and yearly bills, fixed or variable, confirmed or skipped in one tap. | [[Recurring Costs]] |
| **Insights** | Trend chart over 3/6/12 months, income by source, income vs your own estimate, 6-month income range. | [[Insights]] |
| **History** | Every transaction grouped by day, with search and filters by account, category and income source. | — |
| **Accounts & categories** | Bank, cash, savings and crypto accounts with balances; archive and unarchive; custom categories with a committed/discretionary type. | — |
| **Offline first** | Entries save locally in under a second and sync when the connection returns. | [[Offline and Sync]] |
| **Security** | Email and Google sign-in, password reset, optional app lock with screenshot blocking, owner-only Firestore rules. | [[Security]] |
| **Your data** | Export every record as CSV; delete the account and all its data. | — |
| **Reminders** | One daily reminder to log spending; overdue-invoice reminders. | — |
| **Home-screen widget** | Today's spend and safe to spend, hidden while the app lock is on. | — |

## Onboarding

New users get a three-step, skippable flow (FR-08): a goal, the accounts they use, and their own monthly income estimate. Skipping every step still lands on a working dashboard, so there is never a dead end.

## Empty states

The app never shows a blank or guilt-inducing screen. Each list has a calm illustration and one next step.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_empty_transactions.png" width="160" alt="No transactions yet"><br><sub>No transactions yet</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_empty_goal.png" width="160" alt="No goal yet"><br><sub>No goal yet</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_empty_invoices.png" width="160" alt="No invoices yet"><br><sub>No invoices yet</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_empty_recurring.png" width="160" alt="No recurring costs yet"><br><sub>No recurring costs</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/ill_app_lock.png" width="160" alt="App locked"><br><sub>App lock</sub></td>
  </tr>
</table>

## Design principles

- **Seconds per entry.** Saving a basic expense takes at most three taps from the dashboard.
- **Instant insight.** Every figure is computed from stored records and updates the moment you save.
- **Gap tolerant.** No "incomplete" states. Come back after weeks, back-date, and carry on.
- **Neutral tone.** Nothing is red for ordinary spending. Comparisons are stated, never judged.
- **Received income only.** Expected and estimated money is shown, but never counted until it arrives.
- **Offline always.** Saving offline looks exactly like saving online.

## Visual design

The app uses Material 3 with full light and dark colour roles, the Inter typeface, a shared shape scale, skeleton loading instead of spinners, and an animated logo on cold start. Wireframes for every core screen are on [[UX and Wireframes]].
