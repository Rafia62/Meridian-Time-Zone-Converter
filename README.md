# Meridian: Time Zone Converter

Arch Technologies — Android App Development, Month 2, Task 4.

Convert a local date and time to up to six comparison cities using real time-zone rules.

## Features
- A list of 23 locations (22 cities plus UTC).
- Source location, date, local time, and a Now shortcut.
- Compare up to six other locations with UTC offsets, time differences, local dates, and previous/next-day labels.
- Search/add/remove comparison cities, swap a comparison city into the source, and persist city preferences.
- Handle nonexistent and repeated local times caused by daylight-saving transitions. The earlier repeated time is the default; a swap preserves the original instant.
- No external API required. Results depend on the installed WebView's time-zone database.

## Downloads
- [Complete Android Studio source project](Meridian-Time-Zone-Converter_Source.zip) — download and extract the ZIP before opening it in Android Studio.
- [Android debug APK](Meridian_Time_Zone_Converter.apk) — install on a compatible Android device for testing.

## Android Studio
1. Extract the source ZIP, then open its project root in Android Studio.
2. Install Android SDK Platform 35 and Build-Tools using SDK Manager, and use JDK 17 or later.
3. Wait for Gradle sync (Android Gradle Plugin 8.7.3, Gradle 8.9).
4. Select the app module and run on a device/emulator with Android 8.0 (API 26) or later and an updated Android System WebView. Or build with ./gradlew assembleDebug (Windows: gradlew.bat assembleDebug).
5. The debug build appears at app/build/outputs/apk/debug/app-debug.apk.

## Architecture
The Java MainActivity embeds Android WebView and serves bundled resources from a local HTTPS origin using shouldInterceptRequest. HTML/CSS provide the mobile layout; JavaScript implements behavior and localStorage persistence. All files are packaged inside the APK.

## Browser preview and tests
The exact bundled UI can be previewed with python -m http.server 8000 --directory app/src/main/assets, then open http://localhost:8000. Use a mobile-size viewport. For automated UI tests, install Python Playwright and its Chromium browser (pip install playwright, python -m playwright install chromium), then run python tests/mobile_ui_test.py. Optionally set CHROME_BIN to an installed Chromium executable.
Run node tests/timezone.test.js for seven conversion algorithm tests.
The included screenshots were captured from the working bundled web interface in a mobile-sized Chromium test, not from an Android emulator. Native APK compilation and signing were checked separately.

## Example screen

<img src="time_01_conversion.png" alt="Meridian: Time Zone Converter working mobile interface" width="330">

## Notes
User data and preferences are stored on the device only. Clearing app data removes them. Debug APKs are for testing, not a Play Store release.
