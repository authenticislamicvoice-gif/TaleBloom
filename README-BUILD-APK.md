# TaleBloom Android Cloud Build

This project builds a test-installable Android APK using GitHub Actions. Android Studio is not required on your PC.

## Build the APK
1. Create/sign in to a GitHub account.
2. Create a new repository named `TaleBloom`.
3. Upload the contents of this folder to the repository root (not the containing folder).
4. Open the repository's **Actions** tab.
5. Select **Build TaleBloom Android APK** and press **Run workflow**. A push to `main` also starts a build.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run and download the **TaleBloom-debug-apk** artifact.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
9. Transfer the APK to your Android phone and install it. Android may ask you to allow installation from that file manager/browser.

## Important limitations
- This produces a **debug APK for testing**, not a Play Store release.
- The app currently includes preview/demo story cards. Actual cloud sign-in, publishing and video storage require Firebase configuration and correct Firebase security rules.
- Before the APK build, edit `www/firebase-config.js` with your Firebase web app configuration and set your admin email in `ADMIN_EMAILS`. Also replace the placeholder admin email in the Firestore and Storage rules in your Firebase project.
- The APK will install, but cloud admin publishing will not work until Firebase is configured.
- For a public production release, use a signed release build, review child privacy requirements, and test on real devices.
