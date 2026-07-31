# Fix for `sdkmanager: command not found`

The workflow now installs Android SDK command-line tools before invoking `sdkmanager`.

## Existing GitHub repository

Replace `.github/workflows/build-apk.yml` with the corrected file from this project and commit the change. A new build starts automatically.

## Expected result

When the workflow shows a green check mark, open the run and download the `Evershine-Academy-APK` artifact. Extract it to obtain `Evershine-Academy.apk`.
