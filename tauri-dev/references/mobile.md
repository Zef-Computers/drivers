# Tauri v2 Mobile Development Reference

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Project Setup](#2-project-setup)
3. [Development Workflow](#3-development-workflow)
4. [Platform Configuration](#4-platform-configuration)
5. [Capabilities and Permissions](#5-capabilities-and-permissions)
6. [Mobile-Specific Plugins](#6-mobile-specific-plugins)
7. [Deep Linking](#7-deep-linking)
8. [Plugin Development (Kotlin/Swift)](#8-plugin-development-kotlinswift)
9. [Code Signing](#9-code-signing)
10. [App Store Distribution](#10-app-store-distribution)
11. [Performance and Size Optimization](#11-performance-and-size-optimization)
12. [Debugging](#12-debugging)
13. [Desktop vs Mobile Differences](#13-desktop-vs-mobile-differences)
14. [IPC on Mobile](#14-ipc-on-mobile)
15. [Quick Reference](#15-quick-reference)

---

## 1. Prerequisites

### Android

**Required software:**
- Android Studio (with initial setup wizard completed)
- JDK (bundled with Android Studio)

**SDK Manager components** (install all via Android Studio > SDK Manager):
- Android SDK Platform
- Android SDK Platform-Tools
- NDK (Side by side)
- Android SDK Build-Tools
- Android SDK Command-line Tools

**Environment variables:**

```bash
# macOS
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Android/Sdk"
export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"

# Linux
export JAVA_HOME=/opt/android-studio/jbr
export ANDROID_HOME="$HOME/Android/Sdk"
export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"
```

**Rust targets:**
```bash
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

### iOS

macOS is required. Xcode (full version, not just Command Line Tools) must be installed.

**Rust targets:**
```bash
rustup target add aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim
```

**Dependencies:**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install cocoapods
```

---

## 2. Project Setup

### Scaffold a new project

```bash
npm create tauri-app@latest
# or
cargo create-tauri-app
```

### Initialize mobile targets

```bash
tauri android init   # generates src-tauri/gen/android/
tauri ios init       # generates src-tauri/gen/apple/
```

### Entry point configuration

The Rust entry point must include the mobile entry point attribute:

```rust
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![/* commands */])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

The `#[cfg_attr(mobile, tauri::mobile_entry_point)]` attribute is essential for proper initialization on mobile platforms.

---

## 3. Development Workflow

### Dev and build commands

```bash
# Development (hot reload)
tauri dev              # Desktop
tauri android dev      # Android
tauri ios dev          # iOS

# Production builds
tauri build                       # Desktop
tauri android build --aab         # AAB for Play Store
tauri android build --apk         # APK for testing
tauri ios build                   # iOS
tauri ios build --build-number 42 # iOS with build number
```

### Dev server configuration

`tauri.conf.json` must specify the frontend dev server:
```json
{
  "build": {
    "devUrl": "http://localhost:3000",
    "beforeDevCommand": "npm run dev"
  }
}
```

Use `frontendDist` instead of `devUrl` when serving static files without a dev server.

### iOS dev host

iOS development requires the `TAURI_DEV_HOST` environment variable. Physical devices need Xcode connection with IPv6 address selection. Use `--force-ip-prompt` for device selection.

### Android dev

Inspector is enabled by default on emulators. Physical devices require USB Debugging enabled in Developer Options. Use `chrome://inspect` for webview inspection.

### Architecture targeting

Builds compile for all supported architectures by default (`aarch64`, `armv7`, `i686`, `x86_64`). Restrict with `--target`:

```bash
tauri android build --target aarch64 --aab
```

Use `--split-per-abi` for separate bundles per architecture:
```bash
tauri android build --split-per-abi
```

---

## 4. Platform Configuration

### Platform-specific config files

These merge with and override the base `tauri.conf.json`:
- `tauri.android.conf.json` (or `Tauri.android.toml`)
- `tauri.ios.conf.json` (or `Tauri.ios.toml`)

### Android configuration

```json
{
  "bundle": {
    "android": {
      "minSdkVersion": 24,
      "versionCode": 1000000,
      "autoIncrementVersionCode": false
    }
  }
}
```

| Property | Default | Description |
|----------|---------|-------------|
| `minSdkVersion` | 24 | Minimum API level (Android 7.0) |
| `versionCode` | auto | Auto-calculated: `major * 1,000,000 + minor * 1,000 + patch` |
| `autoIncrementVersionCode` | false | Auto-increment from `tauri.properties` |

### iOS configuration

```json
{
  "bundle": {
    "iOS": {
      "minimumSystemVersion": "14.0",
      "bundleVersion": "1.0.0"
    }
  }
}
```

### iOS Info.plist

iOS-specific plist entries go in `src-tauri/Info.ios.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>NSCameraUsageDescription</key>
    <string>Read QR codes</string>
    <key>NSFaceIDUsageDescription</key>
    <string>Authenticate with biometric</string>
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>Your location is used to provide nearby services</string>
    <key>NFCReaderUsageDescription</key>
    <string>Read and write various NFC tags</string>
</dict>
</plist>
```

### Android manifest permissions

Plugins generally auto-add permissions. For GPS-dependent apps, manually add:
```xml
<uses-feature android:name="android.hardware.location.gps" android:required="true" />
```

---

## 5. Capabilities and Permissions

### Capability files

Capabilities control which APIs the frontend can access. Defined as JSON or TOML in `src-tauri/capabilities/`.

### Platform-specific capabilities

Separate desktop and mobile permissions using the `platforms` field:

**Desktop** (`src-tauri/capabilities/desktop.json`):
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "desktop-capability",
  "windows": ["main"],
  "platforms": ["linux", "macOS", "windows"],
  "permissions": [
    "core:path:default",
    "core:event:default",
    "core:window:default",
    "global-shortcut:allow-register"
  ]
}
```

**Mobile** (`src-tauri/capabilities/mobile.json`):
```json
{
  "$schema": "../gen/schemas/mobile-schema.json",
  "identifier": "mobile-capability",
  "windows": ["main"],
  "platforms": ["iOS", "android"],
  "permissions": [
    "nfc:allow-scan",
    "biometric:allow-authenticate",
    "barcode-scanner:allow-scan",
    "geolocation:allow-get-current-position",
    "haptics:allow-vibrate"
  ]
}
```

Valid `platforms` values: `linux`, `macOS`, `windows`, `iOS`, `android`.

### Remote API access

Remote sources can access Tauri commands when explicitly configured:
```json
{
  "$schema": "../gen/schemas/remote-schema.json",
  "identifier": "remote-tag-capability",
  "windows": ["main"],
  "remote": { "urls": ["https://*.tauri.app"] },
  "platforms": ["iOS", "android"],
  "permissions": ["nfc:allow-scan", "barcode-scanner:allow-scan"]
}
```

### Schema generation

Tauri auto-generates schemas in `gen/schemas/` (`desktop-schema.json`, `mobile-schema.json`) for IDE autocompletion.

### Security note

On Linux and Android, Tauri cannot distinguish between requests from an embedded `<iframe>` and the window itself. Be cautious with remote URL capabilities on these platforms.

---

## 6. Mobile-Specific Plugins

### Plugin support matrix

| Plugin | Android | iOS | Desktop |
|--------|---------|-----|---------|
| Barcode Scanner | Yes | Yes | No |
| Biometric | Yes | Yes | No |
| Geolocation | Yes | Yes | Limited |
| Haptics | Yes | Yes | No |
| NFC | Yes | Yes | No |
| Notifications | Yes | Yes | Yes |
| Deep Linking | Yes | Yes | Yes |

Most desktop plugins (Autostart, Clipboard, Dialog, File System, Global Shortcut, HTTP Client, Shell, SQL, Store, Updater) do NOT support mobile.

### Barcode Scanner

```bash
npm run tauri add barcode-scanner
```

Conditional init (mobile only):
```rust
#[cfg(mobile)]
app.handle().plugin(tauri_plugin_barcode_scanner::init());
```

iOS requires `NSCameraUsageDescription` in `Info.ios.plist`.

```javascript
import { scan, Format } from '@tauri-apps/plugin-barcode-scanner';
const result = await scan({ windowed: true, formats: [Format.QRCode] });
```

### Biometric

```bash
npm run tauri add biometric
```

```rust
#[cfg(mobile)]
app.handle().plugin(tauri_plugin_biometric::Builder::new().build());
```

iOS requires `NSFaceIDUsageDescription` in `Info.ios.plist`.

```javascript
import { checkStatus, authenticate } from '@tauri-apps/plugin-biometric';

const status = await checkStatus();
if (status.isAvailable) {
    await authenticate('Unlock this feature', {
        allowDeviceCredential: false,
        cancelTitle: "Cancel",
        title: 'Authenticate',
        subtitle: 'Verify your identity',
        confirmationRequired: true
    });
}
```

### Geolocation

```bash
npm run tauri add geolocation
```

```rust
#[cfg(mobile)]
app.handle().plugin(tauri_plugin_geolocation::init());
```

iOS requires `NSLocationWhenInUseUsageDescription`. Android auto-adds location permissions.

```javascript
import { checkPermissions, requestPermissions, getCurrentPosition, watchPosition }
  from '@tauri-apps/plugin-geolocation';

const perms = await checkPermissions();
if (perms.location !== 'granted') {
    await requestPermissions(['location']);
}
const position = await getCurrentPosition();
const watchId = await watchPosition((pos) => {
    console.log(pos.coords.latitude, pos.coords.longitude);
});
```

### Haptics

```bash
npm run tauri add haptics
```

```javascript
import { vibrate, impactFeedback, notificationFeedback, selectionFeedback }
  from '@tauri-apps/plugin-haptics';

await vibrate(500);
await impactFeedback('medium');
await notificationFeedback('success');
await selectionFeedback();
```

Note: Vibration behavior varies across Android devices.

### NFC

```bash
npm run tauri add nfc
```

iOS requires iOS 14+ and the `com.apple.developer.nfc.readersession.formats` entitlement with `TAG` value.

```javascript
import { isAvailable, scan, write, uriRecord } from '@tauri-apps/plugin-nfc';

const canScan = await isAvailable();
const tag = await scan({ type: 'ndef' }, {
    keepSessionAlive: false,
    message: 'Scan a NFC tag'
});
await write([uriRecord('https://tauri.app')], {
    kind: { type: 'ndef' },
    message: 'Scan a NFC tag'
});
```

### Notifications (mobile features)

**Actions** (mobile only) provide interactive buttons and text inputs:
```javascript
const actionTypes = [{
    id: 'reply',
    actions: [{
        id: 'reply-action',
        title: 'Reply',
        input: true,
        inputButtonTitle: 'Send',
        inputPlaceholder: 'Type a message...',
        foreground: true
    }]
}];
```

**Channels** (Android only) organize notifications with configurable importance, visibility, vibration, LED, and sounds. Channels must be created before sending notifications.

---

## 7. Deep Linking

### Install

```bash
npm run tauri add deep-link
```

### Custom URL schemes

No server verification needed:
```json
{
  "plugins": {
    "deep-link": {
      "mobile": [{ "scheme": ["myapp"], "appLink": false }]
    }
  }
}
```

### Verified app/universal links

Requires HTTPS server verification:
```json
{
  "plugins": {
    "deep-link": {
      "mobile": [{
        "scheme": ["https"],
        "host": "your.website.com",
        "pathPrefix": ["/open"],
        "appLink": true
      }]
    }
  }
}
```

**Android** requires `.well-known/assetlinks.json` on the server:
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "$APP_BUNDLE_ID",
    "sha256_cert_fingerprints": ["$CERT_FINGERPRINT"]
  }
}]
```

**iOS** requires `.well-known/apple-app-site-association`:
```json
{
  "applinks": {
    "details": [{
      "appIDs": ["$DEVELOPMENT_TEAM_ID.$APP_BUNDLE_ID"],
      "components": [{ "/": "/open/*" }]
    }]
  }
}
```

### Usage

```javascript
import { getCurrent, onOpenUrl } from '@tauri-apps/plugin-deep-link';

const startUrls = await getCurrent();
await onOpenUrl((urls) => console.log('Deep link:', urls));
```

```rust
use tauri_plugin_deep_link::DeepLinkExt;
app.deep_link().on_open_url(|event| {
    println!("URLs: {:?}", event.urls());
});
```

### Testing deep links

```bash
# iOS Simulator
xcrun simctl openurl booted https://<host>/path

# Android
adb shell am start -a android.intent.action.VIEW -d https://<host>/path <bundle-id>
```

---

## 8. Plugin Development (Kotlin/Swift)

### Architecture

Mobile plugins use a split architecture:
- `desktop.rs` -- Pure Rust for desktop
- `mobile.rs` -- Bridges to Kotlin/Swift
- `lib.rs` -- Shared code

### Android plugin (Kotlin)

```kotlin
@TauriPlugin
class ExamplePlugin(private val activity: Activity): Plugin(activity) {
    @Command
    fun openCamera(invoke: Invoke) {
        val ret = JSObject()
        ret.put("path", "/path/to/photo.jpg")
        invoke.resolve(ret)
    }
}
```

Commands run on the main thread by default. For long operations:
```kotlin
CoroutineScope(Dispatchers.IO).launch {
    val result = myLongRunningOperation()
    invoke.resolve(result)
}
```

Command arguments:
```kotlin
@InvokeArg
class OpenCameraArgs {
    lateinit var name: String    // Required
    var timeout: Int? = null     // Optional
    var quality: Int = 100       // Default value
}
```

### iOS plugin (Swift)

```swift
class ExamplePlugin: Plugin {
    @objc public func openCamera(_ invoke: Invoke) throws {
        invoke.resolve(["path": "/path/to/photo.jpg"])
    }
}
```

Arguments must implement `Decodable` (default values NOT supported on iOS):
```swift
struct OpenCameraArgs: Decodable {
    let requiredArg: String
    var timeout: Int?
}
```

### Calling Rust from native code

**Android (JNI):**
```kotlin
System.loadLibrary("app_lib")
external fun helloWorld(name: String): String?
```

```rust
#[no_mangle]
pub extern "system" fn Java_com_example_HelloWorld_helloWorld(
    mut env: JNIEnv, _class: JClass, name: JString,
) -> jstring {
    // Implementation
}
```

**iOS (FFI):**
```swift
@_silgen_name("hello_world_ffi")
private static func helloWorldFFI(_ name: UnsafePointer<CChar>)
    -> UnsafeMutablePointer<CChar>?
```

```rust
#[no_mangle]
pub unsafe extern "C" fn hello_world_ffi(c_name: *const c_char) -> *mut c_char {
    // Implementation
}
```

### Calling mobile commands from Rust

```rust
impl<R: Runtime> ExamplePlugin<R> {
    pub fn open_camera(&self, payload: CameraRequest) -> crate::Result<Photo> {
        self.0.run_mobile_plugin("openCamera", payload).map_err(Into::into)
    }
}
```

### Plugin events (native to JS)

```kotlin
// Android
trigger("camera-opened", JSObject().put("ready", true))
```

```swift
// iOS
trigger("camera-opened", data: ["ready": true])
```

```javascript
import { addPluginListener } from '@tauri-apps/api/core';
await addPluginListener('my-plugin', 'camera-opened', (event) => {
    console.log('Camera ready:', event.ready);
});
```

### Plugin permissions

**Android:**
```kotlin
@TauriPlugin(
    permissions = [
        Permission(
            strings = [Manifest.permission.POST_NOTIFICATIONS],
            alias = "postNotification"
        )
    ]
)
class MyPlugin(private val activity: Activity): Plugin(activity) {}
```

**iOS:**
```swift
@objc open func checkPermissions(_ invoke: Invoke) {
    invoke.resolve(["postNotification": "prompt"])
}

@objc open func requestPermissions(_ invoke: Invoke) {
    invoke.resolve(["postNotification": "granted"])
}
```

### Lifecycle events

- `load` -- Called when plugin initializes in WebView
- `onNewIntent` (Android only) -- Triggered on activity relaunch (notification, deep link)

### Android 16KB memory pages

For NDK versions below 28, add to `.cargo/config.toml`:
```toml
[target.aarch64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384"]
```

---

## 9. Code Signing

### Android

**Create keystore:**
```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA \
  -keysize 2048 -validity 10000 -alias upload
```

Never commit the keystore to source control.

**Configure signing** in `src-tauri/gen/android/keystore.properties`:
```properties
storePassword=<password>
keyPassword=<password>
keyAlias=upload
storeFile=<path-to-keystore.jks>
```

**Modify `build.gradle.kts`:**
```kotlin
import java.io.FileInputStream

val keystorePropertiesFile = rootProject.file("keystore.properties")
val keystoreProperties = Properties()
keystoreProperties.load(FileInputStream(keystorePropertiesFile))

android {
    signingConfigs {
        create("release") {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }
    buildTypes {
        getByName("release") {
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

For CI/CD, store credentials as secrets and generate `keystore.properties` programmatically.

### iOS

**Prerequisites:** Apple Developer Program ($99/year), registered bundle identifier, signing certificate, provisioning profile.

**Automatic signing (local dev):** Register Apple account in Xcode Settings > Accounts.

**CI/CD automatic signing** -- set environment variables:
- `APPLE_API_ISSUER` (Issuer ID)
- `APPLE_API_KEY` (Key ID)
- `APPLE_API_KEY_PATH` (path to private key file)

**Manual signing** -- set environment variables:
- `IOS_CERTIFICATE`: base64-encoded `.p12` certificate
- `IOS_CERTIFICATE_PASSWORD`: export password
- `IOS_MOBILE_PROVISION`: base64-encoded provisioning profile

**Certificate types:**

| Distribution Method | Certificate Type |
|---------------------|-----------------|
| Debugging | Apple Development or iOS App Development |
| App Store | Apple Distribution or iOS Distribution |
| Ad Hoc | Apple Distribution or iOS Distribution |

**Prepare certificate:**
1. Create Apple Distribution certificate at developer.apple.com
2. Download and install to Keychain
3. Export key as `.p12`
4. Convert: `base64 -i certificate.p12 | pbcopy`

**Prepare provisioning profile:**
1. Create App ID matching your `identifier` in tauri.conf.json
2. Generate profile (use "App Store Connect" type)
3. Convert: `base64 -i profile.mobileprovision | pbcopy`

---

## 10. App Store Distribution

### Google Play Store

- Requires Play Console developer account and code signing (see Section 9)
- Build AAB: `tauri android build --aab`
- Output: `gen/android/app/build/outputs/bundle/universalRelease/app-universal-release.aab`
- Version code max: 2,100,000,000
- Default minimum SDK: 24 (Android 7.0)
- Upload AAB manually through Play Console for initial verification

### Apple App Store

- Requires Apple Developer Program membership and valid code signing
- Build: `tauri ios build` (use `--build-number <N>` to set build number)
- Bundle identifier must be registered in App Store Connect
- App Store Connect listing must be created before upload

---

## 11. Performance and Size Optimization

### Binary size (Cargo.toml)

```toml
[profile.release]
codegen-units = 1      # Better LLVM optimization
lto = true             # Link-time optimization
opt-level = "s"        # Optimize for size ("3" for speed)
panic = "abort"        # Reduce overhead
strip = true           # Remove debug symbols
```

Nightly Rust adds `trim-paths = "all"` for path stripping.

### Remove unused commands (Tauri 2.4+)

```json
{
  "build": {
    "removeUnusedCommands": true
  }
}
```

Uses capability allowlists to eliminate unreferenced commands from the binary.

### Architecture-specific builds

```bash
tauri android build --target aarch64 --aab        # ARM64 only
tauri android build --split-per-abi                # Separate APKs
```

### Webview considerations

Mobile uses the system webview (no bundled engine), keeping binary size small. WKWebView on iOS, Android System WebView on Android. Webview capabilities depend on OS version.

---

## 12. Debugging

### Android

- **Emulators:** Inspector enabled by default
- **Physical devices:** Enable USB Debugging in Developer Options
- **Chrome DevTools:** `chrome://inspect` to connect to webview
- **Rust logging:** `println!()` visible via `adb logcat`

### iOS

- **Simulator:** `tauri ios dev`
- **Physical devices:** Connect via Xcode, select IPv6 address, use `--force-ip-prompt`
- **Safari Web Inspector:** Enable on device/simulator, then Safari > Develop menu

### Debug builds

```bash
tauri android build --debug
tauri ios build --debug
```

Debug builds enable: WebView inspector, debug symbols, Rust backtrace, unoptimized code for breakpoint debugging.

### Programmatic DevTools

```rust
use tauri::Manager;
let webview = app.get_webview_window("main").unwrap();
webview.open_devtools();
```

---

## 13. Desktop vs Mobile Differences

| Aspect | Desktop | Mobile |
|--------|---------|--------|
| Entry point | `fn main()` | `#[cfg_attr(mobile, tauri::mobile_entry_point)]` |
| Webview | WebKit2GTK / WebView2 / WKWebView | Android WebView / WKWebView |
| Window model | Multiple windows | Single window (typically) |
| Binary output | Native binary | APK/AAB (Android), IPA (iOS) |
| IPC | `invoke()` + events | Identical to desktop |
| Config overrides | None | `tauri.android.conf.json`, `tauri.ios.conf.json` |

### Conditional compilation

```rust
#[cfg(mobile)]
app.handle().plugin(tauri_plugin_barcode_scanner::init());

#[cfg(desktop)]
app.handle().plugin(tauri_plugin_global_shortcut::init());
```

### Plugin landscape

Most plugins are desktop-only. Mobile-exclusive: Barcode Scanner, Biometric, Haptics, NFC. Cross-platform with mobile-specific features: Geolocation, Notifications, Deep Linking.

---

## 14. IPC on Mobile

Commands, events, channels, and array buffers all work identically on desktop and mobile. The same `invoke()` API and event system are used on all platforms.

```rust
#[tauri::command]
fn greet(name: String) -> String {
    format!("Hello, {}!", name)
}
```

```javascript
import { invoke } from '@tauri-apps/api/core';
const message = await invoke('greet', { name: 'World' });
```

For streaming data, use channels:
```rust
#[tauri::command]
async fn load_data(reader: tauri::ipc::Channel<&[u8]>) {
    let mut file = tokio::fs::File::open("data.bin").await.unwrap();
    let mut chunk = vec![0; 4096];
    loop {
        let len = file.read(&mut chunk).await.unwrap();
        if len == 0 { break; }
        reader.send(&chunk[..len]).unwrap();
    }
}
```

For optimized binary transfer, use `tauri::ipc::Response` to avoid JSON serialization:
```rust
#[tauri::command]
fn read_binary() -> tauri::ipc::Response {
    let data = std::fs::read("/path/to/file").unwrap();
    tauri::ipc::Response::new(data)
}
```

---

## 15. Quick Reference

### Essential commands

```bash
# Prerequisites
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
rustup target add aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim

# Initialize
tauri android init
tauri ios init

# Development
tauri android dev
tauri ios dev

# Production builds
tauri android build --aab              # Play Store
tauri android build --apk              # Testing
tauri android build --split-per-abi    # Split by architecture
tauri android build --target aarch64   # Specific architecture
tauri ios build                        # iOS
tauri ios build --build-number 42      # With build number

# Debug builds
tauri android build --debug
tauri ios build --debug

# Deep link testing
xcrun simctl openurl booted https://example.com/path
adb shell am start -a android.intent.action.VIEW -d https://example.com/path com.example.app
```

### File locations

```
src-tauri/
  tauri.conf.json              # Main config
  tauri.android.conf.json      # Android overrides
  tauri.ios.conf.json          # iOS overrides
  Info.ios.plist               # iOS plist entries
  Cargo.toml                   # Rust dependencies
  capabilities/
    desktop.json               # Desktop permissions
    mobile.json                # Mobile permissions
  gen/
    android/                   # Generated Android project
      keystore.properties      # Signing config (DO NOT COMMIT)
      app/build.gradle.kts     # Gradle build config
    apple/                     # Generated iOS/macOS project
    schemas/
      desktop-schema.json      # Desktop permission schema
      mobile-schema.json       # Mobile permission schema
```
