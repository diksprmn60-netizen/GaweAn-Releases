# Gawe-An Releases

Public release metadata and Android APK downloads for the Gawe-An app. The in-app checker reads the latest stable GitHub Release from this repository.

## Asset and version rules

- Increase Android `versionCode` for every release; it must remain monotonic.
- Name the signed release APK `GaweAn-v<versionName>-<versionCode>-release.apk`.
- Publish only official release builds signed with the project's release key. Never upload debug APKs, keystores, passwords, or signing credentials.
- The app opens the release page for review and download. Android requires the user to confirm installation; updates are not installed silently.

No release APK is published yet.