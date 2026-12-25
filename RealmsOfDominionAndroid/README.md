# Realms of Dominion — Android Studio starter project

This project wraps the existing HTML/JavaScript game in a local Android WebView.
It is intended as an offline installable Android app prototype.

## Included
- The latest supplied game HTML bundled as `app/src/main/assets/game.html`
- Kotlin WebView activity
- JavaScript and DOM storage enabled (for local game logic and localStorage saves)
- Custom launcher icon artwork in Android mipmap folders
- No network permission requested; the game loads from local app assets

## Open and run
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish; use JDK 17.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press Run.

## Build an installable APK
In Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
The debug APK can be installed for testing. For release distribution, create a signed build.

## Prepare for Google Play
For Play Store release, use **Build > Generate Signed Bundle / APK > Android App Bundle (AAB)**.
You still need to configure Play Console, signing, store listing, screenshots, privacy/data declarations,
content rating, and test/review requirements. Check current Play Console rules before publishing.

## Project settings
- Application ID: `com.realms.dominion` (change before public release if desired)
- Version: 1.0 (versionCode 1)
- minSdk: 23
- compile/target SDK: 35

## Notes
- This is a starter Android Studio project, not a prebuilt APK or AAB.
- The HTML game was copied as-is; Android packaging does not validate game behavior.
- Back button is intentionally disabled in this starter to avoid accidental exit.
