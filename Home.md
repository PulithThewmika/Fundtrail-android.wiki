<div align="center">

<img src="https://github.com/user-attachments/assets/350e0d8a-6be5-44df-b7da-678b47feb843#gh-light-mode-only" alt="FundTrail logo" width="240">
<img src="https://github.com/user-attachments/assets/924dc45a-9aca-46a3-91be-2c0ad859f644#gh-dark-mode-only" alt="FundTrail logo" width="240">

**Know where your money goes, whatever way it comes in.**

<img src="https://img.shields.io/badge/release-v1.0.0-0B6E4F?style=for-the-badge" alt="Release v1.0.0">
<img src="https://img.shields.io/badge/status-complete-0B6E4F?style=for-the-badge" alt="Status: complete">
<img src="https://img.shields.io/badge/minSdk-26-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="minSdk 26">
<img src="https://img.shields.io/github/actions/workflow/status/PulithThewmika/Fundtrail-android/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI" alt="CI">

<img src="https://skillicons.dev/icons?i=kotlin,androidstudio,firebase,gradle,githubactions,nodejs&perline=6" alt="Kotlin, Android Studio, Firebase, Gradle, GitHub Actions, Node.js">

</div>

---

Welcome to the **FundTrail** wiki. FundTrail is an Android personal finance tracker for people with irregular, multi-source income: salary, freelance invoices, USD ad revenue and crypto. Logging an entry takes seconds, it works offline, and the dashboard shows straight away how today's spending moves your savings goal.

This wiki is the long-form companion to the [README](https://github.com/PulithThewmika/Fundtrail-android#readme). It explains **why** the app is built the way it is, **how** each part works, and **where** the source documents live.

## Demo

https://github.com/user-attachments/assets/d57ece8d-14c4-47fa-8241-902a94e24962

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/bg_welcome_track.jpg" width="230" alt="Track every source"><br><sub>Track every income source</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/bg_welcome_safe.jpg" width="230" alt="Know what is safe to spend"><br><sub>Know what is safe to spend</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/PulithThewmika/Fundtrail-android/main/app/src/main/res/drawable-nodpi/bg_welcome_goal.jpg" width="230" alt="Reach your goal"><br><sub>Make the goal feel real</sub></td>
  </tr>
</table>
<p align="center"><sub>The three welcome-intro images shipped in the app.</sub></p>

## Start here

| If you want to… | Read |
|---|---|
| Build and run the app | [[Getting Started]] |
| Understand the problem it solves | [[Product Vision and Persona]] |
| See what it must do and the rules it follows | [[Requirements]] |
| Take a tour of every feature | [[Features]] |
| See the screens and wireframes | [[UX and Wireframes]] |
| Learn how the code is organised | [[Architecture]] |
| Look up a Firestore field | [[Data Model]] |
| Understand offline support | [[Offline and Sync]] |
| Read why a decision was made | [[Architecture Decision Records]] |
| Check how it was tested | [[Testing and Quality]] |
| Contribute a change | [[Development Workflow]] |
| Ship a release | [[Build and Release]] |
| See how the project unfolded | [[Project History]] |

## Feature deep dives

[[Savings Goal]] · [[Multi Currency]] · [[Income and Invoices]] · [[Recurring Costs]] · [[Insights]] · [[Safe to Spend]] · [[Security]]

## At a glance

| | |
|---|---|
| **Platform** | Android 8.0 (API 26) and up, phones in portrait |
| **Language & UI** | Kotlin, Jetpack Compose, Material 3 |
| **Architecture** | MVVM with a pure-Kotlin use-case layer, Hilt DI |
| **Data** | Cloud Firestore as the source of truth, Room as the offline read mirror |
| **Auth** | Firebase Authentication: email/password and Google sign-in |
| **Money** | `Long` minor units, LKR value locked at entry, never `Float` or `Double` |
| **Quality** | CI on every PR, 94 unit-test classes, Firestore rules tests, CodeRabbit review |
| **Release** | `v1.0.0`, signed APK, 2026-11-05 |

## Team

| | |
|---|---|
| [@PulithThewmika](https://github.com/PulithThewmika) | Project lead, developer |
| [@Jayaru2003](https://github.com/Jayaru2003) | Developer |
| [@kaveen20030408](https://github.com/kaveen20030408) | Developer |
