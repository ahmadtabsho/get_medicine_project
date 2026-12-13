# Get Medicine Project

## Introduction
The **Get Medicine Project** is designed to provide fast and effective access to medications during emergency and disaster situations.

This Flutter application enables users to:
- Request needed medications quickly
- Offer surplus medications to others in need

By connecting people who need medications with those who can provide them, the system ensures that essential supplies reach the right individuals efficiently and reliably.

This approach improves coordination and response during critical situations where timely access to medicine can make a significant difference.

## Features
- Request medications in emergencies
- Share available medications with others
- User-friendly and fast interface
- Designed for crisis and disaster scenarios

## Tech stack

- **Flutter / Dart** for the app
- **Firebase Authentication** and **Cloud Firestore** for accounts, medicines and requests
- **OpenRouteService** for address lookup and driving distance between donor and requester

## Run it

```bash
flutter pub get
flutter run
```

The project was built with Dart 2.19. To use your own backend, create a Firebase project and run `flutterfire configure`, and set your own OpenRouteService key in `lib/distance_service.dart`.

## Presentation

For a detailed overview of the project, please view our [Canva Presentation](https://www.canva.com/design/DAFlFiXYqN8/hZmq86qUvrkSW7sP5jR8JA/edit?utm_content=DAFlFiXYqN8&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton).
