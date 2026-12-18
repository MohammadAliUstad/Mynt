<div align="center">

<h1>Mynt</h1>

</div>

---

## Overview

Mynt keeps all your money in one place: what you spend and earn, money you lend and borrow, bills you split with friends and the payments that repeat every month. Add things by hand, or tell June, Mynt's AI assistant, by typing or speaking, and she logs it for you or answers questions about your money.

Mynt never connects to your bank, cards or UPI apps and never reads your messages. Your records are kept on your phone and backed up to your account, so you can restore them on any device.

---

## ✨ Key Features

### Track Your Money
- **Spending & Income:** Title, amount, currency, category, date, place and notes.
- **Lent & Borrowed:** Keep tabs on who owes whom, with repayments along the way.
- **Treats:** Things you paid for someone else, or they paid for you.
- **Split Bills:** Who paid, each person's share, and which bills are settled.
- **Recurring Payments:** Subscriptions and bills that repeat, logged on schedule.
- **Your Categories & Budget:** Your own categories, currency and a monthly budget.

### June, Your Assistant
- **Talk or Type:** Say "spent 250 on lunch with Rahul" and June logs it.
- **Ask About Your Money:** "How much did I spend on food this month?" gets a straight answer.
- **Read Aloud:** June can speak her replies.
- **Settle Up Messages:** June writes a friendly message to send when it's time to settle a split.

### Insights
- **Where Your Money Goes:** Spending by category and over time.
- **Budget Progress:** How much of the month's budget is left.

### Accounts & Your Data
- **Sign In:** Email and password, or Google.
- **Cloud Backup:** Records live on your device and are backed up to your account.
- **Plans:** Optional subscriptions for more June, through Google Play.
- **Guided Tutorial:** A short walkthrough on first launch.

---

## Technical Architecture

Mynt is a modular Android app, with June's AI running in Firebase Cloud Functions.

```text
Language:             Kotlin
UI Framework:         Jetpack Compose (Material 3)
Architecture:         MVVM, modular (app, domain, database, theme)
Dependency Injection: Koin
Local Database:       Room
Backend Services:     Firebase (Auth, Firestore, Functions, Analytics, Crashlytics)
AI:                   Gemini, through Cloud Functions
Concurrency:          Kotlin Coroutines & Flow
Animations:           Lottie
In-App Purchases:     Google Play Billing
Min / Target SDK:     24 (Android 7.0) / 37
```

### Project Layout

```text
app/        Screens, ViewModels, June's voice and chat, billing, sync
domain/     Models and business logic
database/   Room entities and DAOs
theme/      Theme, design tokens and shared components
functions/  Firebase Cloud Functions: June's answers, voice transcription, spoken replies and plans
```

### Tech Stack

* **Kotlin** - Modern, concise, and safe programming language.
* **Jetpack Compose** - Declarative UI toolkit for building native Android interfaces.
* **Material 3** - Latest Material Design system for beautiful, accessible UIs.
* **MVVM Architecture** - Separation of concerns for maintainable code.
* **Room Database** - Your records, stored on the phone.
* **Koin** - Lightweight dependency injection.
* **Firebase** - Sign-in, cloud backup, Cloud Functions for June, plus usage analytics and crash reporting.
* **Gemini** - Understands what you tell June and answers your questions. The key stays on the server.
* **Coroutines & Flow** - Asynchronous programming made simple.
* **Lottie** - Animated icons throughout the app.
* **Google Play Billing** - Optional subscriptions.
* **Timber** - Logging.

---

## 📄 License

Copyright © Yugen Tech. All rights reserved. The source code is private and is not included in this repository.

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Mynt/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Mynt is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
