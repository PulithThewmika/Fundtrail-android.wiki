# Multi Currency

Kavindu's earlier tracker was USD only (A-04). His AdSense arrives in USD at a rate that changes every month (A-14), and his Binance results are in USDT and can be losses (A-15). FundTrail records each in its own currency while keeping LKR as the single base for every total.

**Sources:** [`Docs/design/multi-currency.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/multi-currency.pdf) · [ADR-0003 money and FX](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0003-money-and-fx.md) · [[Data Model]]

## Design

- **The LKR amount is the truth.** Every transaction stores `amountLkrMinor`, the LKR actually received or spent, as a `Long` in minor units. An optional `original` block keeps the original currency, its amount and the rate (`fxRateMicros`, LKR per unit × 10⁶).
- **The rate is locked at entry.** Totals, summaries and the goal only read `amountLkrMinor`. History is never recalculated with a newer rate.
- **Supported currencies:** LKR, USD and USDT. The Firestore rules enforce the set.
- **Two ways to enter a foreign amount:** type the **LKR received** and the rate is derived, or type the **rate** and the LKR value is derived. Both go through a domain `FxConversion` helper in `BigDecimal` with HALF_UP, never `Double`.
- **Works on income and expenses.** The FX fields are offered on both forms.
- **Estimates:** an AdSense figure entered before payout is saved as `EXPECTED`. When the credited LKR arrives, confirming it makes it `ACTUAL`. Only `ACTUAL` counts.
- **Crypto results are signed.** A realised gain is positive and a loss negative; crypto income is the only income allowed below zero. Moving money into or out of Binance is a **transfer**, never income.
- **Last-used rate per currency** is remembered in Preferences DataStore, so the next entry is prefilled.

## Example

| Step | `original` | `amountLkrMinor` | `status` |
|---|---|---|---|
| AdSense estimate: USD 50.00 at 298.45 | `{USD, 5000, 298450000}` | `1492250` (LKR 14,922.50) | `EXPECTED` |
| Credited: LKR 14,870.00 | `{USD, 5000, 298450000}` | `1487000` | `ACTUAL` |

## Crypto year-to-date

```
crypto YTD net = Σ signed realised crypto income since 1 January (Asia/Colombo)
```

*Check:* +80,000 then −30,000 → **+50,000**. Crypto counts in actual income but is excluded from the goal projection by default (decision D-01).

## Data flow

```text
Quick add (Income) ── QuickAddViewModel ── AddIncomeUseCase ── FxConversion ── TransactionRepository ── Firestore
                                                                                              │ sync listener
Dashboard / Insights ── *ViewModel ── GetMonthlySummaryUseCase ── TransactionRepository ── Room ◄┘
Income screen ───────── IncomeViewModel ── GetCryptoYtdUseCase ── TransactionRepository ── Room
```

## Edge cases

| Case | Behaviour |
|---|---|
| Rate changes next month | Earlier entries keep their locked LKR amount |
| A crypto loss | Negative LKR and original amount; allowed only for crypto income |
| Rounding | Half-cent results round HALF_UP once, at entry. USD 48.20 × 298.40 = LKR 14,382.88 |
| An LKR entry | No `original` block; the status is `ACTUAL` |
| A foreign invoice settles | It carries the original amount and rate in the invoice's currency |

## Tests

`FxConversion` tests (USD 52.30 × 297.45 = LKR 15,556.64; rate derived from LKR; half-cent rounding), `TransactionTest` sign rules, `DtoMappingTest` for the `original` map, and the crypto year-to-date tests.
