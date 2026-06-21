<div align="center">

# Flutter Projects

**Cross-platform mobile apps built with Flutter and Dart.**

![Framework](https://img.shields.io/badge/Framework-Flutter%203.0+-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%2F%20iOS%20%2F%20Web%20%2F%20Windows-green?style=for-the-badge)

</div>

---

## What is this?

My Flutter projects. Each is a standalone app targeting multiple platforms from a single codebase. Flutter handles Android, iOS, Web, and Windows from one project.

---

## Projects

### N8amat — Music Player App

A music player app with a card-based UI. Displays song cards with cover images and plays audio tracks. The app name N8amat (نغمات) means "melodies" in Arabic.

**Structure:**
```
card_project/
├── lib/
│   └── main.dart        # Entry point, Material app setup
├── assets/
│   ├── assets_music-1.mp3 through music-7.mp3
│   ├── images/          # 7 cover images
│   └── robot.png
├── android/
├── ios/
├── web/
├── windows/
└── pubspec.yaml
```

**UI:** Material Design 3, pink color theme, `AppBar` with music queue icon

---

## Setup

**Requirements:** Flutter SDK 3.0.5 or newer

```bash
git clone https://github.com/Mosyyt/Flutter-projects.git
cd Flutter-projects/card_project
flutter pub get
```

---

## Run

```bash
# Connected Android or iOS device / emulator
flutter run

# Browser
flutter run -d chrome

# Windows
flutter run -d windows
```

**Build:**
```bash
flutter build apk      # Android
flutter build web      # Web
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Flutter 3 | UI framework and cross-platform build |
| Dart 3 | Programming language |
| Material Design 3 | UI components |
