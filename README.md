# MyMinApp Upgrade — Public Releases

This repository is the public distribution channel for **MyMinApp Upgrade**. The application source remains in the private `dan998/MyMinApp` repository.

## App identity

- App name: MyMinApp Upgrade
- Android package: `com.example.myminapp.upgrade`
- Current source version: **1.4.4** (versionCode **10**)
- Release APK filename: `MyMinApp-Upgrade.apk`
- Signing certificate SHA-256 fingerprint (must match): `D5:A7:FE:46:F2:B8:12:E8:4A:6F:C1:1E:C3:40:BB:26:9D:46:B4:9A:80:66:18:8B:D2:2B:DB:4C:70:1D:22:5C`

## Download

No verified signed APK has been published here yet. Do not install an APK from an unverified build or use a release URL until a GitHub Release is published.

When a release is ready, its public download will be available from the **Releases** page:
https://github.com/dan998/MyMinApp-Releases/releases

## Release requirements

Every release must:
1. Use the existing MyMinApp Upgrade signing key. Never generate a replacement key as a fallback.
2. Keep the package name `com.example.myminapp.upgrade` and use a versionCode greater than the previously released version.
3. Verify the APK signature and confirm the certificate fingerprint above.
4. Calculate the APK SHA-256 checksum and publish it with the release notes.
5. Confirm that the release APK URL is publicly downloadable without signing in.
6. Update `latest.json` only after the release asset is uploaded and verified.

The app's current update-check flow obtains authorized release metadata from its Apps Script backend. Publishing an APK here does not by itself change that backend metadata.
