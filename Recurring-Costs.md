# Recurring Costs

A gym auto-debit and two subscriptions Kavindu meant to cancel kept draining money he never saw (A-17). Utilities make his effective rent vary every month (A-22). Recurring costs make these quiet drains visible and confirmable in one tap.

**Sources:** [`Docs/design/recurring.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/design/recurring.pdf) · [[Data Model]] (`recurring`, document IDs, atomic writes)

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-4-recurring-costs.png" width="200"><br><sub>Recurring costs</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-4b-recurring-history.png" width="200"><br><sub>Expected vs actual</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-5-recurring-edit.png" width="200"><br><sub>Recurring edit</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-6-subscription-review.png" width="200"><br><sub>Subscription review</sub></td>
  </tr>
</table>

## Design

- **Templates, not generated entries.** A template stores the name, category, account, expected amount, whether the amount varies, a **cadence** (weekly, monthly or yearly), the day (1–28, or 1–7 for weekly), and a stored cursor `nextDueDate`.
- **A due item is derived, never stored:** not paused and `nextDueDate ≤ today`. Nothing is generated in the background, so nothing can be generated twice.
- **Confirm** is one `WriteBatch`: the `ACTUAL` expense (linked by `recurringId`) and the template's next due date, or neither. **Skip** only advances the cursor.
- **No double confirms.** The repository confirms only a due, unpaused template, under a mutex, and remembers the cursor it just advanced until Room catches up.
- **Deterministic IDs.** The confirmed entry's ID is `{recurringId}_{yyyyMM}`. A second device confirming the same month targets the same document, and the rules reject the second create.
- **Fixed vs variable** (A-22): a fixed template confirms its expected amount in one tap. A variable one (utilities) opens an amount sheet prefilled with the expected amount and keeps both amounts.
- **Always committed.** Confirmed recurring entries are saved as `COMMITTED`.
- **Subscription review:** "still using this?" every 90 days, without pressure.
- **Removing** a template is a soft delete; hard deletes are denied by the rules.

## Data flow

```text
Dashboard "Due" card ── DashboardViewModel ── GetDueRecurringUseCase ── RecurringRepository ── Room
     Confirm / Skip ──── use cases ── RecurringRepository.confirm / skip ── Firestore WriteBatch
Recurring screen ────── RecurringViewModel ── list + monthly committed total ── Room
Sync ────────────────── SyncManager listener on recurring ── Room (soft-deleted templates removed)
```

## Edge cases

| Case | Behaviour |
|---|---|
| Two quick taps on Confirm | The second is refused: the cursor already moved |
| Two months missed after a gap | Each missed period is due in turn until the template catches up |
| Confirming before the due date | Refused ("not due until …") |
| A paused template | Never due; confirm and skip are refused |
| A fixed amount confirmed with a different value | Refused; only variable templates accept another amount |
| Editing from a stale copy | The update leaves out `nextDueDate`, so an edit can't make a paid month due again |
| Two devices offline confirm the same month | Same document ID, so the second create is rejected |
| Template written before cadence existed | Treated as monthly |

## Tests

`RecurringRepositoryImplTest` (confirm, double and concurrent confirm, catch-up, not due, paused, fixed vs variable, skip, signed out), `DtoMappingTest`, `RoomMappersTest`, `SyncManagerTest`, and Firestore rules tests for each cadence.
