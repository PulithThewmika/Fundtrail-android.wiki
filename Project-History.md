# Project History

FundTrail was planned, built and shipped in seven weeks, from **2026-10-05** to **2026-11-24**, across four milestones and 22 epics. All work was tracked on the [PBD Finance Tracker – Roadmap](https://github.com/users/PulithThewmika/projects/5) board.

## By the numbers

| | |
|---|---|
| Milestones | 4, all closed |
| Epics | 22, all closed |
| Issues | 251 (epics → tasks → sub-tasks) |
| Merged pull requests | 101 |
| Commits on `main` | 318 (excluding merges) |
| Releases | `v1.0.0-m1`, `v0.2.0-m2`, `v0.3.0-m3`, `v1.0.0` |

## Timeline

```mermaid
gantt
    title FundTrail milestones
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section M1 Design & Foundation
    Requirements, UX, architecture, ADRs, app skeleton :done, m1, 2026-10-05, 2026-10-11
    section M2 Core flows
    Data layer, accounts, quick add, dashboard, CI :done, m2, 2026-10-11, 2026-10-19
    section M3 Full features
    Goal, multi-currency, invoices, recurring, insights :done, m3, 2026-10-19, 2026-11-03
    section M4 Harden & Ship
    Value additions, QA, release, design doc, demo :done, m4, 2026-11-03, 2026-11-23
```

## M1 · Design & Foundation

**Closed 2026-10-11 · Release [`v1.0.0-m1`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v1.0.0-m1) · 52 issues**

| Epic | Outcome |
|---|---|
| [EPIC-001](https://github.com/PulithThewmika/Fundtrail-android/issues/1) Requirements derived from Kavindu's scenario | Scenario analysis (A-01…A-24) and the SRS |
| [EPIC-002](https://github.com/PulithThewmika/Fundtrail-android/issues/9) UX for Kavindu's daily flows | Screen inventory, navigation map, wireframes |
| [EPIC-003](https://github.com/PulithThewmika/Fundtrail-android/issues/15) Architecture & data design | MVVM rules, Firestore schema, security rules, offline design |
| [EPIC-004](https://github.com/PulithThewmika/Fundtrail-android/issues/24) Architecture Decision Records | ADR-0001…0004 |
| [EPIC-005](https://github.com/PulithThewmika/Fundtrail-android/issues/31) Repository & team workflow | Branching, templates, branch protection |
| [EPIC-006](https://github.com/PulithThewmika/Fundtrail-android/issues/36) Solid app foundation | Project skeleton, Firebase, DI and navigation, auth end to end |

## M2 · Core flows

**Closed 2026-10-19 · Release [`v0.2.0-m2`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v0.2.0-m2) · 51 issues**

| Epic | Outcome |
|---|---|
| [EPIC-007](https://github.com/PulithThewmika/Fundtrail-android/issues/75) Data layer & offline sync | Room, Firestore sources, the sync mirror, offline verification |
| [EPIC-008](https://github.com/PulithThewmika/Fundtrail-android/issues/89) Accounts & categories | Default accounts and categories, suggestions |
| [EPIC-009](https://github.com/PulithThewmika/Fundtrail-android/issues/97) Transaction capture | Quick add, income, transfers, history |
| [EPIC-010](https://github.com/PulithThewmika/Fundtrail-android/issues/111) Live dashboard | Month summary, split chart, ranked categories |
| [EPIC-011](https://github.com/PulithThewmika/Fundtrail-android/issues/120) M2 quality gates | CI on every PR, index and rules deploy, M3 wireframes |

## M3 · Full features

**Closed 2026-11-03 · Release [`v0.3.0-m3`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v0.3.0-m3) · 82 issues**

| Epic | Outcome |
|---|---|
| [EPIC-017](https://github.com/PulithThewmika/Fundtrail-android/issues/148) M3 contracts, quality gates & feature freeze | Day-one contracts, field validation in the rules, index review, Google sign-in |
| [EPIC-012](https://github.com/PulithThewmika/Fundtrail-android/issues/160) Savings goal that feels real | Goal data, projection, dashboard card, goal-cost hint, setup and detail |
| [EPIC-013](https://github.com/PulithThewmika/Fundtrail-android/issues/173) Multi-currency income | Currency entry, confirm estimates, last-used rate, crypto YTD |
| [EPIC-014](https://github.com/PulithThewmika/Fundtrail-android/issues/182) Expected income & freelance invoices | Invoices, income screen, expected salary, overdue reminders, income vs estimate |
| [EPIC-015](https://github.com/PulithThewmika/Fundtrail-android/issues/196) Recurring costs | Templates, due card, recurring screen |
| [EPIC-016](https://github.com/PulithThewmika/Fundtrail-android/issues/206) Insights | Trend use cases and the Insights screen |

## M4 · Harden & Ship

**Closed 2026-11-23 · Release [`v1.0.0`](https://github.com/PulithThewmika/Fundtrail-android/releases/tag/v1.0.0) · 71 issues**

| Epic | Outcome |
|---|---|
| [EPIC-018](https://github.com/PulithThewmika/Fundtrail-android/issues/214) Value additions | Safe to spend, daily digest, app lock, home-screen widget |
| [EPIC-019](https://github.com/PulithThewmika/Fundtrail-android/issues/262) Hardening & testing | QA workflow, full regression, UI tests, bug bash and fixes |
| [EPIC-020](https://github.com/PulithThewmika/Fundtrail-android/issues/275) Release build & submission package | Release signing, live verification, v1.0.0, README |
| [EPIC-021](https://github.com/PulithThewmika/Fundtrail-android/issues/287) Technical design document | The design PDF, diagrams, annotated mock-ups, testing chapter |
| [EPIC-022](https://github.com/PulithThewmika/Fundtrail-android/issues/300) Demo & presentation | 15-minute demo, slides, Q&A bank, rehearsals |

After `v1.0.0`, the app got a full UI refresh (one design system, redesigned screens, Inter type, a motion system and a profile photo from Google sign-in), and the documentation moved to PDF.

## How work was organised

- **Hierarchy:** Epic (`EPIC-0XX`) → Task (`[EPIC-0XX] Tn`) → Sub-task (`[EPIC-0XX/Tn] Sn`). Sub-issues roll up to their parents.
- **Board statuses:** Backlog → Ready → In Progress → In Review → Done (and Blocked).
- **Fields:** Priority (P0–P3), Size (XS–L), Epic, Start and Target dates, Milestone.
- **Releases:** each milestone ends with a `Dev → main` PR titled `[M<n>] <Milestone name>` and a tagged release.

See [[Development Workflow]] for the day-to-day process.
