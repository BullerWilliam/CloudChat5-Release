# CloudChat 5 beta

Official CloudChat 5 installers and signed desktop update manifests. The application and API source are maintained separately.

## Download

Use the **[official CloudChat 5 download page](https://cloudchat5-api.peakstuff.workers.dev/download)** to get the latest installer for Windows x64, macOS Intel or Apple Silicon, Linux x64, or Android.

- [Latest GitHub release](https://github.com/BullerWilliam/CloudChat5-Release/releases/latest)
- [Open CloudChat 5 in your browser](https://cloudchat5-api.peakstuff.workers.dev/app/)

The desktop ZIP archives are signed-update payloads, not the normal installation path. Windows/macOS operating-system publisher warnings may appear because trusted OS code signing is not included. Native Windows, macOS, Linux app launch and Android installation/launch have not yet been verified.

### Updating

- **Windows, macOS and Linux:** From v0.1.8 onward, current verified desktop releases use the same Ed25519 verification key and `manifests-v2/` namespace. If upgrading from a pre-v0.1.8 desktop build, install the matching latest installer manually once. Current desktop builds can check for signed updates and privately download verified ZIPs periodically while open; saving and installing still require a manual step.
- **Android:** Current verified APK releases from v0.1.8 onward use the same signing certificate, so an in-place APK upgrade is expected. v0.1.16 introduced a user-triggered native Check for updates menu with APK verification and Android installer confirmation. v0.1.20 introduced optional background update checks and a separately opted-in private verified APK stage. Android must still confirm installation; scheduling can be delayed by the OS. Device scheduling and installation have not been tested. If upgrading from a pre-v0.1.8 APK signed with the old certificate, confirm you can sign in before replacing it. Account data remains on the server; local app settings and sign-in state may reset.

## Update integrity and signing-key generations

CloudChat 5 is created and released by **BullerWilliam**. Current verified desktop releases from v0.1.8 onward pin Ed25519 key ID `cc5-ed25519-5241882506d2a536` in the client and read only the v2 raw paths:

- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/win32-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-x64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/darwin-arm64.json`
- `https://raw.githubusercontent.com/BullerWilliam/CloudChat5-Release/main/manifests-v2/linux-x64.json`

Keep the v2 public verification key separate at `verification/public-key-v2.pem`; do not overwrite or remove the legacy `verification/public-key.pem` or v1 `manifests/` files. Older clients stay pinned to their original namespace/key. The v2 public-key file should match the Ed25519 PEM embedded in the current desktop source. This integrity signature verifies the release metadata and artifact digest under the pinned project key; it is not OS code signing or independent identity verification. Private signing keys must never be stored in this repository.

The current four v2 manifests are verified against the corresponding public desktop ZIP bytes before publication. A historical [nine-file v0.1.24 verification receipt](verification/v0.1.24.json) is retained for reference. The old manifest and key paths are retained for compatibility; they do not enable older clients to trust the replacement key.
