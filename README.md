# Home Screen Glass Theme V2.0

Editable native Android launcher project for Vivo V20 / Android-based Funtouch OS.

## V2.0 features
- Dark glass-style launcher UI
- Clock and date
- App drawer with live search
- 3 / 4 / 5 column app grid
- Adjustable glass card transparency
- Battery percentage, approximate RAM and internal-storage dashboard
- Quick-access shortcuts to Wi-Fi, Bluetooth, Display, Sound and Android Settings
- Wallpaper settings shortcut
- Tap app to launch; long-press for App information / Open

## Build APK
1. Install Android Studio and JDK 17 on a Windows, macOS or Linux computer.
2. Extract this ZIP.
3. Open the extracted `HomeScreenGlassThemeV2` folder in Android Studio.
4. Wait for Gradle Sync. Install Android SDK Platform 35 if requested.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Install on Vivo V20
1. Copy `app-debug.apk` to the phone.
2. Open it from File Manager and permit installation from that source if Android asks.
3. Install, press Home, then choose Home Screen Glass Theme.
4. To change back: Settings > Apps / Default apps > Home app (menu names can vary).

## Important safe-permissions note
This is a standard launcher and does not need root. Quick-access controls open Android settings pages; they do not secretly toggle protected Wi-Fi/Bluetooth or change system settings. RAM and storage figures are approximate. The storage figures are based on the app's accessible internal files area and may not equal all device storage on every Android build. No notification access, accessibility service, overlay, or broad package visibility permission is requested.

## Compatibility
Configured for compileSdk 35, targetSdk 35 and minSdk 23. Test on the target Vivo device before making it the permanent default launcher. This source project has not been compiled in this environment; build it in Android Studio.

## Build using only an Android phone (GitHub Actions)
This project includes `.github/workflows/android.yml` for cloud APK builds.
1. In your phone browser, create a new GitHub repository.
2. Upload the *contents* of this project folder (including the hidden `.github/workflows/android.yml` file) to the repository. If the mobile upload UI cannot upload folders or hidden files, use GitHub's web editor to create `.github/workflows/android.yml` and paste the workflow from this project.
3. Open the repository's Actions tab and run **Build Android APK** (or wait for the first push build).
4. Open the completed workflow run, find **Artifacts**, and download `HomeScreenGlassTheme-V2-debug`.
5. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.
6. Install the APK on the Vivo phone. GitHub account and internet access are required. GitHub Actions free usage limits may apply.
