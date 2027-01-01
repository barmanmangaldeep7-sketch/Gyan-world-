# Gyan World 1.2
20 offline games, Bengali/English/Hindi, saved XP and best scores. No online mode.

## Build the APK (Flutter + Android SDK required)
    flutter create --platforms=android --org com.yourname .
    flutter pub get
    flutter analyze
    flutter test
    flutter build apk --release
Output: build/app/outputs/flutter-apk/app-release.apk

The release build is debug-signed by default: fine for testing, not for the Play Store.
For release signing, follow docs.flutter.dev/deployment/android
