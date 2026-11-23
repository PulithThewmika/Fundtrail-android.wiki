# Income and Invoices

Kavindu forgot to chase two invoices and couldn't match payments to projects (A-13). He couldn't recall his exact salary, because the bonus varies (A-12). His "LKR 160,000–210,000 a month" estimate was never checked (A-16). FundTrail tracks what is **expected** separately from what is **received**, and only counts the latter.

**Sources:** [`Docs/design/income-invoices.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/income-invoices.pdf) · [[Data Model]] (`invoices`, atomic writes)

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-1-income.png" width="200"><br><sub>Income</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-3-freelance-projects.png" width="200"><br><sub>Projects</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-4-project-detail.png" width="200"><br><sub>Project detail</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-6-confirm-received.png" width="200"><br><sub>Confirm received</sub></td>
  </tr>
</table>

## Design

- **Invoices are their own collection:** client, project, milestone, amount and currency, due date, and status `PENDING` or `RECEIVED`.
- **Overdue is derived, never stored:** pending and past its due date. Nothing flips a flag at midnight, and offline is always consistent.
- **Marking received is one atomic batch.** The invoice becomes `RECEIVED` with a link to the settling `ACTUAL` income transaction, and that transaction is written, or neither is.
- **Only received money counts.** Expected salary, pending invoices and estimates are shown separately and never enter the month's income or the goal pace.
- **Expected salary on the 25th.** From the expected amount and payday in settings, `GetSalaryStatusUseCase` returns `NOT_DUE`, `DUE` ("Salary day: confirm the amount") or `RECEIVED`, showing the difference neutrally, e.g. "LKR +8,000 vs expected".
- **Reminders.** A daily WorkManager job reads **Room**, so it works offline, and notifies about overdue invoices at most every 3 days. The notification deep-links to the invoice.
- **Actual vs estimate.** Received income over the last 3 complete months is compared with the user's own min/max estimate: BELOW, WITHIN or ABOVE.
- **Income summary.** This month, a trailing 3-month average and a 6-month income range.

## Data flow

```text
Income screen ── IncomeViewModel ─┬─ invoices ── InvoiceRepository ── Room
                                  ├─ GetSalaryStatusUseCase ── TransactionRepository, SettingsRepository
                                  └─ GetCryptoYtdUseCase
Mark received ── InvoiceRepository.markReceived ── Firestore WriteBatch (invoice + income)
Reminder ─────── InvoiceReminderWorker ── Room ── notification ── deep link to the invoice
```

## Edge cases

| Case | Behaviour |
|---|---|
| Double tap on *Mark received* | Refused when Room already shows the invoice received; the rules also deny settling twice |
| A foreign-currency invoice | Settles with the original amount and rate in that currency |
| Editing from a stale copy | The update leaves out status and receipt fields, so an edit can't un-receive an invoice |
| An invoice without a due date | Rejected on read and logged, never given a made-up date |
| Two salary entries in one month | Both count; the salary status compares their sum |
| Fewer than 3 complete months | Income vs estimate averages what exists and says so |

## Tests

`InvoiceRepositoryImplTest` (mark received, double-tap guard, foreign currency), `DtoMappingTest` for invoices, and `SyncManagerTest` for the initial-sync gate.
