# Development Workflow

How a change goes from an issue to `main`. The short version lives in [`CONTRIBUTING.md`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/CONTRIBUTING.md).

```mermaid
flowchart LR
    I["Issue on the board<br/>(Ready)"] --> B["Branch off Dev<br/>feature/123-name"]
    B --> C["Commit<br/>Conventional Commits"]
    C --> L["Local gate<br/>assembleDebug testDebugUnitTest lintDebug"]
    L --> P["PR into Dev<br/>(In Review)"]
    P --> R["CI + CodeRabbit<br/>+ 1 approval"]
    R --> D["Merge into Dev<br/>(Done)"]
    D --> M["Milestone PR<br/>Dev → main + release tag"]
```

## Branches

| Branch | Purpose |
|---|---|
| `main` | Released code. Updated by milestone PRs from `Dev`. |
| `Dev` | Integration branch. All work branches start here. |
| `feature/<issue>-short-name` | A feature or task, e.g. `feature/32-repo-conventions` |
| `fix/<issue>-short-name` | A bug fix |

One branch per issue; open the PR against `Dev`.

### Branch protection (`main` and `Dev`)

- A PR with **one approval** is required; stale approvals are dismissed on new pushes.
- Collaborators can't push directly. Force pushes and branch deletion are blocked for everyone.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>
```

- **Types:** `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `build`, `ci`.
- **Scope:** the area touched, e.g. `auth`, `goal`, `sync`, `readme`.
- Imperative mood, under ~72 characters, no trailing period.
- **One commit per area of change** (a layer, a screen, Gradle config, tests, docs), not one per file.

```
feat(auth): add email/password sign-in
fix(goal): correct required-saving recalculation
docs(readme): add overview and firebase setup
```

## Pull requests

The [PR template](https://github.com/PulithThewmika/Fundtrail-android/blob/main/.github/pull_request_template.md) asks for:

- **Summary** and **What's included**;
- **Acceptance criteria**, checked off;
- **Notes for reviewers**;
- **Related issues** (`Closes #task, closes #sub-task`);
- the **Definition of Done**.

Title style follows the board, e.g. `[EPIC-010] T1: Monthly summary use cases`. Stacked work notes `Depends on #n` and is retargeted to `Dev` once its base merges.

## Definition of Done

- [ ] All acceptance criteria on the issue are checked off
- [ ] The branch is up to date with `Dev`, and builds and passes tests locally
- [ ] No unmarked TODOs; deferred work is `TODO(M<n>)`
- [ ] The PR links the issues it closes
- [ ] CodeRabbit comments are addressed or answered
- [ ] At least one approval before merging

## Code review

- **CodeRabbit** reviews every PR into `Dev` and `main` automatically and assigns one human reviewer.
- Reviewers check the [[Architecture]] rules (§3), the [[Architecture Decision Records]] and the [[Data Model]].
- Fix valid findings in one commit per review round and resolve the threads.

## Issues and the board

- **Templates:** [epic](https://github.com/PulithThewmika/Fundtrail-android/blob/main/.github/ISSUE_TEMPLATE/epic.md) (Outcome, Scope, Done when, Tasks), [task](https://github.com/PulithThewmika/Fundtrail-android/blob/main/.github/ISSUE_TEMPLATE/task.md) (Goal, Acceptance criteria, Notes, Parent), [bug](https://github.com/PulithThewmika/Fundtrail-android/blob/main/.github/ISSUE_TEMPLATE/bug.md).
- **Labels:** type (`epic`, `task`, `sub-task`, `feature`, `bug`, `chore`, `docs`, `test`, `infra`, `security`), area (`area:ui`, `area:data`, `area:domain`, `area:firebase`, …), priority (`P0`–`P3`), plus `blocked` and `needs-spec`.
- **Status lifecycle:** start work → *In Progress*; open a PR → *In Review*; merge → *Done*. An epic is Done when all its tasks are.

## Code rules at a glance

- Money is never `Float` or `Double`.
- Transfers are neither income nor expense.
- Room is the read source; writes go to Firestore.
- ViewModels expose an immutable `StateFlow`, hold no `Context`, never use `GlobalScope`.
- Use cases and ViewModels get unit tests, with fakes over mocks.
- Every dependency version lives in `gradle/libs.versions.toml`. No new library without need.
- Firestore rules stay owner-only.

## Changing rules or indexes

`firestore.rules` and `firestore.indexes.json` in the repo are the source of truth. Never edit them in the console; change them in a PR, add a rules test, and the owner deploys after merge (see [[Build and Release]]).
