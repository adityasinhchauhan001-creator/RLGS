RLGS — Android app project
App name: RLGS
Launcher icon: simple gold letter R on a dark background.

BUILD THE APK USING ONLY YOUR PHONE (no computer required):
1. Sign in to GitHub in your phone browser and create a new empty repository named RLGS.
2. Upload the contents of this ZIP into the repository (upload the files/folders inside the ZIP, not the ZIP itself).
3. Open the repository's Actions tab.
4. Select "Build RLGS APK" and tap "Run workflow".
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, find Artifacts, and download "RLGS-debug-APK".
7. Extract the downloaded artifact ZIP; inside is app-debug.apk.
8. Tap the APK to install. Android may ask you to allow installation from your browser/files app.

NOTES:
- This is a debug APK for personal installation, not a Play Store release.
- The app stores its data locally on this phone's WebView storage. Back up/export data from inside the app where supported before clearing app data or uninstalling.
- The HTML app's existing features are embedded as-is. This Android wrapper enables JavaScript, local storage, file picking, and opens SMS/call/WhatsApp/UPI links in their respective apps where installed.
- Notifications, scheduled background reminders, cloud sync, and a signed Play Store release are not added by this wrapper.
