# UX and Wireframes

How the app is laid out, how you move between screens, and the Figma wireframes for every core flow.

**Sources:** [`Docs/ux/screens.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/ux/screens.pdf) (screen inventory and navigation map) and [`Docs/wireframes/`](https://github.com/PulithThewmika/Fundtrail-android/tree/main/Docs/wireframes) (S1–S6 wireframe documents and Figma frames).

## Navigation principles

- **Five bottom-navigation tabs:** Insights (start), History, Income, Goal, More. Less frequent areas live under More so the bar never grows.
- **Single activity**, Navigation Compose with typed routes, an auth graph and a main graph.
- **Entry forms return** to the screen that opened them.
- **Notifications deep-link** straight to the relevant screen (daily reminder → quick add; overdue invoice → project detail).

## Navigation map

```mermaid
flowchart LR
    NAV{{"Bottom navigation"}}
    NAV ==> INS["Insights<br/>START"]
    NAV ==> HIS["History"]
    NAV ==> INC["Income"]
    NAV ==> GOL["Goal"]
    NAV ==> MOR["More"]

    INS -->|FAB| QA["Quick add"]
    INS -->|Pending item| DC(["Confirm pending"])
    INS -->|Goal card| GOL
    HIS -->|Tap row| QA
    HIS --> DF(["Filter sheet"])
    INC -->|Record income| RI["Record income"]
    INC -->|Projects| PRJ["Freelance projects"]
    PRJ --> PD["Project detail"]
    PD -->|Mark received| DC
    GOL -->|Create / edit| GE["Goal edit"]
    GOL -->|Infeasible| OFF(["Adjustment offers"])
    MOR --> REC["Recurring costs"]
    MOR --> ACC["Accounts"]
    MOR --> CAT["Categories"]
    MOR --> SET["Settings"]
    SET --> DEL(["Delete account"])
    N1(("Daily reminder")) -.-> QA
    N2(("Overdue invoice")) -.-> PD
```

## Screen inventory

| ID | Screen | Purpose |
|---|---|---|
| SCR-01 | Sign in | Let a returning user in (email/password, Google) |
| SCR-02 | Sign up | Create an account |
| SCR-03 | Forgot password | Request a reset email |
| SCR-04 | Onboarding | Goal, accounts and income estimate in three skippable steps |
| SCR-10 | Insights (start tab) | Answer "where do I stand?" the moment the app opens |
| SCR-11 | History | Find, check and correct any past record |
| SCR-12 | Income | What has arrived against what is expected |
| SCR-13 | Goal | Feasibility of the active goal, without judgement |
| SCR-14 | More | Recurring costs, accounts, categories, settings |
| SCR-20 | Quick-add expense | Log a spend in seconds |
| SCR-21 | Record income | Received money from any source and currency |
| SCR-22 | Record transfer | Move money between own accounts |
| SCR-30–33 | Income sources, projects, project detail, project edit | Freelance and income set-up |
| SCR-40–41 | Goal edit, goal history | Create or change the goal; see its revisions |
| SCR-50–51 | Recurring costs, recurring edit | Templates and due items |
| SCR-52–54 | Accounts, categories, settings | Pots, categories, preferences and data |
| DLG-01 | Confirm pending item | Turn an `EXPECTED` item into `ACTUAL` |
| DLG-05 | Goal adjustment offers | New deadline or reduced target |
| DLG-06 | Subscription review | "Still using this?" every 90 days |
| DLG-09 | Delete account | Irreversible delete, in plain language |
| DLG-10 | Confirm sign-out | Warns when changes haven't synced yet |

---

## S1 · Insights

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S1-1-insights.png" width="300" alt="Insights, populated">

The start screen: month switcher, received / spent / saved, the goal card, the committed vs discretionary split and ranked categories.

## S2 · Quick add

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S2-1-default.png" width="200"><br><sub>Default</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S2-2-saved.png" width="200"><br><sub>After saving</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S2-3-more-options.png" width="200"><br><sub>More options</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S2-4-validation.png" width="200"><br><sub>Validation and offline</sub></td>
  </tr>
</table>

Amount focused with the numeric keypad; category chips ordered by recent use; the goal-cost hint under the amount; optional fields hidden behind *More options*.

## S3 · Goal detail

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-1-default.png" width="200"><br><sub>Default</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-2-what-if.png" width="200"><br><sub>What-if moved</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-3-infeasible.png" width="200"><br><sub>Infeasible goal</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S3-4-no-goal.png" width="200"><br><sub>No goal yet</sub></td>
  </tr>
</table>

## S4 · Income and invoices

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-1-income.png" width="200"><br><sub>Income</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-2-income-source-edit.png" width="200"><br><sub>Income source edit</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-3-freelance-projects.png" width="200"><br><sub>Freelance projects</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-4-project-detail.png" width="200"><br><sub>Project detail</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-5-project-edit.png" width="200"><br><sub>Project edit</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-6-confirm-received.png" width="200"><br><sub>Confirm received</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S4-8-flow.png" alt="Income and invoices flow">

## S5 · Goal setup

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S5-1-goal-edit.png" width="200"><br><sub>Goal edit</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S5-4-adjustment-offers.png" width="200"><br><sub>Adjustment offers</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S5-5-goal-history.png" width="200"><br><sub>Goal history</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S5-6-flow.png" alt="Goal flow">

## S6 · Insights and recurring

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-1-insights.png" width="200"><br><sub>Insights with trends</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-1b-trends.png" width="200"><br><sub>Trends detail</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-2-category-breakdown.png" width="200"><br><sub>Category breakdown</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-3-empty.png" width="200"><br><sub>Empty state</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-4-recurring-costs.png" width="200"><br><sub>Recurring costs</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-4b-recurring-history.png" width="200"><br><sub>Expected vs actual</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-5-recurring-edit.png" width="200"><br><sub>Recurring edit</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-6-subscription-review.png" width="200"><br><sub>Subscription review</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/Docs/wireframes/figma/S6-7-flow.png" alt="Insights and recurring flow">

## Wireframe documents

| Document | Covers |
|---|---|
| [Wireframe S1 Dashboard.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S1%20Dashboard.pdf) | Insights / dashboard |
| [Wireframe S2 Quick-add.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S2%20Quick-add.pdf) | Quick add |
| [Wireframe S3 Goal detail.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S3%20Goal%20detail.pdf) | Goal detail |
| [Wireframe S4 Income and invoices.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S4%20Income%20and%20invoices.pdf) | Income and invoices |
| [Wireframe S5 Goal setup.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S5%20Goal%20setup.pdf) | Goal setup |
| [Wireframe S6 Insights and recurring.pdf](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/Wireframe%20S6%20Insights%20and%20recurring.pdf) | Insights and recurring |
| [failure-causes.md](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/wireframes/failure-causes.md) | How each wireframe answers a scenario failure cause |
