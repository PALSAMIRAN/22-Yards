# Cricket Scorer – APK project

## Option A: Build in the cloud (no Android Studio needed)
1. Create a free GitHub account and a new empty repository.
2. Upload ALL files from this folder (keep the .github folder).
3. Open the repo > Actions tab > "Build APK" > Run workflow (it also runs on every push).
4. After ~5 minutes, open the finished run and download the artifact "cricket-scorer-apk" (a zip containing app-debug.apk).
5. Copy app-debug.apk to your Android phone and install it (allow "Install unknown apps" when asked).

## Option B: Build on your computer
Requires Node 18+, Java 17 and Android Studio.
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android      # then Build > Build APK(s)

## Before publishing
- Change "appId" in capacitor.config.json to your own unique id (e.g. com.yourname.cricketscorer).
- Play Store needs a signed release bundle (AAB) – build it in Android Studio via Build > Generate Signed Bundle.
- Edit the app in www/index.html, then run "npx cap sync android".
