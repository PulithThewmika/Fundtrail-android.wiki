# Requirements

The Software Requirements Specification defines what FundTrail must do, how well, and within which limits. This page summarises it; the full document is [`Docs/SRS.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/SRS.pdf).

Requirement IDs (`FR-xx`, `NFR-xx`, `BR-xx`) are **stable and never renumbered**. Each traces back to a scenario row `A-xx` on [[Product Vision and Persona]].

## Scope

**In scope (v1):** email/password and Google sign-in; accounts; categories with a committed/discretionary type; fast manual expense entry; multi-source, multi-currency income with expected vs received tracking; freelance projects and invoices; transfers; recurring costs; one savings goal with computed progress; insights; history with search; offline use with cloud sync; CSV export and account deletion.

**Out of scope (v1):** bank import or SMS parsing; shared budgets; live exchange-rate feeds (the user supplies the rate); portfolio valuation; tax; iOS, web and tablet layouts.

## Use cases

![FundTrail use case diagram](https://github.com/user-attachments/assets/7d2e9167-595a-41b1-a4b2-143ffc6caf4e)

<sub>Source: [`Docs/diagrams/use-case.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/diagrams/use-case.pdf)</sub>

| UC | Goal | Main requirements |
|---|---|---|
| UC-01 | Log a spend in seconds and see its goal impact | FR-30…FR-41 |
| UC-02 | Replace "expected" salary with the amount actually deposited | FR-49, FR-56 |
| UC-03 | Create a project, set milestones, mark received, chase overdue | FR-50…FR-53 |
| UC-04 | Record monthly AdSense in USD with the rate and LKR received | FR-54, FR-48 |
| UC-05 | Record a realised crypto gain or loss, see the year-to-date net | FR-55 |
| UC-06 | Move money between own accounts without distorting totals | FR-60…FR-62 |
| UC-07 | See received, spent, saved, goal status, split and top categories | FR-90…FR-99 |
| UC-08 | Set or adjust the goal; see required vs actual saving and feasibility | FR-75…FR-85 |
| UC-09 | See recurring costs, confirm due items, review subscriptions | FR-65…FR-70 |
| UC-10 | Come back after a gap and back-fill without guilt | FR-35, FR-36, FR-105, FR-106 |
| UC-11 | Create an account, sign in, stay signed in | FR-01…FR-08 |
| UC-12 | Add, rename and archive accounts; see balances | FR-10…FR-12 |
| UC-13 | Create, rename and archive categories; set their type | FR-20…FR-25 |
| UC-14 | Browse, filter and search past transactions | FR-100…FR-102 |
| UC-15 | Change settings, export data, delete the account | FR-110…FR-118 |

## Functional areas

| Section | Area | Examples |
|---|---|---|
| 5.1 | Authentication and onboarding | Sign up/in, Google, forgot password, three-step skippable onboarding (FR-08) |
| 5.2 | Accounts | Five defaults (main bank, secondary bank, cash, Binance, other), balances |
| 5.3 | Categories | Seeded local categories, committed/discretionary type, suggestions that learn |
| 5.4 | Expense entry | Amount first, smart defaults, back-dating, goal-cost hint, undo |
| 5.5 | Income | Sources, expected vs received, invoices, AdSense in USD, signed crypto |
| 5.6 | Transfers | Between own accounts, never income or expense |
| 5.7 | Recurring costs | Weekly/monthly/yearly templates, fixed or variable, confirm/skip, subscription review |
| 5.8 | Savings goal | Required vs actual saving, status, projection, infeasibility offers, what-if |
| 5.9 | Insights | Month summary, split, ranked categories, trends, income vs estimate |
| 5.10 | History | Grouped list, filters, search |
| 5.11 | Gap tolerance | No guilt states, welcome back, catch-up |
| 5.12 | Reliability and settings | Reminders, CSV export (FR-116), delete account (FR-117) |

## Business rules

The calculations are deterministic and unit-tested.

