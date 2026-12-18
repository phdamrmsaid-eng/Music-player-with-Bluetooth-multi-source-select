# Speaker Player

Minimal music player (any format Android can decode) with playlists and a speaker switcher.

## Get the APK (no Android Studio needed)
1. Create a free GitHub repository and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab, choose **Build APK**, and press **Run workflow**.
3. When it finishes (about 5 minutes), open the run and download the **SpeakerPlayer-apk** artifact.
4. Unzip it, copy `app-debug.apk` to your phone and install it (allow "install unknown apps").

## Or build locally
Open the folder in Android Studio and press Run, or run `./gradlew assembleDebug`.
The APK is created in `app/build/outputs/apk/debug/`.
