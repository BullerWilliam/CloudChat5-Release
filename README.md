# CloudChat 5 Releases

This repository is for official desktop release downloads and signed update manifests only. The application and API source are maintained separately.

## Downloads

Go to [Releases](https://github.com/BullerWilliam/CloudChat5-Release/releases) for Windows x64, Intel Mac (x64) and Apple Silicon Mac (arm64) packages. The first release is being prepared; manifests will be published only once the matching download assets have been verified.

Extract the Windows ZIP and open `CloudChat 5.exe`. For a Mac ZIP, extract the application and open it. The initial packages are unsigned at the operating-system level, and the installer is never started automatically by CloudChat.

## Update integrity

CloudChat checks its platform-specific signed manifest in `manifests/` and verifies the Ed25519 signature, version, expiry, exact repository/tag URL, package size and SHA-256 digest before allowing an explicit download. No private signing keys are stored in this repository.