| ID | Rule |
|---|---|
| BR-01 | The base currency is LKR. All totals, ratios and goal figures are in LKR. |
| BR-02 | Money is stored as integer minor units, never floating point. Display uses two decimal places. |
| BR-03 | **Rate lock.** A foreign entry stores the original currency and amount, the LKR received and the derived rate. It is never recomputed. |
| BR-04 | Actual income = the sum of `ACTUAL` income in the period. Crypto counts at its signed net. `EXPECTED` counts as zero. |
| BR-05 | Net saving (month) = actual income − expenses. Transfers are excluded. |
| BR-06 | Required monthly saving = (target − saved) ÷ M, where M = max(1, ⌈days to deadline ÷ 30.4375⌉). *Check: 478,800 ÷ 12 = 39,900.* |
| BR-08 | Saving pace = mean net saving of the last up to 3 completed months. Crypto excluded unless the user includes it. |
| BR-09 | Projected completion and status (ahead, on track, behind), shown only when the pace is positive. |
| BR-10 | A goal is **infeasible** when the required saving exceeds 40% of average received income. |
| BR-11 | Adjustment offers: a new deadline or a reduced target, based on 30% of average income. |
| BR-12 | Goal cost of a spend = amount ÷ target and amount ÷ required monthly saving. *Check: 24,000 → 4.9% and 60.2%.* |
| BR-13 | Expense type = the per-entry override, else the category type. *Uncategorised* is discretionary. |
| BR-14 | A transfer is excluded from income, expense, net saving and the split. Balances reflect it. |
| BR-15 | Invoice status: pending → overdue (derived, past due) → received. |
| BR-16 | Expected vs actual: variance = actual − expected. Only confirmed actuals count. |
| BR-17 | Crypto year-to-date net = sum of signed realised entries since 1 January. |
| BR-18 | Deletes are soft deletes, so they can be undone. Reports exclude them. |
| BR-19 | Months are calendar months in Asia/Colombo. Timestamps are stored in UTC. |

## Non-functional requirements

| Area | Key targets |
|---|---|
| Performance | Save a basic expense in ≤ 3 taps and about 10 s (NFR-01); cold start to a populated dashboard ≤ 2.5 s (NFR-02); dashboard recomputes within 300 ms of a write (NFR-03) |
| Offline | Every create, edit, delete and read works with no network; queued writes sync within 30 s of reconnecting (NFR-05) |
| Integrity | Integer money, exact sums (NFR-06); client-generated IDs (NFR-07); last-writer-wins per field (NFR-08) |
| Reliability | No crashes on empty data; ≥ 99.5% crash-free sessions in testing (NFR-09) |
| Security & privacy | Deny-by-default owner-only rules with field validation (NFR-10); no secrets in the repo (NFR-11); deletable data, no ads, no sharing (NFR-13); local data wiped on sign-out (NFR-25) |
| UX & accessibility | Neutral, non-judgemental copy (NFR-14); TalkBack labels, 4.5:1 contrast, 48 dp targets, 200% font scale (NFR-15); Material 3, light and dark, no red for ordinary spending (NFR-16) |
| Compatibility | API 26 to latest, portrait phones 360–480 dp (NFR-17) |
| Maintainability | Strict layering, pure-Kotlin calculations, lint before merge (NFR-18) |
| Localisation & time | `LKR 1,000.50`, `DD/MM/YYYY`, Asia/Colombo months (NFR-20, NFR-23) |

## Decisions taken

| ID | Question | Decision |
|---|---|---|
| D-01 | Does crypto count toward the goal? | It counts in actual income (signed) but is excluded from the projection by default; the user can include it. |
| D-02 | Can AdSense be saved with an estimate? | Yes, as `EXPECTED`, then confirmed as `ACTUAL`. |
| D-03 | Live exchange rates? | No. The user enters the LKR received; the rate is derived. |
| D-04 | Goal price changes? | Edit the goal; keep its history. |
| D-05 | What is "unrealistic"? | Required saving above 40% of average received income; offers use 30%. |
| D-06 | How many goals? | One active goal in v1. |
| D-07 | Unknown category type? | *Uncategorised* is discretionary. |

## Default categories

| Type | Categories |
|---|---|
| Committed | Rent, Utilities, Phone and internet, Gym, Subscriptions, Groceries, Health |
| Discretionary | Ride-hailing (PickMe, Uber), Food delivery, Coffee and dining, Shopping, Entertainment, Travel, Other |
| Fallback | Uncategorised (discretionary) |

## Worked examples used by the tests

| Input | Expected output |
|---|---|
| Goal 490,000, saved 11,200, 12 months | Required saving 39,900 per month |
| Spend 24,000 | 4.9% of the goal, 60.2% of one month's required saving |
| Income of 133,000 per month | Required saving ≈ 30% of income, not infeasible |
| Crypto +80,000 then −30,000 | Year-to-date net +50,000 |
| Salary expected 130,000, received 134,500 | Variance +4,500; income counted 134,500 |
| Transfer 20,000 cash → bank | No change to income, expense or net saving |
