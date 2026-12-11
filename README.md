# Pictotxt

Pictotxt is a Flutter application that converts images and camera captures into editable text. It includes live OCR scanning, text-to-speech playback and audio export, text file saving, Firebase authentication, and a basic user profile stored in Cloud Firestore.

## Features

- **Image-to-text:** Select an image from the device gallery and extract Latin text with Google ML Kit.
- **Camera OCR:** Capture a photo and convert the recognized text.
- **Automatic text extraction:** Scan text continuously through a live camera view.
- **Text-to-speech:** Listen to extracted or manually entered text.
- **Audio and text export:** Save recognized text as a file or synthesize it to an MP3.
- **OCR history:** Review previously detected text during a scanning session.
- **Firebase authentication:** Sign up, log in, and log out with email and password.
- **User profiles:** Store profile details and an optional profile photo with Firestore and Firebase Storage.

## Tech Stack

- Flutter and Dart
- Firebase Core, Authentication, Cloud Firestore, and Firebase Storage
- Google ML Kit Text Recognition
- flutter_scalable_ocr
- flutter_tts
- image_picker and file_picker
- permission_handler and path_provider

## Prerequisites

- Flutter SDK 3.x
- Dart 3.3 or later
- Android Studio or another configured Flutter development environment
- A physical device or emulator
- A Firebase project

## Firebase Setup

The app initializes Firebase through `lib/firebase_options.dart`.

1. Install the FlutterFire CLI:

   ```bash
   dart pub global activate flutterfire_cli
   ```

2. Sign in to Firebase and configure the app:

   ```bash
   firebase login
   flutterfire configure
   ```

3. Enable **Email/Password** authentication in Firebase Authentication.

4. Create a Cloud Firestore database and a Firebase Storage bucket.

5. Add appropriate Firestore and Storage security rules before using the app.

The generated `firebase_options.dart` file should contain the configuration for the platforms you select.

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Amish05/Image-To-text.git
cd Image-To-text
```

Install dependencies:

```bash
flutter pub get
```

Run the app:

```bash
flutter run
```

## Platform Notes

- **Android:** Camera, gallery, text recognition, and storage features require the relevant runtime permissions.
- **iOS:** Camera and photo-library usage strings must be set in `ios/Runner/Info.plist`.
- **Web and desktop:** Firebase and plugin support vary. Android is the primary target for the camera and on-device ML Kit features.

## Project Structure

```text
lib/
├── account/
│   ├── login.dart
│   └── signup.dart
├── cameraimgtotxt.dart
├── home.dart
├── imagetotxt.dart
├── main.dart
├── ocr.dart
├── ocrhistory.dart
├── savetxtfile.dart
├── spalsh.dart
└── texttospeech.dart
```

## Development

Analyze the source code:

```bash
flutter analyze
```

Run the widget test:

```bash
flutter test
```

## License

No license has been specified for this repository.
