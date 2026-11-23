# Product Vision and Persona

FundTrail is built around **one scenario**: Kavindu Silva, and why every money tool he tried failed him. Every requirement traces back to it.

> **Source:** [`Docs/Scenario analysis.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/Scenario%20analysis.pdf). Rows `A-01`…`A-24` are stable IDs that the [[Requirements]] reference.

## The persona

**Kavindu Silva**, 25, junior software engineer in Colombo.

- Earned **over LKR 1.6M** in twelve months, but has only **LKR 11,200** saved.
- Wants a **MacBook Pro M4** (about LKR 490,000) within 12 months.
- Impulsive with discretionary spending, optimistic about income, avoidant about expenses.
- Quit every tracking tool within two weeks.

### Four income channels

| Channel | Cycle | Currency | Certainty |
|---|---|---|---|
| Salary | Monthly, on the 25th | LKR | Fixed date, variable amount (LKR 120,000–140,000) |
| Freelance | Milestone-based, irregular | LKR | Low (LKR 20,000–90,000 per project) |
| AdSense | Monthly | USD, converted at transfer | Medium (about LKR 3,500–19,000) |
| Crypto | Ad hoc | USDT, ETH, altcoins | Very low; can be a loss |

## Why four tools failed

| Tool | What went wrong | What FundTrail does instead |
|---|---|---|
| **Google Sheet** | Formulas broke; entry was too slow; a 3-week gap made it discouraging | The app computes every total (A-01); amount-first quick add (A-02); no "incomplete" states, easy back-dating (A-03) |
| **Play Store budgeting app** | USD only, no cloud sync, one income source, fixed monthly budget | Multi-currency with the rate locked (A-04); offline-first cloud sync (A-05); multiple sources (A-06); no fixed budget (A-07) |
| **Notes app** | Pasted bank text became an unreadable block; no insight came out | Structured records (A-08); summaries update after every entry (A-09) |
| **Bank's spending summary** | Card only, missed cash and other accounts; miscategorised a PickMe ride | An account on every entry (A-10); user-controlled categories that learn corrections (A-11) |

### Pain points beyond the tools

| ID | Pain point | FundTrail's answer |
|---|---|---|
| A-12 | Can't recall the exact salary; bonus varies | Expected salary on the 25th vs the amount received |
| A-13 | Forgot to chase invoices twice | Invoices with pending, received and overdue status, plus reminders |
| A-14 | AdSense paid in USD at a changing rate | USD amount, rate and LKR received, locked at entry |
| A-15 | No running crypto position | Signed realised results and a year-to-date net |
| A-16 | His LKR 160,000–210,000 income estimate was never checked | Actual monthly income computed beside his own estimate |
| A-17 | Gym auto-debit and unwanted subscriptions | Recurring templates and a "still using this?" review |
| A-18 | Shocked by LKR 24,000 on coffee and dining | Committed vs discretionary split and a ranked category list |
| A-19 | The goal is emotionally present, financially invisible | Required monthly saving, actual saving and status |
| A-20 | Every tool was unpleasant to open | A calm first screen that answers "where do I stand?" |
| A-21 | Money moves between his own pots | Transfers, excluded from income and expense |
| A-22 | Utilities make rent vary | Expected vs actual on recurring costs |
| A-23 | Impulsive, optimistic, avoidant | Neutral tone; received income only; goal cost shown at entry |
| A-24 | The required saving may be unrealistic | Detect an infeasible goal and offer a new deadline or target |

## The goal arithmetic

These figures are reproduced exactly by the app and by its unit tests.

| Figure | Value |
|---|---|
| Goal (MacBook Pro M4) | LKR 490,000 |
| Saved so far | LKR 11,200 |
| Remaining | 490,000 − 11,200 = **LKR 478,800** |
| Required saving | 478,800 ÷ 12 = **≈ LKR 39,900 per month** |
| A LKR 24,000 coffee month | **4.9%** of the MacBook, **60.2%** of one month's required saving |

## Five analysis lenses

1. **Income structure.** Each source is its own entity with a cadence and currency. Only **received** money counts; expected amounts are shown separately. Foreign amounts keep the LKR actually received and are never recomputed.
2. **Tool failures.** The shared causes are friction, a data model that doesn't fit, no insight back, no tolerance for gaps, and no link to the goal. The product promise follows: **entry costs seconds and immediately returns insight.**
3. **Savings goal.** The goal is a core entity, not a side feature. The home screen shows the required rate, the actual rate and the gap. Every discretionary expense can be expressed in goal terms.
4. **Entry without bank import.** Quick add is the most important screen: amount first, smart defaults, category chips, recurring templates, back-dating, offline entry.
5. **Financial awareness.** The dashboard answers four plain questions: how much did I spend by choice, what is my biggest leak, what did I actually earn and keep, and am I on track for the MacBook?

## Product promise

> Recording a transaction costs seconds, and the dashboard immediately shows how it moves the goal, with no judgement, online or offline.

Continue to [[Requirements]] for the formal rules, or [[Features]] to see how the app delivers them.
