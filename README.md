# Heartflow Cabin Releases

Official public binary distribution and Ed25519-signed update manifest repository for **Heartflow Cabin** (MIT License).

## Available Packages

Each release provides verified builds for all three desktop targets:

- **Windows AMD64 (x64)**: NSIS installer (`*-windows-amd64-setup.exe`), portable archive (`*-windows-amd64-portable.zip`), and standalone Tier 2 binary (`*-windows-amd64.exe`)
- **Windows ARM64 (aarch64)**: NSIS installer (`*-windows-arm64-setup.exe`), portable archive (`*-windows-arm64-portable.zip`), and standalone Tier 2 binary (`*-windows-arm64.exe`)
- **macOS Apple Silicon (ARM64)**: Drag-and-drop installer (`*-macos-arm64.dmg`) and portable bundle (`*-macos-arm64-portable.tar.gz`)

## Integrity Verification

Every release publishes `SHA256SUMS.txt` and an Ed25519-signed `update-manifest.json` verified by Heartflow Cabin's built-in updater before applying any upgrade.