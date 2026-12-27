# CloudChat 5 Releases

This repository is for official desktop release downloads and signed update manifests only. The application and API source are maintained separately.

## Downloads

Use the official [installer download page](https://cloudchat5-api.peakstuff.workers.dev/download) to download Windows x64 setup, Intel Mac (x64) DMG, Apple Silicon Mac (arm64) DMG or Linux x64 per-user installer. [Version 0.1.1 is recommended](https://github.com/BullerWilliam/CloudChat5-Release/releases/tag/v0.1.1). All four installers and four ZIP update payloads have been independently SHA-256 verified. This patch fixes compressed manifest responses; v0.1.0 users may need to download the update manually once.

Run the Windows setup EXE, open the matching Mac DMG and copy the app to Applications, or run the Linux installer using a terminal. ZIP files remain available for the signed updater transport. Linux updates are manual for now. Packages are unsigned at the operating-system level, and the installer is never started automatically by CloudChat.

## Update integrity

Windows and macOS CloudChat builds check their platform-specific signed manifest in `manifests/` and verifies the Ed25519 signature, version, expiry, exact repository/tag URL, package size and SHA-256 digest before allowing an explicit download. No private signing keys are stored in this repository.

## Creator and release verification

CloudChat 5 is created and published by **BullerWilliam**. The eight v0.1.1 installers and update archives are covered by the project's Ed25519 [signed publisher manifest](verification/v0.1.1.json) and [public verification key](verification/public-key.pem). Decode the base64url `payload` and `signature`, verify the signature against the public key, then compare the downloaded artifact's SHA-256 and exact size with the signed payload. This confirms integrity under the project's key; it is not Windows Authenticode, Apple Developer ID notarization, or third-party identity validation.
