# Calculator: Android app

The calculator lives in `www/index.html`. Capacitor wraps it in an Android app that works offline.

## One-time setup
1. Install Node.js (nodejs.org) and Android Studio (developer.android.com/studio).
2. Unzip this folder and open a terminal inside it.

## Build
```
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync
npx cap open android
```

## Make the APK (in Android Studio)
Build > Build Bundle(s) / APK(s) > Build APK(s).
When it finishes, click "locate". The file is `app-debug.apk`.

## Install on your phone
- Send `app-debug.apk` to the phone (cable, email, or cloud drive), open it, and allow "install from unknown sources" when asked.
- Or turn on USB debugging, plug the phone in, and press Run in Android Studio.

## Later
- Change the calculator: edit `www/index.html`, then run `npx cap sync` and rebuild.
- Change the name or package ID: edit `capacitor.config.json` before `npx cap add android`.
- Google Play needs a signed release bundle and a developer account; the debug APK is fine for personal use.

## Build the APK without Android Studio (GitHub)
1. Make a free account at github.com and create a new repository (for example `calculator-app`).
2. Upload everything from this folder, including the hidden `.github` folder. If `.github` won't upload, choose "Add file > Create new file" on GitHub, type `.github/workflows/build-apk.yml` as the name, and paste in the contents of that file.
3. Open the repository's Actions tab. The "Build Android APK" job starts by itself after the upload. If it doesn't, open it and press "Run workflow".
4. After about 5 to 8 minutes, open the finished run, scroll to Artifacts, and download `calculator-apk`.
5. Unzip it to get `app-debug.apk`, send it to your phone, open it, and allow installs from unknown sources.

GitHub keeps the download for 90 days. Edit `www/index.html` and upload it again to build a new version.
