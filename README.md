# favorite_places

A new Flutter project designed to help you manage and explore your favorite places. Whether you're planning a trip or just want to keep track of interesting locations, this app has got you covered!

## Table of Contents
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Testing](#testing)
- [Limitations](#limitations)
- [License](#license)

## Features

### Place Management
- **Add Places**: Easily add new places with details like name, description, and location.
- **View Details**: Get detailed information about each place you've added.
- **List Places**: Browse through a list of all your favorite places.

### Location Input
- **Geolocation Support**: Automatically capture the current location when adding a new place.
- **Manual Entry**: Manually enter the address if geolocation is not available.

### Image Upload
- **Upload Images**: Add photos to enhance the details of each place.

## How It Works

The `favorite_places` app is built using Flutter, a popular framework for building natively compiled applications for mobile, web, and desktop from a single codebase. The architecture is designed to be modular and extensible, making it easy to add new features in the future.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Flutter** | Cross-platform app development framework. |
| **Dart** | Programming language for Flutter applications. |
| **Firebase** | Backend services including Firestore for data storage and authentication. |
| **Geolocator** | Plugin to get the current location of the device. |
| **Image Picker** | Plugin to pick images from the gallery or camera. |

## Requirements

- **Flutter SDK**: Ensure you have Flutter installed on your machine.
- **Android Studio / Xcode**: For building and running the app on Android and iOS platforms.

## Installation

To get started with `favorite_places`, follow these steps:

1. Clone the repository:
   ```sh
   git clone https://github.com/PartORG/favorite_places_Flutter.git
   ```

2. Navigate to the project directory:
   ```sh
   cd favorite_places_Flutter
   ```

3. Install dependencies:
   ```sh
   flutter pub get
   ```

4. Run the app on an emulator or physical device:
   - For Android:
     ```sh
     flutter run
     ```
   - For iOS:
     ```sh
     flutter run
     ```

## Configuration

### Environment Variables

No environment variables are required for this project.

### Configuration Files

- **pubspec.yaml**: Contains project dependencies and configurations.
- **android/app/src/main/AndroidManifest.xml**: Android-specific configuration.
- **ios/Runner.xcodeproj/project.pbxproj**: iOS-specific configuration.

## Quick Start

1. Open the project in your preferred IDE (e.g., Android Studio, VSCode).
2. Run `flutter pub get` to install dependencies.
3. Connect an emulator or physical device and run the app using `flutter run`.

## Usage

### Adding a Place
1. Navigate to the "Add Place" screen.
2. Enter details like name, description, and location.
3. Optionally, upload images.
4. Save the place.

### Viewing Places
1. Go to the "Places" screen.
2. Browse through your list of favorite places.
3. Tap on a place to view its details.

## Project Structure

```
favorite_places/
├── android/
│   ├── app/
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/example/favorite_places/
│   │       │   │   └── MainActivity.kt
│   │       │   ├── res/
│   │       │   └── AndroidManifest.xml
│   │       └── profile/
│   │           └── AndroidManifest.xml
│   ├── build.gradle
│   ├── gradle.properties
│   └── gradlew
├── ios/
│   ├── Runner.xcodeproj/
│   │   ├── project.pbxproj
│   │   └── project.xcworkspace/
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── Assets.xcassets/
│   │   └── Info.plist
│   └── Flutter/
│       ├── Flutter-Debug.xcconfig
│       └── Flutter-Release.xcconfig
├── lib/
│   ├── main.dart
│   ├── models/
│   │   └── place.dart
│   ├── providers/
│   │   └── user_places.dart
│   ├── screens/
│   │   ├── add_place.dart
│   │   ├── place_detail.dart
│   │   └── places.dart
│   └── widgets/
│       ├── image_input.dart
│       ├── location_input.dart
│       └── places_list.dart
├── macos/
│   ├── Runner.xcodeproj/
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── Assets.xcassets/
│   │   └── Info.plist
│   └── Flutter/
│       ├── Flutter-Debug.xcconfig
│       └── Flutter-Release.xcconfig
├── test/
│   └── widget_test.dart
├── web/
│   ├── favicon.png
│   ├── icons/
│   │   ├── Icon-192.png
│   │   ├── Icon-512.png
│   │   ├── Icon-maskable-192.png
│   │   └── Icon-maskable-512.png
│   ├── index.html
│   └── manifest.json
├── linux/
│   ├── CMakeLists.txt
│   ├── flutter/
│   │   └── CMakeLists.txt
│   ├── main.cc
│   ├── my_application.cc
│   └── my_application.h
├── macos/
│   ├── CMakeLists.txt
│   ├── flutter/
│   │   └── CMakeLists.txt
│   ├── main.cc
│   ├── my_application.cc
│   └── my_application.h
└── windows/
    ├── CMakeLists.txt
    ├── flutter/
    │   └── CMakeLists.txt
    ├── main.cpp
    ├── runner/
    │   ├── CMakeLists.txt
    │   ├── Runner.rc
    │   ├── flutter_window.cpp
    │   ├── flutter_window.h
    │   ├── resource.h
    │   ├── resources/
    │   └── utils.cpp
    └── utils.h
```

## Development

The project is open-source and contributions are welcome. If you find a bug or have an idea for a new feature, please open an issue or submit a pull request.

## Testing

Unit tests are included in the `test` directory. To run the tests:

```sh
flutter test
```

## Limitations

- **Offline Support**: The app requires internet access to fetch location data and upload images.
- **Platform-Specific Features**: Some features may not be available on all platforms (e.g., geolocation on iOS).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Feel free to explore and contribute to `favorite_places`!