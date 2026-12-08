# Flutter To-Do

**A clean to-do list with swipe-to-delete, built with Flutter and Material 3.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3-0175C2?style=flat-square&logo=dart&logoColor=white)
![Material 3](https://img.shields.io/badge/Material_3-757575?style=flat-square&logo=materialdesign&logoColor=white)

---

## Overview

A minimal task list built to practise list state, text input and gestures in Flutter.

## Features

- **Add tasks** from the text field, with the send button or the **Add** button.
- **Swipe to delete** any task.
- **Numbered task cards** and an empty-state message.
- **Material 3** colours throughout.

## Tech stack

| Layer | Technology |
|---|---|
| UI | Flutter, Material 3 |
| State | `StatefulWidget`, `setState` |
| Input | `TextEditingController` |
| Lists & gestures | `ListView.separated`, `Dismissible` |

## Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart 3.8+

### Installation

```bash
git clone https://github.com/ArrowBytes/flutter-todo.git
cd flutter-todo
flutter pub get
flutter run
```

Runs on Android, iOS, web and desktop.

## Project structure

```
lib/main.dart          the whole app
test/widget_test.dart  widget test scaffold
```

---

<sub>Built by <a href="https://github.com/ArrowBytes">Pramath Ram</a> · <a href="https://linkedin.com/in/pramathram">LinkedIn</a> · <a href="mailto:rampramath@gmail.com">Email</a></sub>
