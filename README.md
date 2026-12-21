# KINGLESS ZENKAI — Android project

A native Android WebView shell around an offline-first workout app. User data is stored locally on the device using browser localStorage.

## Build the APK
This environment did not include the Android SDK or Gradle, so an APK could not be compiled here. The included GitHub Actions workflow builds it for you:
1. Create a new GitHub repository and upload the contents of this folder.
2. Open **Actions** and run **Build Android APK** (or push to `main`).
3. Download the `KINGLESS-ZENKAI-debug-apk` artifact from the completed workflow.
4. Extract `app-debug.apk` and install it on your Android phone. You may need to allow installs from that source.

For a release APK suitable for wider distribution, create a signing key and configure Android signing; the debug APK is for personal testing.

## App features
- Weekly bodyweight missions with completion checkboxes and XP
- Profile: Kingless, age 19, 179 cm, 67 kg, advanced, home/no equipment
- Progress measurements and dated check-ins
- Protein intake tracker
- Rest timer
- Offline local persistence
