# Spider for Android

Trusted Web Activity for https://spidercloud.kk15aitechnologypvt.com by KK15 AI Technology Pvt. Ltd.

Every push to `main` builds on GitHub Actions and puts `spider-release-unsigned.aab` (for Google Play, sign with the upload key) and `spider-debug.apk` on the `builds` branch.
The upload key is never stored in this repository.

## Open in Android Studio
File → Open → choose this folder. Android Studio uses the same Gradle build as GitHub Actions.
Build → Generate Signed App Bundle → choose `spider-upload.jks` (kept on the owner's computer, never in this repo).
