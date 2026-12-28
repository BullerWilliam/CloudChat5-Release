# CloudChat 5 Releases

Official CloudChat 5 installers and signed desktop update manifests. The application and API source are maintained separately.

## Current release

**[CloudChat 5 v0.1.22](https://github.com/BullerWilliam/CloudChat5-Release/releases/tag/v0.1.22)** is available for Windows x64, macOS Intel and Apple Silicon, Linux x64, and Android. See the [official download page](https://cloudchat5-api.peakstuff.workers.dev/download) for platform-specific installers; the [web app](https://cloudchat5-api.peakstuff.workers.dev/app/) is also available.

### Updating

- **Windows, macOS and Linux:** v0.1.22 uses the same Ed25519 verification key and `manifests-v2/` namespace as v0.1.8. If upgrading from a pre-v0.1.8 desktop build, install the matching latest installer manually once. v0.1.22 can check for signed updates and privately download verified ZIPs periodically while open; saving and installing still require a manual step.
- **Android:** v0.1.8 through v0.1.22 use the same signing certificate, so an in-place APK upgrade is expected. v0.1.16 introduced a user-triggered native Check for updates menu with APK verification and Android installer confirmation. v0.1.20 introduced optional background update checks and a separately opted-in private verified APK stage. Android must still confirm installation; scheduling can be delayed by the OS. Device scheduling and installation have not been tested. If upgrading from a pre-v0.1.8 APK signed with the old certificate, confirm you can sign in before replacing it. Account data remains on the server; local app settings and sign-in state may reset.

### Downloads

The v0.1.22 release assets are:

- Windows x64 installer: `CloudChat5-0.1.22-win-x64-setup.exe`
- macOS Intel installer: `CloudChat5-0.1.22-mac-x64.dmg`
- macOS Apple Silicon installer: `CloudChat5-0.1.22-mac-arm64.dmg`
- Linux x64 per-user installer: `CloudChat5-0.1.22-linux-x64-install.sh`
- Android APK: `CloudChat5-0.1.22-android.apk`
- Desktop update payload archives: `CloudChat5-0.1.22-win-x64.zip`, `CloudChat5-0.1.22-mac-x64.zip`, `CloudChat5-0.1.22-mac-arm64.zip`, and `CloudChat5-0.1.22-linux-x64.zip`. These ZIPs are not the normal install path.

Windows/macOS operating-system publisher warnings may appear because trusted OS code signing is not included. Native Windows, macOS, Linux app launch and Android installation/launch have not yet been verified.

## Update integrity and signing-key generations

CloudChat 5 is created and released by **BullerWilliam**. Desktop v0.1.8 through v0.1.22 pin Ed25519 key ID `cc5-ed25519-5241882506d2a536` in the client and reads only the v2 raw paths:

- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/win32-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-arm64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/linux-x64.json`

Keep the v2 public verification key separate at `verification/public-key-v2.pem`; do not overwrite or remove the legacy `verification/public-key.pem` or v1 `manifests/` files. Older clients stay pinned to their original namespace/key. The v2 public-key file should match the Ed25519 PEM embedded in the v0.1.8 through v0.1.22 desktop source. This integrity signature verifies the release metadata and artifact digest under the pinned project key; it is not OS code signing or independent identity verification. Private signing keys must never be stored in this repository.

The four v2 manifests have been verified against the public v0.1.22 Windows x64, macOS Intel, macOS Apple Silicon, and Linux x64 ZIP bytes. See [the nine-file verification receipt](verification/v0.1.22.json) for exact SHA-256 digests and sizes. The old manifest and key paths are retained for compatibility; they do not enable older clients to trust the replacement key.
