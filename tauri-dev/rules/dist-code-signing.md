---
title: Configure Code Signing for All Target Platforms
impact: MEDIUM
impactDescription: Unsigned builds trigger OS security warnings (macOS Gatekeeper, Windows SmartScreen) that prevent users from installing or running the application.
tags:
  - distribution
  - signing
  - macos
  - windows
  - linux
  - build
---

Distributing unsigned Tauri applications causes operating system security warnings that erode user trust and can completely block installation. macOS Gatekeeper quarantines unsigned apps and shows "this app is from an unidentified developer." Windows SmartScreen flags unsigned executables with "Windows protected your PC." Linux packages are less strict but repository distribution requires GPG signing. Code signing must be configured in CI/CD via environment variables -- never commit certificates or private keys to the repository.

## Incorrect

Distributing without code signing produces security warnings on every platform:

```yaml
# .github/workflows/release.yml

# Building without signing -- users will see scary OS warnings
jobs:
  build:
    strategy:
      matrix:
        platform: [macos-latest, windows-latest, ubuntu-latest]
    runs-on: ${{ matrix.platform }}
    steps:
      - uses: actions/checkout@v4
      - name: Build Tauri app
        uses: tauri-apps/tauri-action@v0
        # No signing environment variables configured.
        # macOS: "App is damaged and can't be opened" or Gatekeeper block
        # Windows: SmartScreen "Windows protected your PC" warning
```

## Correct

Configure platform-specific signing credentials as CI/CD secrets:

```yaml
# .github/workflows/release.yml

jobs:
  build:
    strategy:
      matrix:
        include:
          - platform: macos-latest
            target: universal-apple-darwin
          - platform: windows-latest
            target: x86_64-pc-windows-msvc
          - platform: ubuntu-latest
            target: x86_64-unknown-linux-gnu
    runs-on: ${{ matrix.platform }}
    steps:
      - uses: actions/checkout@v4

      - name: Build and sign Tauri app
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

          # macOS: Apple Developer ID signing + notarization
          # Requires an Apple Developer account ($99/year).
          # APPLE_CERTIFICATE: base64-encoded .p12 certificate
          # APPLE_CERTIFICATE_PASSWORD: password for the .p12 file
          # APPLE_SIGNING_IDENTITY: "Developer ID Application: Your Name (TEAM_ID)"
          # APPLE_API_KEY / APPLE_API_ISSUER / APPLE_API_KEY_PATH: for notarization
          APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
          APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
          APPLE_SIGNING_IDENTITY: ${{ secrets.APPLE_SIGNING_IDENTITY }}
          APPLE_API_ISSUER: ${{ secrets.APPLE_API_ISSUER }}
          APPLE_API_KEY: ${{ secrets.APPLE_API_KEY }}
          APPLE_API_KEY_PATH: ${{ secrets.APPLE_API_KEY_PATH }}

          # Windows: Code signing with a certificate or Azure Key Vault.
          # Options include OV/EV certificates from a CA, or Azure Trusted Signing.
          # TAURI_SIGNING_PRIVATE_KEY and TAURI_SIGNING_PRIVATE_KEY_PASSWORD
          # are for Tauri's built-in updater signing, NOT Windows code signing.
          #
          # For Windows code signing, configure in tauri.conf.json:
          # See the Windows signing reference below.

          # Tauri updater signing (cross-platform, for auto-updates)
          TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
          TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
```

Configure the bundle identifier and signing settings in `tauri.conf.json`:

```json
// src-tauri/tauri.conf.json

{
  "bundle": {
    "identifier": "com.yourcompany.yourapp",
    "macOS": {
      "signingIdentity": null,
      "entitlements": null
    },
    "windows": {
      "signCommand": null
    }
  }
}
```

Generate Tauri's updater key pair (for auto-update signature verification):

```bash
# Run once during project setup. Store the private key as a CI secret.
# The public key goes in tauri.conf.json under plugins.updater.pubkey.
npx @tauri-apps/cli signer generate -w ~/.tauri/myapp.key
```

```json
// src-tauri/tauri.conf.json (updater section)

{
  "plugins": {
    "updater": {
      "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "endpoints": [
        "https://releases.yourapp.com/{{target}}/{{arch}}/{{current_version}}"
      ]
    }
  }
}
```

## Reference

- [Tauri v2 macOS Code Signing](https://v2.tauri.app/distribute/sign/macos/)
- [Tauri v2 Windows Code Signing](https://v2.tauri.app/distribute/sign/windows/)
- [Tauri v2 Linux Distribution](https://v2.tauri.app/distribute/sign/linux/)
- [Tauri v2 Auto-Updater Plugin](https://v2.tauri.app/plugin/updater/)
