# Release checklist

- [ ] Build the Upgrade APK from the intended source commit.
- [ ] Sign with the existing dedicated Upgrade keystore; do not generate a new key.
- [ ] Verify the APK package is `com.example.myminapp.upgrade`.
- [ ] Verify versionName `1.4.4` and versionCode `10` (or the approved next version).
- [ ] Verify the signing certificate fingerprint matches the value in `README.md`.
- [ ] Calculate SHA-256 from the final signed APK.
- [ ] Publish `MyMinApp-Upgrade.apk` as a GitHub Release asset.
- [ ] Test the direct asset URL in a signed-out/private browser session.
- [ ] Update `latest.json` with the verified direct download URL and SHA-256; set status to `published`.
- [ ] Update the Apps Script authorized release metadata with the same version, URL, checksum, and release notes.
- [ ] Test the in-app update check and checksum verification.

Never put the keystore, signing password, access tokens, or private source files in this public repository.
