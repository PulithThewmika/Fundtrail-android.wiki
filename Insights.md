# Insights

Kavindu's data "went in, but no insight came out" (A-09). He was shocked to find LKR 24,000 a month on coffee and dining, because nothing split committed from discretionary spending (A-18). Insights answer four plain questions at a glance and update the moment an entry is saved.

**Sources:** [`Docs/design/insights.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/insights.pdf) · [ADR-0005 charts](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0005-chart-approach.md) · [ADR-0006 trend chart library](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0006-trend-chart-library.md)

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S1-1-insights.png" width="200"><br><sub>Dashboard</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-1-insights.png" width="200"><br><sub>Insights with trends</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-2-category-breakdown.png" width="200"><br><sub>Category breakdown</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-3-empty.png" width="200"><br><sub>Fewer than 2 months</sub></td>
  </tr>
</table>

## The four questions

| View | Question it answers |
|---|---|
| Committed vs discretionary split | "How much of my money is spent by choice?" |
| Ranked category breakdown | "What is my biggest leak?" |
| Month summary: received, spent, saved | "What did I actually earn, and what is left?" |
| Goal card: required vs actual saving | "Am I on track for the MacBook?" |

## Design

- **Pure, tested trend use cases:** `GetMonthlyTrendUseCase` (received, spent and net saved per month) and `GetIncomeBySourceTrendUseCase` (amount per income source per month). Only `ACTUAL` counts, transfers are excluded, and empty months return zeros so the chart has no gaps.
- **One screen, one state:** `InsightsViewModel` combines the trend, income by source, the monthly recurring total and income vs estimate.
- **Charts:** simple shapes (the split bar, donut) are plain Compose. The trends card needs axes, 3/6/12-month ranges and a touch marker, so it uses **Vico**: one dependency for one card.
- **Gap tolerant:** with fewer than 2 months of data the screen says "Trends appear after your second month", not an empty chart.
- **Neutral tone:** comparisons are stated, not judged, and nothing is red.

## Data flow

```text
Insights ── InsightsViewModel ─┬─ GetMonthlyTrendUseCase ────────┐
                               ├─ GetIncomeBySourceTrendUseCase ─┼─ TransactionRepository ── Room
                               ├─ GetIncomeVsEstimateUseCase ────┘   + SettingsRepository
                               └─ recurring monthly total ── RecurringRepository ── Room
```

Every input is a Room-backed `Flow`, so the screen updates immediately, online or offline.

## Edge cases

| Case | Behaviour |
|---|---|
| A month with no entries | A zero row, so the series stay aligned |
| Fewer than 2 months of data | A neutral message instead of the chart |
| Foreign-currency income | Uses the locked LKR amount, so past months never move |
| Transfers between own accounts | Excluded from received and spent |
| Month boundaries | Asia/Colombo, like every other monthly figure |
