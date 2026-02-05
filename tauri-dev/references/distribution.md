# Tauri v2 Distribution Reference

## Table of Contents

1. [Build Commands](#1-build-commands)
2. [Bundle Configuration](#2-bundle-configuration)
3. [macOS Bundling](#3-macos-bundling)
4. [Windows Bundling](#4-windows-bundling)
5. [Linux Bundling](#5-linux-bundling)
6. [Mobile Bundling](#6-mobile-bundling)
7. [Code Signing - macOS](#7-code-signing---macos)
8. [Code Signing - Windows](#8-code-signing---windows)
9. [Code Signing - Linux](#9-code-signing---linux)
10. [Code Signing - Mobile](#10-code-signing---mobile)
11. [Auto-Updater](#11-auto-updater)
12. [Sidecar Binaries](#12-sidecar-binaries)
13. [CI/CD with GitHub Actions](#13-cicd-with-github-actions)
14. [App Store Distribution](#14-app-store-distribution)
15. [Environment Variables](#15-environment-variables)

---

## 1. Build Commands

### Desktop

```bash
# Full build: compile Rust + build frontend + bundle installers
cargo tauri build
# Or via package manager:
npm run tauri build
bun tauri build
pnpm tauri build

# Compile without bundling (useful for multi-format or store-specific bundles)
cargo tauri build --no-bundle

# Bundle specific formats from an existing compilation
cargo tauri bundle --bundles app,dmg
cargo tauri bundle --bundles app --config src-tauri/tauri.appstore.conf.json

# Target a specific architecture
cargo tauri build --target aarch64-apple-darwin
cargo tauri build --target x86_64-apple-darwin
cargo tauri build --target universal-apple-darwin   # macOS universal binary
cargo tauri build --target x86_64-pc-windows-msvc
cargo tauri build --target i686-pc-windows-msvc     # Windows 32-bit
cargo tauri build --target aarch64-pc-windows-msvc  # Windows ARM64
```

### Mobile

```bash
# Android
cargo tauri android build              # Default
cargo tauri android build --aab        # App Bundle (Play Store)
cargo tauri android build --apk        # APK (direct distribution)
cargo tauri android build --apk --split-per-abi
cargo tauri android build --aab --target aarch64 --target armv7

# iOS
cargo tauri ios build
cargo tauri ios build --export-method app-store-connect
```

### Decoupled Build and Bundle

Separating compile from package is useful for creating multiple bundle formats from one compilation, applying different configs per target (App Store vs direct), and optimizing CI pipelines.

```bash
cargo tauri build --no-bundle
cargo tauri bundle --bundles app,dmg
cargo tauri bundle --bundles nsis --config src-tauri/tauri.microsoftstore.conf.json
```

### Versioning

The app version comes from `tauri.conf.json > version`, falling back to `Cargo.toml > package.version`.

Platform-derived values:
- **Android** `versionCode`: `major*1000000 + minor*1000 + patch` (max 2,100,000,000). Override with `bundle.android.versionCode`.
- **iOS** `CFBundleVersion`: derived from `version`. Override with `bundle.iOS.bundleVersion`.

### Icon Generation

```bash
cargo tauri icon /path/to/app-icon.png
cargo tauri icon /path/to/app-icon.png --ios-color '#fff'
```

Generates all required sizes for every platform automatically.

---

## 2. Bundle Configuration

Core bundle fields in `tauri.conf.json > bundle`:

| Field | Type | Description |
|-------|------|-------------|
| `active` | boolean | Enable bundling (default: false) |
| `targets` | string/string[] | `"all"`, or array: `app`, `dmg`, `msi`, `nsis`, `deb`, `rpm`, `appimage` |
| `icon` | string[] | Icon paths (multiple sizes) |
| `externalBin` | string[] | Sidecar binary paths |
| `resources` | object/string[] | Additional files to bundle |
| `fileAssociations` | array | File type associations |
| `createUpdaterArtifacts` | bool/string | `true`, `"v1Compatible"`, or `false` |
| `publisher` | string | Publisher name |
| `copyright` | string | Copyright notice |
| `category` | string | App category (macOS/Linux) |
| `license` | string | SPDX license identifier |
| `licenseFile` | string | Path to LICENSE file |

### File Associations

```json
{
  "bundle": {
    "fileAssociations": [
      {
        "ext": ["md", "markdown"],
        "mimeType": "text/markdown",
        "role": "Editor"
      }
    ]
  }
}
```

### Bundled Resources

Object form (source-to-destination mapping):
```json
{
  "bundle": {
    "resources": {
      "config/": "../config/",
      "data/defaults.json": "../defaults.json"
    }
  }
}
```

Array form (glob patterns):
```json
{
  "bundle": {
    "resources": ["../assets/*", "../config/**"]
  }
}
```

### Build Hooks

`tauri.conf.json > build` supports lifecycle hooks:

| Field | Description |
|-------|-------------|
| `beforeDevCommand` | Runs before `tauri dev` |
| `beforeBuildCommand` | Runs before `tauri build` |
| `beforeBundleCommand` | Runs before bundling |
| `devUrl` | Dev server URL for hot-reload |
| `frontendDist` | Path to built frontend assets |

Hooks can be a string or an object:
```json
{ "script": "npm run build", "cwd": "../frontend", "wait": true }
```

---

## 3. macOS Bundling

### Bundle Formats

- **`.app`** -- Application bundle (universal or arch-specific)
- **`.dmg`** -- Disk image installer

### MacConfig (`bundle.macOS`)

| Field | Default | Description |
|-------|---------|-------------|
| `minimumSystemVersion` | `"10.13"` | Minimum macOS version |
| `hardenedRuntime` | `true` | Enable hardened runtime |
| `signingIdentity` | null | Code signing identity |
| `entitlements` | null | Path to entitlements plist |
| `dmg` | `{}` | DMG layout settings |
| `files` | `{}` | Custom files in `.app` bundle |

### Universal Binary

```bash
cargo tauri build --target universal-apple-darwin
```

### DMG Layout

```json
{
  "bundle": {
    "macOS": {
      "dmg": {
        "appPosition": { "x": 180, "y": 170 },
        "applicationFolderPosition": { "x": 480, "y": 170 },
        "windowSize": { "width": 660, "height": 400 }
      }
    }
  }
}
```

### Embedding Files in .app

```json
{
  "bundle": {
    "macOS": {
      "files": {
        "embedded.provisionprofile": "path/to/profile.provisionprofile"
      }
    }
  }
}
```

---

## 4. Windows Bundling

### Bundle Formats

- **NSIS (`.exe`)** -- Modern installer, supports cross-compilation from Linux/macOS
- **WiX (`.msi`)** -- Windows Installer package, Windows-only build

### WindowsConfig (`bundle.windows`)

| Field | Default | Description |
|-------|---------|-------------|
| `allowDowngrades` | `true` | Allow installer downgrades |
| `certificateThumbprint` | null | Signing certificate thumbprint |
| `digestAlgorithm` | null | Signing hash algorithm |
| `signCommand` | null | Custom signing command (`%1` = file placeholder) |
| `timestampUrl` | null | Timestamp server URL |
| `tsp` | `false` | Use Time Stamp Protocol |
| `webviewInstallMode` | `downloadBootstrapper` | WebView2 install strategy |
| `nsis` | null | NSIS config |
| `wix` | null | WiX config |

### WebView2 Installation Modes

| Mode | Internet | Size | Use Case |
|------|----------|------|----------|
| `downloadBootstrapper` | Yes | +0 MB | Default; smallest installer |
| `embedBootstrapper` | Yes | +1.8 MB | Better Win 7 support |
| `offlineInstaller` | No | +127 MB | Air-gapped environments |
| `fixedVersion` | No | +180 MB | Pinned WebView2 version |
| `skip` | No | +0 MB | Not recommended |

```json
{
  "bundle": {
    "windows": {
      "webviewInstallMode": { "type": "offlineInstaller" }
    }
  }
}
```

### NSIS Configuration

```json
{
  "bundle": {
    "windows": {
      "nsis": {
        "installMode": "currentUser",
        "languages": ["en", "fr", "es"],
        "displayLanguageSelector": true,
        "minimumWebview2Version": "110.0.1531.0",
        "installerHooks": "./windows/hooks.nsh"
      }
    }
  }
}
```

Install modes: `"currentUser"`, `"perMachine"`, `"both"`.

#### NSIS Installer Hooks

Place in `src-tauri/windows/hooks.nsh`:

```nsis
!macro NSIS_HOOK_PREINSTALL
  MessageBox MB_OK "PreInstall"
!macroend

!macro NSIS_HOOK_POSTINSTALL
  ; Example: install VC++ Redistributable
  ReadRegDWord $0 HKLM "SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\x64" "Installed"
  ${If} $0 != 1
    ${If} ${FileExists} "$INSTDIR\resources\vc_redist.x64.msi"
      ExecWait 'msiexec /i "$INSTDIR\resources\vc_redist.x64.msi" /passive /norestart' $0
    ${EndIf}
  ${EndIf}
!macroend
```

### WiX Configuration

```json
{
  "bundle": {
    "windows": {
      "wix": {
        "template": "./windows/custom-template.wxs",
        "fragmentPaths": ["./windows/fragments/registry.wxs"],
        "componentRefs": ["MyFragmentRegistryEntries"],
        "language": { "en-US": null, "pt-BR": { "localePath": "./wix/locales/pt-BR.wxl" } }
      }
    }
  }
}
```

### Cross-Compiling Windows from Linux/macOS

Only NSIS supports cross-compilation.

```bash
# 1. Install NSIS
sudo apt install nsis        # Ubuntu
brew install nsis            # macOS

# 2. Install LLVM/LLD
sudo apt install lld llvm    # Ubuntu
brew install llvm            # macOS

# 3. Add Rust target
rustup target add x86_64-pc-windows-msvc

# 4. Install cargo-xwin
cargo install --locked cargo-xwin

# 5. Build
cargo tauri build --runner cargo-xwin --target x86_64-pc-windows-msvc
```

### Special Notes

- **Windows 7**: Use `embedBootstrapper` or `offlineInstaller`; enable `windows7-compat` plugin feature.
- **FIPS compliance**: Set `TAURI_BUNDLER_WIX_FIPS_COMPLIANT=true` before MSI builds.

---

## 5. Linux Bundling

### Bundle Formats

- **AppImage** -- Portable, runs on most distros without installation
- **`.deb`** -- Debian/Ubuntu package
- **`.rpm`** -- Red Hat/Fedora package

Build on the oldest supported base system to avoid glibc compatibility issues.

GUI apps on Linux do not inherit `$PATH` from shell dotfiles. Use the `fix-path-env-rs` crate.

### AppImage

```json
{
  "bundle": {
    "linux": {
      "appimage": {
        "bundleMediaFramework": true,
        "files": { "/usr/share/myapp/data.json": "../data.json" }
      }
    }
  }
}
```

File paths must start with `/usr/`. Output is ~70+ MB. ARM64 builds use native GitHub runners (`ubuntu-22.04-arm`, `ubuntu-24.04-arm`).

### Debian Package

Default deps: `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libappindicator3-1` (conditional).

```json
{
  "bundle": {
    "linux": {
      "deb": {
        "files": {
          "/usr/share/README.md": "../README.md",
          "/usr/share/assets": "../assets/"
        }
      }
    }
  }
}
```

### RPM Package

```json
{
  "bundle": {
    "linux": {
      "rpm": {
        "depends": ["newLib.rpm"],
        "conflicts": ["oldLib.rpm"],
        "obsoletes": ["veryoldLib.rpm"],
        "provides": ["coolLib.rpm"],
        "preInstallScript": "/path/to/scripts/prescript.sh",
        "postInstallScript": "/path/to/scripts/postscript.sh"
      }
    }
  }
}
```

Output: `src-tauri/target/release/bundle/rpm/`.

Debugging: `rpm -qip`, `rpm -qlp`, `rpm -qp --scripts`, `rpm -qp --requires`.

### Linux ARM Cross-Compilation

```bash
# 1. Add Rust targets
rustup target add armv7-unknown-linux-gnueabihf
rustup target add aarch64-unknown-linux-gnu

# 2. Install cross linkers
sudo apt install gcc-arm-linux-gnueabihf   # ARMv7
sudo apt install gcc-aarch64-linux-gnu      # ARM64

# 3. Configure .cargo/config.toml
# [target.aarch64-unknown-linux-gnu]
# linker = "aarch64-linux-gnu-gcc"

# 4. Enable architecture + install deps
sudo dpkg --add-architecture arm64
sudo apt install libwebkit2gtk-4.1-dev:arm64

# 5. Set sysroot and build
export PKG_CONFIG_SYSROOT_DIR=/usr/aarch64-linux-gnu/
cargo tauri build --target aarch64-unknown-linux-gnu
```

### Snapcraft

Create `snapcraft.yaml` in project root with `base: core22`, `confinement: strict`, and the `gnome` extension. Build with `sudo snapcraft`, publish with `snapcraft upload --release=stable`.

### AUR (Arch)

Required PKGBUILD deps: `cairo`, `desktop-file-utils`, `gdk-pixbuf2`, `glib2`, `gtk3`, `hicolor-icon-theme`, `libsoup`, `pango`, `webkit2gtk-4.1`.

---

## 6. Mobile Bundling

### Android (`bundle.android`)

| Field | Default | Description |
|-------|---------|-------------|
| `minSdkVersion` | 24 | Minimum API level (Android 7.0) |
| `versionCode` | calculated | Manual version code (max 2,100,000,000) |
| `autoIncrementVersionCode` | false | Auto-increment per build |

### iOS (`bundle.iOS`)

| Field | Default | Description |
|-------|---------|-------------|
| `minimumSystemVersion` | `"14.0"` | Minimum iOS version |
| `bundleVersion` | null | Override CFBundleVersion |

---

## 7. Code Signing - macOS

### Prerequisites

Apple Developer account ($99/year). Free accounts cannot notarize.

### Certificate Types

- **Apple Distribution** -- App Store submission
- **Developer ID Application** -- Distribution outside App Store (requires Account Holder role)

### Local Signing

```bash
# Find signing identity
security find-identity -v -p codesigning
```

```json
{
  "bundle": {
    "macOS": { "signingIdentity": "YOUR_IDENTITY_NAME" }
  }
}
```

Or set `APPLE_SIGNING_IDENTITY` environment variable.

### Ad-Hoc Signing (Development Only)

Set `signingIdentity` to `"-"`. Users must manually whitelist the app in Privacy & Security.

### CI/CD Certificate Import

Export certificate as base64: `openssl base64 -A -in certificate.p12 -out cert-b64.txt`

```yaml
- name: Import Apple Developer Certificate
  env:
    APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
    APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
    KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
  run: |
    echo $APPLE_CERTIFICATE | base64 --decode > certificate.p12
    security create-keychain -p "$KEYCHAIN_PASSWORD" build.keychain
    security default-keychain -s build.keychain
    security unlock-keychain -p "$KEYCHAIN_PASSWORD" build.keychain
    security import certificate.p12 -k build.keychain \
      -P "$APPLE_CERTIFICATE_PASSWORD" -T /usr/bin/codesign
    security set-key-partition-list -S apple-tool:,apple:,codesign: \
      -s -k "$KEYCHAIN_PASSWORD" build.keychain
```

### Notarization

Required for Developer ID Application certificates (outside App Store).

**Option 1 -- App Store Connect API** (recommended for CI):
- `APPLE_API_ISSUER` -- Issuer ID
- `APPLE_API_KEY` -- Key ID
- `APPLE_API_KEY_PATH` -- Path to `.p8` private key

**Option 2 -- Apple ID**:
- `APPLE_ID`, `APPLE_PASSWORD` (app-specific), `APPLE_TEAM_ID`

---

## 8. Code Signing - Windows

### Certificate Types

| Type | SmartScreen | Cost | Notes |
|------|------------|------|-------|
| **OV** (Organization Validated) | Warns initially, builds reputation | Lower | Available to individuals |
| **EV** (Extended Validation) | Immediate reputation | Higher | Organization-only |

### OV Certificate Configuration

```json
{
  "bundle": {
    "windows": {
      "certificateThumbprint": "A1B1A2B2A3B3...",
      "digestAlgorithm": "sha256",
      "timestampUrl": "http://timestamp.comodoca.com"
    }
  }
}
```

### CI/CD Certificate Import

Encode: `certutil -encode certificate.pfx base64cert.txt`

```yaml
- name: Import Windows certificate
  if: matrix.platform == 'windows-latest'
  env:
    WINDOWS_CERTIFICATE: ${{ secrets.WINDOWS_CERTIFICATE }}
    WINDOWS_CERTIFICATE_PASSWORD: ${{ secrets.WINDOWS_CERTIFICATE_PASSWORD }}
  run: |
    New-Item -ItemType directory -Path certificate
    Set-Content -Path certificate/tempCert.txt -Value $env:WINDOWS_CERTIFICATE
    certutil -decode certificate/tempCert.txt certificate/certificate.pfx
    Remove-Item -path certificate -include tempCert.txt
    Import-PfxCertificate -FilePath certificate/certificate.pfx `
      -CertStoreLocation Cert:\CurrentUser\My `
      -Password (ConvertTo-SecureString -String $env:WINDOWS_CERTIFICATE_PASSWORD `
      -Force -AsPlainText)
```

### Azure Key Vault Signing

Create `src-tauri/relic.conf`:
```ini
tokens:
  azure:
    type: azure
keys:
  azure:
    token: azure
    id: https://<KEY_VAULT_NAME>.vault.azure.net/certificates/<CERTIFICATE_NAME>
```

```json
{
  "bundle": {
    "windows": {
      "signCommand": "relic sign --file %1 --key azure --config relic.conf"
    }
  }
}
```

Requires `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`. Assign "Key Vault Certificate User" and "Key Vault Crypto User" roles.

### Azure Trusted Signing

```bash
cargo install trusted-signing-cli
```

```json
{
  "bundle": {
    "windows": {
      "signCommand": "trusted-signing-cli -e https://wus2.codesigning.azure.net -a MyAccount -c MyProfile -d MyApp %1"
    }
  }
}
```

---

## 9. Code Signing - Linux

### AppImage (GPG)

```bash
gpg2 --full-gen-key
```

Environment variables: `SIGN=1`, `SIGN_KEY=<GPG_KEY_ID>`, `APPIMAGETOOL_SIGN_PASSPHRASE=<pw>`, `APPIMAGETOOL_FORCE_SIGN=1`.

Verify: `./myapp.AppImage --appimage-signature`

AppImage does not validate signatures automatically. Users must verify manually with the AppImageUpdate validate tool.

### RPM (GPG)

```bash
export TAURI_SIGNING_RPM_KEY=$(cat /home/user/my_key.key)
export TAURI_SIGNING_RPM_KEY_PASSPHRASE=password
```

Verify:
```bash
gpg --export -a 'Tauri-App' > RPM-GPG-KEY-Tauri-App
sudo rpm --import RPM-GPG-KEY-Tauri-App
rpm -v --checksig package-name.rpm
```

---

## 10. Code Signing - Mobile

### Android

Generate keystore:
```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA \
  -keysize 2048 -validity 10000 -alias upload
```

Create `src-tauri/gen/android/keystore.properties`:
```properties
password=<password>
keyAlias=upload
storeFile=<path to keystore>
```

Edit `src-tauri/gen/android/app/build.gradle.kts`:
```kotlin
import java.io.FileInputStream

signingConfigs {
    create("release") {
        val keystorePropertiesFile = rootProject.file("keystore.properties")
        val keystoreProperties = Properties()
        if (keystorePropertiesFile.exists()) {
            keystoreProperties.load(FileInputStream(keystorePropertiesFile))
        }
        keyAlias = keystoreProperties["keyAlias"] as String
        keyPassword = keystoreProperties["password"] as String
        storeFile = file(keystoreProperties["storeFile"] as String)
        storePassword = keystoreProperties["password"] as String
    }
}

buildTypes {
    getByName("release") {
        signingConfig = signingConfigs.getByName("release")
    }
}
```

CI/CD step:
```yaml
- name: Setup Android signing
  run: |
    cd src-tauri/gen/android
    echo "keyAlias=${{ secrets.ANDROID_KEY_ALIAS }}" > keystore.properties
    echo "password=${{ secrets.ANDROID_KEY_PASSWORD }}" >> keystore.properties
    base64 -d <<< "${{ secrets.ANDROID_KEY_BASE64 }}" > $RUNNER_TEMP/keystore.jks
    echo "storeFile=$RUNNER_TEMP/keystore.jks" >> keystore.properties
```

Never check the keystore into source control.

### iOS

**Automatic signing (local):** Register Apple account in Xcode via Settings > Accounts.

**Automatic signing (CI):** Set `APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_PATH`.

**Manual signing** uses base64-encoded env vars:
- `IOS_CERTIFICATE` -- Exported `.p12`
- `IOS_CERTIFICATE_PASSWORD`
- `IOS_MOBILE_PROVISION` -- Provisioning profile

Certificate types: Apple Development (debugging), Apple Distribution (App Store/Ad Hoc).

Provisioning profile creation: Create App ID in Apple Developer (Bundle ID must match `tauri.conf.json` identifier), create profile, link App ID and certificate, download and base64 encode.

---

## 11. Auto-Updater

### Setup

```bash
cargo tauri add updater
npm install @tauri-apps/plugin-updater
```

Register in `lib.rs`:
```rust
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            #[cfg(desktop)]
            app.handle().plugin(tauri_plugin_updater::Builder::new().build());
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application")
}
```

### Signing Keys

```bash
cargo tauri signer generate -w ~/.tauri/myapp.key
```

Set during builds (do NOT use `.env` files):
```bash
export TAURI_SIGNING_PRIVATE_KEY="path or content of private key"
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD=""
```

### Configuration

```json
{
  "bundle": {
    "createUpdaterArtifacts": true
  },
  "plugins": {
    "updater": {
      "pubkey": "CONTENT_FROM_PUBLIC_KEY_FILE",
      "endpoints": [
        "https://releases.myapp.com/{{target}}/{{arch}}/{{current_version}}",
        "https://github.com/user/repo/releases/latest/download/latest.json"
      ]
    }
  }
}
```

Endpoint variables: `{{current_version}}`, `{{target}}` (linux/windows/darwin), `{{arch}}` (x86_64/i686/aarch64/armv7). Multiple endpoints serve as fallbacks (tried in order).

`createUpdaterArtifacts` values: `true` (v2 artifacts), `"v1Compatible"` (wrapped in `.tar.gz`/`.zip`), `false`.

### Update Artifacts Generated

| Platform | Bundle | Signature |
|----------|--------|-----------|
| Linux | `myapp.AppImage` | `myapp.AppImage.sig` |
| macOS | `myapp.app.tar.gz` | `myapp.app.tar.gz.sig` |
| Windows NSIS | `myapp-setup.exe` | `myapp-setup.exe.sig` |
| Windows WiX | `myapp.msi` | `myapp.msi.sig` |

### Server Response Format

**Static JSON** (e.g., `latest.json` on GitHub Releases):
```json
{
  "version": "1.0.0",
  "notes": "Bug fixes and improvements",
  "pub_date": "2024-01-15T12:00:00Z",
  "platforms": {
    "linux-x86_64": {
      "signature": "CONTENT_OF_SIG_FILE",
      "url": "https://cdn.example.com/app-1.0.0.AppImage"
    },
    "darwin-aarch64": {
      "signature": "CONTENT_OF_SIG_FILE",
      "url": "https://cdn.example.com/app-1.0.0.app.tar.gz"
    },
    "windows-x86_64": {
      "signature": "CONTENT_OF_SIG_FILE",
      "url": "https://cdn.example.com/app-1.0.0-setup.exe"
    }
  }
}
```

**Dynamic server**: Return HTTP 200 with `{ version, url, signature }` (required fields) when update available. Return HTTP 204 (no content) when no update.

### JavaScript API

```javascript
import { check } from '@tauri-apps/plugin-updater';
import { relaunch } from '@tauri-apps/plugin-process';

const update = await check();
if (update) {
  console.log(`Found ${update.version}: ${update.body}`);

  let downloaded = 0;
  await update.downloadAndInstall((event) => {
    switch (event.event) {
      case 'Started':
        console.log(`Downloading ${event.data.contentLength} bytes`);
        break;
      case 'Progress':
        downloaded += event.data.chunkLength;
        break;
      case 'Finished':
        console.log('Download complete');
        break;
    }
  });

  await relaunch();
}

// Advanced options
const update = await check({
  proxy: 'http://proxy:8080',
  timeout: 30000,
  headers: { Authorization: 'Bearer <token>' },
  target: 'macos-universal',
});
```

### Rust API

```rust
use tauri_plugin_updater::UpdaterExt;

async fn update(app: tauri::AppHandle) -> tauri_plugin_updater::Result<()> {
    if let Some(update) = app.updater()?.check().await? {
        let mut downloaded = 0;
        update
            .download_and_install(
                |chunk_length, content_length| {
                    downloaded += chunk_length;
                    println!("Downloaded: {}/{:?}", downloaded, content_length);
                },
                || println!("Download finished"),
            )
            .await?;
        app.restart();
    }
    Ok(())
}
```

Runtime builder for custom endpoints, key rotation, downgrades:
```rust
// Custom endpoint
app.updater_builder().endpoints(vec![url])?.build()?.check().await?;

// Key rotation
app.updater_builder().pubkey("<new key>").build()?.check().await?;

// Allow downgrades
app.updater_builder()
    .version_comparator(|current, update| update.version != current)
    .build()?.check().await?;
```

### Windows Update Behavior

```json
{ "plugins": { "updater": { "windows": { "installMode": "passive" } } } }
```

Modes: `"passive"` (progress bar, default), `"basicUi"` (user interaction), `"quiet"` (no feedback). The app exits automatically when installation starts (Windows installer limitation).

### Permissions

Default: `"updater:default"` grants `allow-check`, `allow-download`, `allow-install`, `allow-download-and-install`.

### Key Considerations

- Signatures cannot be disabled (security requirement)
- Version format: SemVer, with or without leading `v`
- Key rotation supported via runtime `pubkey()` configuration
- TLS required in production (`dangerousInsecureTransportProtocol: true` for testing only)

---

## 12. Sidecar Binaries

### Configuration

```json
{
  "bundle": {
    "externalBin": ["binaries/my-sidecar"]
  }
}
```

Paths are relative to `src-tauri/`.

### Target Triple Naming

Each binary must include the platform target triple as a suffix:

| Platform | File Name |
|----------|-----------|
| Linux x86_64 | `my-sidecar-x86_64-unknown-linux-gnu` |
| macOS Apple Silicon | `my-sidecar-aarch64-apple-darwin` |
| macOS Intel | `my-sidecar-x86_64-apple-darwin` |
| Windows x86_64 | `my-sidecar-x86_64-pc-windows-msvc.exe` |

Find your triple: `rustc --print host-tuple`

### Automated Rename Script

```javascript
import { execSync } from 'child_process';
import fs from 'fs';

const ext = process.platform === 'win32' ? '.exe' : '';
const triple = execSync('rustc --print host-tuple').toString().trim();
fs.renameSync(
  `src-tauri/binaries/sidecar${ext}`,
  `src-tauri/binaries/sidecar-${triple}${ext}`
);
```

### Executing from Rust

Requires the `shell` plugin:
```rust
use tauri_plugin_shell::ShellExt;
use tauri_plugin_shell::process::CommandEvent;

let sidecar = app.shell().sidecar("my-sidecar").unwrap();
let (mut rx, mut child) = sidecar.spawn().expect("Failed to spawn sidecar");

tauri::async_runtime::spawn(async move {
    while let Some(event) = rx.recv().await {
        if let CommandEvent::Stdout(line_bytes) = event {
            let line = String::from_utf8_lossy(&line_bytes);
            child.write("message\n".as_bytes()).ok();
        }
    }
});
```

Use only the filename (e.g., `"my-sidecar"`), not the full path.

### Executing from JavaScript

Capability permission:
```json
{
  "permissions": [
    {
      "identifier": "shell:allow-execute",
      "allow": [{ "name": "binaries/my-sidecar", "sidecar": true }]
    }
  ]
}
```

```javascript
import { Command } from '@tauri-apps/plugin-shell';

const output = await Command.sidecar('binaries/my-sidecar').execute();

// With validated arguments
const output = await Command.sidecar('binaries/my-sidecar', ['arg1', '-a']).execute();
```

### Argument Validation

```json
{
  "identifier": "shell:allow-execute",
  "allow": [{
    "args": ["arg1", "-a", "--arg2", { "validator": "\\S+" }],
    "name": "binaries/my-sidecar",
    "sidecar": true
  }]
}
```

Arguments can be exact strings or regex validators.

---

## 13. CI/CD with GitHub Actions

### Complete Publish Workflow

```yaml
name: 'publish'
on:
  workflow_dispatch:
  push:
    branches: [release]

jobs:
  publish-tauri:
    permissions:
      contents: write
    strategy:
      fail-fast: false
      matrix:
        include:
          - platform: 'macos-latest'
            args: '--target aarch64-apple-darwin'
          - platform: 'macos-latest'
            args: '--target x86_64-apple-darwin'
          - platform: 'ubuntu-22.04'
            args: ''
          - platform: 'ubuntu-22.04-arm'
            args: ''
          - platform: 'windows-latest'
            args: ''

    runs-on: ${{ matrix.platform }}

    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies (Ubuntu)
        if: matrix.platform == 'ubuntu-22.04'
        run: |
          sudo apt-get update
          sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev \
            librsvg2-dev patchelf

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: 'yarn'

      - name: Install Rust stable
        uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.platform == 'macos-latest' && 'aarch64-apple-darwin,x86_64-apple-darwin' || '' }}

      - name: Rust cache
        uses: swatinem/rust-cache@v2
        with:
          workspaces: './src-tauri -> target'

      - name: Install frontend dependencies
        run: yarn install

      - uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tagName: app-v__VERSION__
          releaseName: 'App v__VERSION__'
          releaseBody: 'See the assets to download this version and install.'
          releaseDraft: true
          prerelease: false
          args: ${{ matrix.args }}
```

### Trigger Options

Push to release branch (recommended) or semantic version tags:
```yaml
on:
  push:
    tags: ['app-v*']
```

### GitHub Token Permissions

Repository Settings > Actions > Workflow permissions > "Read and write permissions".

### tauri-action Inputs

| Input | Description |
|-------|-------------|
| `tagName` | Git tag (`__VERSION__` placeholder supported) |
| `releaseName` | Release title (`__VERSION__` placeholder) |
| `releaseBody` | Release description |
| `releaseDraft` | Create as draft |
| `prerelease` | Mark as pre-release |
| `args` | Arguments passed to `tauri build` |
| `projectPath` | Path to Tauri project (if not root) |

### CI with Auto-Updater

Add signing env vars to the workflow:
```yaml
env:
  TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
  TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
```

### CI with Code Signing

Add platform-specific certificate import steps before `tauri-action`:
1. **macOS**: Import certificate keychain step + notarization env vars
2. **Windows**: Import PFX certificate step
3. **Android**: Write `keystore.properties` step

### Linux ARM in CI

**Native runners** (recommended): Use `ubuntu-22.04-arm` or `ubuntu-24.04-arm` in the matrix.

**Emulated** (alternative): Use `pguyot/arm-runner-action@v2.6.5` with QEMU. Expect ~1 hour for uncached first builds.

---

## 14. App Store Distribution

### Apple App Store (macOS)

1. Set `bundle.category` (required).
2. Embed provisioning profile via `bundle.macOS.files`.
3. Create `Entitlements.plist` with app-sandbox, application-identifier, and team-identifier.
4. Reference entitlements in `bundle.macOS.entitlements`.
5. Add `Info.plist` in `src-tauri` with `ITSAppUsesNonExemptEncryption: false`.

Build and upload:
```bash
cargo tauri build --bundles app --target universal-apple-darwin

xcrun productbuild --sign "<Mac Installer Distribution identity>" \
  --component "target/universal-apple-darwin/release/bundle/macos/$APPNAME.app" \
  /Applications "$APPNAME.pkg"

xcrun altool --upload-app --type macos --file "$APPNAME.pkg" \
  --apiKey $APPLE_API_KEY_ID --apiIssuer $APPLE_API_ISSUER
```

Use separate config files for store vs direct distribution:
```bash
cargo tauri build --no-bundle
cargo tauri bundle --bundles app --target universal-apple-darwin \
  --config src-tauri/tauri.appstore.conf.json
```

### Apple App Store (iOS)

```bash
cargo tauri ios build --export-method app-store-connect

xcrun altool --upload-app --type ios \
  --file "src-tauri/gen/apple/build/arm64/$APPNAME.ipa" \
  --apiKey $APPLE_API_KEY_ID --apiIssuer $APPLE_API_ISSUER
```

Store the API key as `AuthKey_<KEY_ID>.p8` in `~/private_keys`, `~/.private_keys`, or `~/.appstoreconnect/private_keys`.

### Google Play Store

```bash
cargo tauri android build --aab
cargo tauri android build --aab --target aarch64 --target armv7
```

Output: `gen/android/app/build/outputs/bundle/universalRelease/app-universal-release.aab`.

First upload must be done manually via Play Console.

### Microsoft Store

Requires offline installer webview mode. Create `tauri.microsoftstore.conf.json`:
```json
{
  "bundle": {
    "windows": {
      "webviewInstallMode": { "type": "offlineInstaller" }
    }
  }
}
```

```bash
cargo tauri build --no-bundle
cargo tauri bundle --config src-tauri/tauri.microsoftstore.conf.json
```

Publisher name must differ from product name. Tauri generates EXE/MSI (not MSIX); link the installer URL in the Microsoft Store app page.

---

## 15. Environment Variables

### Build and Updater Signing

| Variable | Platform | Purpose |
|----------|----------|---------|
| `TAURI_SIGNING_PRIVATE_KEY` | All | Updater private key (path or content) |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | All | Updater key password |
| `TAURI_SIGNING_RPM_KEY` | Linux | RPM GPG key content |
| `TAURI_SIGNING_RPM_KEY_PASSPHRASE` | Linux | RPM key password |
| `TAURI_BUNDLER_WIX_FIPS_COMPLIANT` | Windows | Enable FIPS-compliant WiX |

### macOS Signing and Notarization

| Variable | Purpose |
|----------|---------|
| `APPLE_SIGNING_IDENTITY` | Code signing identity |
| `APPLE_CERTIFICATE` | Base64 `.p12` certificate |
| `APPLE_CERTIFICATE_PASSWORD` | Certificate password |
| `KEYCHAIN_PASSWORD` | Keychain password |
| `APPLE_API_ISSUER` | App Store Connect Issuer ID |
| `APPLE_API_KEY` | App Store Connect Key ID |
| `APPLE_API_KEY_PATH` | Path to `.p8` private key |
| `APPLE_ID` | Apple account email (alt notarization) |
| `APPLE_PASSWORD` | App-specific password (alt notarization) |
| `APPLE_TEAM_ID` | Team identifier (alt notarization) |

### Windows Signing

| Variable | Purpose |
|----------|---------|
| `WINDOWS_CERTIFICATE` | Base64 `.pfx` certificate |
| `WINDOWS_CERTIFICATE_PASSWORD` | Certificate password |
| `AZURE_CLIENT_ID` | Azure app registration client ID |
| `AZURE_TENANT_ID` | Azure directory tenant ID |
| `AZURE_CLIENT_SECRET` | Azure client secret |

### iOS Signing

| Variable | Purpose |
|----------|---------|
| `IOS_CERTIFICATE` | Base64 `.p12` certificate |
| `IOS_CERTIFICATE_PASSWORD` | Certificate password |
| `IOS_MOBILE_PROVISION` | Base64 provisioning profile |

### AppImage Signing

| Variable | Purpose |
|----------|---------|
| `SIGN` | Set to `1` to enable |
| `SIGN_KEY` | GPG Key ID |
| `APPIMAGETOOL_SIGN_PASSPHRASE` | GPG key password |
| `APPIMAGETOOL_FORCE_SIGN` | Set to `1` to fail on sign error |

### Android (via keystore.properties)

| Property | Purpose |
|----------|---------|
| `password` | Keystore password |
| `keyAlias` | Key alias |
| `storeFile` | Path to `.jks` keystore |

CI secrets: `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `ANDROID_KEY_BASE64`.

### Configuration Merging

Tauri deep-merges multiple config files. Only override fields you need:

```bash
cargo tauri build --config src-tauri/tauri.appstore.conf.json
```

Common pattern: `tauri.conf.json` (base), `tauri.appstore.conf.json` (Apple overrides), `tauri.microsoftstore.conf.json` (Microsoft overrides).
