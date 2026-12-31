# Velocity Driftz 2 — Android APK project

This project wraps your supplied `index.html` game in a fullscreen Android WebView.

## Build on GitHub
1. Upload every file and folder in this project to the root of a GitHub repository.
2. Keep `.github/workflows/build.yml` at that exact path.
3. Commit/push to the `main` branch.
4. Open the repository's **Actions** tab and wait for **Build Velocity Driftz 2 APK** to finish.
5. Open the successful run and download the **Velocity-Driftz-2-APK** artifact.
6. Extract the downloaded ZIP to get `app-debug.apk`.

You can also start it manually from Actions → Build Velocity Driftz 2 APK → Run workflow.

## Notes
- The workflow downloads Three.js because your HTML references `three.min.js`.
- Google Fonts and any other external URLs in the HTML need internet access.
- The generated APK is a debug APK for testing, not a Play Store release-signed APK.
