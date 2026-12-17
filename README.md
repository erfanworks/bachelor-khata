# Bachelor Khata

**A shared expense and mess management app for bachelors. I built it with Flutter, GetX, and Firebase.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

I built Bachelor Khata for bachelor households that share living costs. It tracks mess meals, bazar (grocery) expenses, and monthly settlements. Members log expenses. They can see who owes what. Everyone gets notified about updates in real time. It replaces the usual notebook chaos.

## Key Features

- **Shared expense tracking** - log daily bazar and household costs per member
- **Mess/meal management** - meal counts and per-member cost splitting
- **Real-time sync** - Cloud Firestore keeps every member's view up to date
- **Authentication** - Firebase Auth with persistent sessions
- **Notifications** - FCM push notifications plus scheduled local reminders
- **Monthly settlement view** - clear balances so settling up takes minutes

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX |
| Backend | Firebase Auth, Cloud Firestore, Firebase Cloud Messaging |
| Local storage | GetStorage |
| Notifications | flutter_local_notifications |
| UI | Google Fonts, Intl formatting |

## Project Structure

```
lib/
  app/        App configuration and entry wiring
  core/       Shared infrastructure and utilities
  data/       Data layer (models, Firebase services)
  modules/    Feature modules (expenses, meals, members, settlement)
  widgets/    Shared UI widgets
  firebase_options.dart
```

## Getting Started

```bash
git clone https://github.com/erfanworks/bachelor-khata.git
cd bachelor-khata
flutter pub get
flutter run
```

Configure your own Firebase project (Auth + Firestore + FCM) with `flutterfire configure` before running.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer in Dhaka, Bangladesh. I build iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
