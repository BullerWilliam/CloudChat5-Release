# CloudChat 5 Releases

Official CloudChat 5 installers and signed desktop update manifests. The application and API source are maintained separately.

## Current release

**[CloudChat 5 v0.1.8](https://github.com/BullerWilliam/CloudChat5-Release/releases/tag/v0.1.8)** is available for Windows x64, macOS Intel and Apple Silicon, Linux x64, and Android. See the [official download page](https://cloudchat5-api.peakstuff.workers.dev/download) for platform-specific installers; the [web app](https://cloudchat5-api.peakstuff.workers.dev/app/) is also available.

### One-time upgrade notes

- **Windows, macOS and Linux:** v0.1.8 uses a replacement Ed25519 update key and the separate `manifests-v2/` namespace. Older desktop builds pin the previous key and old `manifests/` paths, so they cannot automatically verify this key rotation. Download and install the matching v0.1.8 installer manually once. Subsequent signed update checks use the new key and namespace; installing still requires a manual step.
- **Android:** Before replacing an older APK, first make sure you can sign in to the CloudChat account. The v0.1.8 release instructions require uninstalling the old APK before installing the new one; sign in again afterward. Account data is stored on the server, while local app settings and sign-in state may reset.

### Downloads

The v0.1.8 release assets are:

- Windows x64 installer: `CloudChat5-0.1.8-win-x64-setup.exe`
- macOS Intel installer: `CloudChat5-0.1.8-mac-x64.dmg`
- macOS Apple Silicon installer: `CloudChat5-0.1.8-mac-arm64.dmg`
- Linux x64 per-user installer: `CloudChat5-0.1.8-linux-x64-install.sh`
- Android APK: `CloudChat5-0.1.8-android.apk`
- Desktop update payload archives: `CloudChat5-0.1.8-win-x64.zip`, `CloudChat5-0.1.8-mac-x64.zip`, `CloudChat5-0.1.8-mac-arm64.zip`, and `CloudChat5-0.1.8-linux-x64.zip`. These ZIPs are not the normal install path.

Windows/macOS operating-system publisher warnings may appear because trusted OS code signing is not included. Native Windows, macOS and Android installation/launch have not yet been verified.

## Update integrity and signing-key generations

CloudChat 5 is created and released by **BullerWilliam**. Desktop v0.1.8 pins Ed25519 key ID `cc5-ed25519-5241882506d2a536` in the client and reads only the v2 raw paths:

- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/win32-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-arm64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/linux-x64.json`

Keep the v2 public verification key separate at `verification/public-key-v2.pem`; do not overwrite or remove the legacy `verification/public-key.pem` or v1 `manifests/` files. Older clients stay pinned to their original namespace/key. The v2 public-key file should match the Ed25519 PEM embedded in the v0.1.8 desktop source. This integrity signature verifies the release metadata and artifact digest under the pinned project key; it is not OS code signing or independent identity verification. Private signing keys must never be stored in this repository.

The four v2 manifests have been verified against the public v0.1.8 Windows x64, macOS Intel, macOS Apple Silicon, and Linux x64 ZIP bytes. See [the nine-file verification receipt](verification/v0.1.8.json) for exact SHA-256 digests and sizes. The old manifest and key paths are retained for compatibility; they do not enable older clients to trust the replacement key.
