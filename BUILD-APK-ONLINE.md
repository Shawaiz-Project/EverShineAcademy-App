# Build the Evershine Academy APK Online

You do **not** need Android Studio, Java, Gradle, or an Android SDK on your computer.
GitHub's online server builds the APK for you.

## First-time steps

1. Open `https://github.com/` and sign in or create a free account.
2. Select **New repository**.
3. Repository name: `evershine-academy-app`.
4. Choose **Private**.
5. Do not add a README or `.gitignore` on the GitHub page.
6. Create the repository.
7. Extract this ZIP on your computer.
8. On the empty GitHub repository page, choose **uploading an existing file**.
9. Drag all extracted files and folders into the upload area, including `.github` and `app`.
10. Select **Commit changes**.

The first APK build starts automatically after the upload.

## Download the APK

1. Open the repository's **Actions** tab.
2. Open **Build Evershine APK**.
3. Open the latest completed run with a green check mark.
4. Scroll to **Artifacts**.
5. Download **Evershine-Academy-APK**.
6. Extract the downloaded artifact ZIP.
7. Install `Evershine-Academy.apk` on an Android phone.

Android may ask you to allow installation from your browser or file manager.
Enable that permission only for this installation, then turn it off again if preferred.

## Build again later

1. Open **Actions**.
2. Select **Build Evershine APK**.
3. Select **Run workflow**.
4. Download the new artifact after the run completes.

## Important

- This is a directly installable **debug APK**, suitable for students to install manually.
- It is not a Google Play Store release package.
- The app loads `https://www.evershineacadmey.com/` and therefore needs internet access.
- Login information remains in the Android WebView cookie/session storage.
- Before public distribution, replace the temporary app icon with the academy's official logo.
