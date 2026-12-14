# GobExpress

A Flutter mobile app (Android and iOS) that wraps the GobExpress parcel service website in a native WebView shell.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-informational)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/gobexpress)

## What it does

The app loads `https://gobexpress.com/` inside an in-app browser so customers can use the service from an installable mobile app. The Flutter layer handles the native pieces: app shell, launcher icon, Android hardware back-button navigation through web history, and an offline screen.

This is a thin client by design. The business logic lives on the website, not in this repository.

## Features

- Full-screen `InAppWebView` pointed at the GobExpress site
- Android back button navigates back through web history before exiting the app
- App icon generation configured with `flutter_launcher_icons`
- A "no internet" screen is included in the source; the connectivity gate in `app.dart` is currently commented out
- Android release signing configured to read a local `key.properties` file
- `device_preview` enabled in non-release builds for checking screen sizes

## Architecture

```mermaid
flowchart LR
    U["User"] --> A["Flutter app<br/>MyApp (MaterialApp)"]
    A --> H["MyHomePage"]
    H --> W["InAppWebView"]
    W -->|"loads"| S["gobexpress.com"]
    U -->|"Android back button"| H
    H -->|"canGoBack? goBack : exit"| W
    A -.->|"currently disabled"| N["NoInternetPage"]
```

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Flutter (Dart SDK `>=3.3.0 <4.0.0`) |
| Web content | `flutter_inappwebview` ^5.8.0 |
| Connectivity | `internet_connection_checker_plus` ^2.1.0 |
| Utilities | `url_launcher`, `cupertino_icons` |
| Dev tooling | `device_preview`, `flutter_launcher_icons`, `flutter_lints` |

## Project structure

```text
lib/
├── main.dart                         # entry point (DevicePreview in non-release builds)
└── src/
    ├── app.dart                      # MaterialApp and connectivity check
    ├── Config/                       # AppConstants (title, site URL), AppAssets
    ├── domain/AppConnectivity.dart   # connectivity helper (not wired in)
    └── presentation/
        ├── WebView/MyHomePage.dart   # WebView + back navigation
        └── NoInternet/               # offline screen
assets/                               # logo and offline illustration
android/  ios/  web/  ...             # standard Flutter platform folders
```

## Getting started

Prerequisites: the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3.3 or newer) and an Android or iOS device/emulator.

```bash
git clone https://github.com/Syf-Almjd/gobexpress.git
cd gobexpress
flutter pub get
flutter run
```

`flutter pub get` and `flutter analyze lib` were run against this repository (Flutter 3.38.5) with no errors, only lint infos. The app was not launched on a device for this write-up.

### Release builds (Android)

`android/app/build.gradle` reads signing details from `android/key.properties`, which is not in the repository. Create your own upload keystore and `key.properties` before running `flutter build appbundle`. An earlier upload keystore was once committed here; treat it as compromised and do not reuse it.

To point the app at a different site, change `appUrl` in `lib/src/Config/AppConstants.dart`.

## Status

Small, working-shell project (version 1.0.0+1). Not published as a library. The dependency versions date from spring 2024.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
