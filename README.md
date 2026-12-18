# Al Maqal University - Flutter Login UI

A simple Arabic, right-to-left Flutter login screen concept for a university assignment.

## Included
- University-branded header (placeholder emblem)
- Email and password fields
- Password visibility toggle
- Basic form validation
- Demo-only login feedback (no backend / no real authentication)

## Build an APK
1. Install Flutter SDK and Android Studio (Android SDK).
2. Extract this folder.
3. Open a terminal in this folder and run:
   ```bash
   flutter pub get
   flutter build apk --release
   ```
4. The APK will be generated at:
   `build/app/outputs/flutter-apk/app-release.apk`

To create the missing Android/iOS platform folders if needed, run `flutter create .` in this folder first.

Note: This environment does not have the Flutter SDK installed, so an APK could not be compiled here. The project source is provided and ready to build in a Flutter environment.
