# CloudChat 5 Releases

Official CloudChat 5 installers and signed update manifests. Application and API source are maintained separately.

## Downloads

Use the [official download page](https://cloudchat5-api.peakstuff.workers.dev/download) or [version 0.1.4](https://github.com/BullerWilliam/CloudChat5-Release/releases/tag/v0.1.4).

- Windows (x64): setup EXE
- macOS (Intel or Apple Silicon): DMG
- Linux (x64): per-user installer
- Android (8 or later): APK

CloudChat is also available [in your browser](https://cloudchat5-api.peakstuff.workers.dev/app/). Passkey sign-in is available in the web app. Google and Discord sign-in require provider setup.

Desktop installers may display an operating-system security warning. Android users can install future APK releases to update. Native Windows, macOS and Android launch testing has not yet been verified.

## Update integrity and creator

CloudChat 5 is created and published by **BullerWilliam**.

The nine published v0.1.4 installers and update archives have been independently SHA-256 verified and are covered by the [signed publisher manifest](verification/v0.1.4.json). Use the [public verification key](verification/public-key.pem) to verify the Ed25519 signature over the decoded base64url payload, then compare the downloaded artifact's size and SHA-256 digest. This confirms integrity under the project's key; it does not represent operating-system code signing or independent identity verification.

Windows and macOS builds can check the signed manifests in `manifests/` and verify downloaded ZIP payloads. Installation remains manual; Linux and Android updates use their installers. Private signing keys are never stored in this repository.
