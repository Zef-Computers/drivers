# Tauri v2 Configuration, Testing & Development Workflow

Quick-reference for tauri.conf.json schema, Cargo.toml config, environment variables, debugging, testing, and development workflow.

---

## Table of Contents

1. [Configuration Files Overview](#1-configuration-files-overview)
2. [tauri.conf.json Schema](#2-tauriconfjson-schema)
3. [Cargo.toml Configuration](#3-cargotoml-configuration)
4. [Environment Variables](#4-environment-variables)
5. [ACL: Permissions, Capabilities, Scopes](#5-acl-permissions-capabilities-scopes)
6. [Development Workflow & Hot Reload](#6-development-workflow--hot-reload)
7. [Debugging Techniques](#7-debugging-techniques)
8. [Testing](#8-testing)

---

## 1. Configuration Files Overview

Primary config: `src-tauri/tauri.conf.json` (also JSON5 via `config-json5` feature, TOML via `config-toml` as `Tauri.toml`).

**Platform-specific overrides** (JSON Merge Patch, RFC 7396 -- arrays replace entirely, objects deep-merge):
`tauri.linux.conf.json`, `tauri.windows.conf.json`, `tauri.macos.conf.json`, `tauri.android.conf.json`, `tauri.ios.conf.json`

**CLI config extension** for build flavors:

```bash
npm run tauri build -- --config src-tauri/tauri.beta.conf.json
bun tauri build --config '{"productName":"My App Beta","identifier":"com.myorg.myapp.beta"}'
```

**Source control**: Commit `Cargo.lock`, `Cargo.toml`, and frontend lock files. Exclude `src-tauri/target/`.

---

## 2. tauri.conf.json Schema

### 2.1 Top-Level Properties

| Property | Type | Description |
|----------|------|-------------|
| `productName` | `string?` | Display name for window titles and bundles |
| `version` | `string?` | Semver string or path to `package.json` |
| `identifier` | `string` **(required)** | Reverse domain ID (e.g., `com.mycompany.myapp`) |
| `mainBinaryName` | `string?` | Override main binary filename |
| `app` | `AppConfig` | Windows, security, tray, runtime settings |
| `build` | `BuildConfig` | Dev URL, commands, features |
| `bundle` | `BundleConfig` | Targets, icons, signing, installers |
| `plugins` | `object` | Plugin-specific config (key per plugin) |

### 2.2 AppConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `windows` | `WindowConfig[]` | `[]` | Windows created at startup |
| `security` | `SecurityConfig` | -- | CSP, capabilities, asset protocol |
| `trayIcon` | `TrayIconConfig?` | `null` | System tray icon |
| `withGlobalTauri` | `boolean` | `false` | Inject API on `window.__TAURI__` |
| `macOSPrivateApi` | `boolean` | `false` | Enable private APIs (transparent bg, fullscreen+decorations) |

### 2.3 WindowConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `label` | `string` | `"main"` | Unique window identifier |
| `url` | `WebviewUrl` | -- | URL or path to load |
| `title` | `string` | -- | Title bar text |
| `width`/`height` | `number` | -- | Initial size (logical px) |
| `minWidth`/`minHeight` | `number` | -- | Minimum size constraints |
| `maxWidth`/`maxHeight` | `number` | -- | Maximum size constraints |
| `x`/`y` | `number` | -- | Initial position |
| `resizable` | `boolean` | `true` | Allow resizing |
| `fullscreen` | `boolean` | `false` | Launch fullscreen |
| `visible` | `boolean` | `true` | Show on creation |
| `transparent` | `boolean` | `false` | Enable transparency (has perf cost) |
| `decorations` | `boolean` | `true` | Native title bar/borders |
| `alwaysOnTop` | `boolean` | `false` | Keep above other windows |
| `center` | `boolean` | `false` | Center on screen |
| `focus` | `boolean` | `true` | Focus on creation |
| `create` | `boolean` | `true` | Create at app startup |
| `titleBarStyle` | `string` | -- | `"visible"`, `"transparent"`, `"overlay"` |
| `theme` | `string` | -- | `"light"`, `"dark"`, `"system"` |
| `windowEffects` | `object` | -- | Platform visual effects (vibrancy, mica, blur) |

### 2.4 SecurityConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pattern` | `PatternKind` | `"brownfield"` | `"brownfield"` (default) or `"isolation"` (restrictive, AES-GCM encrypted IPC) |
| `capabilities` | `Capability[]` | `[]` | Permission capability references |
| `csp` | `CspConfig` | -- | Content Security Policy |
| `freezePrototype` | `boolean` | `false` | Freeze `Object.prototype` |
| `headers` | `HeaderConfig` | -- | HTTP headers for webview responses (v2.1.0+) |
| `assetProtocol` | `object` | disabled | `{ enable, scope }` for file access |

**CSP example** (local scripts auto-hashed; styles/external scripts get nonces; WASM needs `'wasm-unsafe-eval'`):

```json
{
  "app": {
    "security": {
      "csp": {
        "default-src": "'self' customprotocol: asset:",
        "connect-src": "ipc: http://ipc.localhost",
        "img-src": "'self' asset: http://asset.localhost blob: data:",
        "style-src": "'unsafe-inline' 'self'"
      }
    }
  }
}
```

**Headers example (enable SharedArrayBuffer):**

```json
{ "app": { "security": { "headers": {
  "Cross-Origin-Opener-Policy": "same-origin",
  "Cross-Origin-Embedder-Policy": "require-corp"
}}}}
```

### 2.5 BuildConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `devUrl` | `string?` | `null` | Dev server URL (e.g., `http://localhost:1420`) |
| `frontendDist` | `string?` | `null` | Path to built frontend assets |
| `beforeDevCommand` | `string/object?` | `null` | Script before `tauri dev` |
| `beforeBuildCommand` | `string/object?` | `null` | Script before `tauri build` |
| `beforeBundleCommand` | `string/object?` | `null` | Script before bundling |
| `features` | `string[]?` | `null` | Additional Cargo feature flags |
| `additionalWatchFolders` | `string[]` | `[]` | Extra paths to watch in dev |
| `removeUnusedCommands` | `boolean` | `false` | Strip unused plugin commands from binary |

**Object form for commands:** `{ "script": "npm run dev", "cwd": "./frontend", "wait": false }`

### 2.6 BundleConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `active` | `boolean` | `false` | Enable bundling |
| `targets` | `string[]/"all"` | `"all"` | `"deb"`, `"rpm"`, `"appimage"`, `"nsis"`, `"msi"`, `"dmg"`, `"app"` |
| `icon` | `string[]` | `[]` | Icon file paths |
| `resources` | `object?` | `null` | Additional resource files to bundle |
| `externalBin` | `string[]?` | `null` | Sidecar binaries |
| `createUpdaterArtifacts` | `bool` | `false` | Generate updater signatures |

**Platform sub-configs:** `bundle.windows` (signing, webviewInstallMode, nsis, wix), `bundle.macOS` (minimumSystemVersion=`"10.13"`, hardenedRuntime, dmg), `bundle.linux` (deb, rpm, appimage), `bundle.android` (minSdkVersion=`24`), `bundle.iOS` (minimumSystemVersion=`"14.0"`)

### 2.7 PluginConfig

```json
{
  "plugins": {
    "fs": { "scope": { "allow": ["$APPDATA/**"], "deny": ["$APPDATA/databases/**"] } },
    "shell": { "open": true },
    "http": { "scope": ["https://api.example.com/*"] }
  }
}
```

### 2.8 Complete Minimal Example

```json
{
  "identifier": "com.example.myapp",
  "build": {
    "devUrl": "http://localhost:1420",
    "frontendDist": "../dist",
    "beforeDevCommand": "npm run dev",
    "beforeBuildCommand": "npm run build"
  },
  "app": {
    "windows": [{ "title": "My App", "width": 1024, "height": 768, "center": true }],
    "security": { "csp": { "default-src": "'self'", "style-src": "'self' 'unsafe-inline'" } }
  },
  "bundle": {
    "active": true, "targets": "all",
    "icon": ["icons/32x32.png", "icons/128x128.png", "icons/icon.icns", "icons/icon.ico"]
  }
}
```

---

## 3. Cargo.toml Configuration

```toml
[package]
name = "my-tauri-app"
version = "0.1.0"
edition = "2021"

[build-dependencies]
tauri-build = { version = "2.0", features = [] }

[dependencies]
tauri = { version = "2.0", features = [] }
tauri-plugin-opener = "2.0"
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[features]
default = ["custom-protocol"]
custom-protocol = ["tauri/custom-protocol"]
```

**Version sync**: `tauri-build` and `tauri` must share the same minor version as the Tauri CLI. The `features=[]` in `tauri` auto-updates during `dev` and `build`.

**Key features**: `custom-protocol` (production protocol handler), `devtools` (WebView DevTools in release -- prevents App Store submission), `config-json5`, `config-toml`, `isolation`.

**build.rs** registers commands for ACL:

```rust
fn main() {
    tauri_build::AppManifest::new()
        .commands(&["your_command", "another_command"])
        .build();
}
```

---

## 4. Environment Variables

### CLI & Dev

| Variable | Purpose |
|----------|---------|
| `CI` | Non-interactive CLI mode |
| `TAURI_CLI_CONFIG_DEPTH` | Directory levels to search for config |
| `TAURI_CLI_PORT` | Built-in dev server port |
| `TAURI_CLI_NO_DEV_SERVER_WAIT` | Skip waiting for frontend dev server |
| `TAURI_DEV_HOST` | Dev server host for mobile |
| `TAURI_WEBVIEW_AUTOMATION` | Enable WebView automation (Linux only) |
| `RUST_BACKTRACE` | `1` for basic, `full` for verbose stack traces |

### Code Signing

| Variable | Purpose |
|----------|---------|
| `TAURI_SIGNING_PRIVATE_KEY` | Private key for signing bundles |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Password for signing key |
| `APPLE_CERTIFICATE` / `APPLE_CERTIFICATE_PASSWORD` | macOS code signing |
| `APPLE_ID` / `APPLE_PASSWORD` / `APPLE_TEAM_ID` | Notarization credentials |
| `APPLE_API_KEY` / `APPLE_API_ISSUER` | JWT alternative for notarization |
| `TAURI_WINDOWS_SIGNTOOL_PATH` | Path to signtool.exe |

### Hook Command Variables (Auto-Set)

Set during `beforeDevCommand`/`beforeBuildCommand`: `TAURI_ENV_DEBUG`, `TAURI_ENV_TARGET_TRIPLE`, `TAURI_ENV_ARCH`, `TAURI_ENV_PLATFORM`, `TAURI_ENV_FAMILY`.

---

## 5. ACL: Permissions, Capabilities, Scopes

Three-tier security enforced by the Runtime Authority on every IPC command:
1. **Permissions** -- control which commands are accessible
2. **Capabilities** -- bundle permissions, bind to specific windows
3. **Scopes** -- fine-grained allow/deny lists (deny always supersedes allow)

### Permissions

Custom permissions in `src-tauri/permissions/<id>.toml` (TOML only):

```toml
[[permission]]
identifier = "my-identifier"
description = "What this grants"
commands.allow = ["read_file", "list_dir"]

[[scope.allow]]
my-scope = "$HOME/*"
[[scope.deny]]
my-scope = "$HOME/secret"
```

**Naming**: `<plugin>:default`, `<plugin>:allow-<cmd>`, `<plugin>:deny-<cmd>`. The `tauri-plugin-` prefix is auto-prepended.

**Permission sets**: `[[set]] identifier = "my-set" permissions = ["fs:read-files", "fs:scope-home"]`

**Core permissions**: `core:default`, `core:path:default`, `core:window:default`, `core:event:default`, `core:app:default`, etc.

### Capabilities

JSON or TOML files in `src-tauri/capabilities/` (auto-discovered unless explicitly listed in `app.security.capabilities`):

```json
{
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:read-files",
    {
      "identifier": "fs:scope",
      "allow": [{ "path": "$APPDATA/**" }],
      "deny": [{ "path": "$APPDATA/secrets/**" }]
    }
  ]
}
```

Optional fields: `"platforms": ["linux", "macOS", "windows"]`, `"remote": { "urls": ["https://*.myapi.com"] }`.

---

## 6. Development Workflow & Hot Reload

### Dev Commands

```bash
bun run tauri dev        # Desktop
tauri android dev        # Android
tauri ios dev            # iOS
tauri ios dev 'iPhone 15'  # Specific simulator
tauri ios dev --open     # Open in Xcode
```

First build is slow (Rust dependency compilation). Subsequent builds only recompile your code.

### Hot Reload

- **Frontend**: Automatic via dev server HMR (`devUrl` -> `http://localhost:1420`)
- **Rust**: Auto-watches `src-tauri/src/`, rebuilds and restarts. Disable with `--no-watch`
- **File watching**: `.taurignore` in `src-tauri/` (gitignore syntax); `build.additionalWatchFolders` for extra paths

### Mobile Dev Server Config

```typescript
const host = process.env.TAURI_DEV_HOST;
export default {
  server: {
    host: host || false,
    hmr: host ? { protocol: 'ws', host, port: 1421 } : undefined
  }
};
```

### Web Inspector

| Platform | Shortcut | Engine |
|----------|----------|--------|
| macOS | `Cmd+Option+I` | Safari Inspector |
| Windows | `Ctrl+Shift+I` | Edge DevTools |
| Linux | `Ctrl+Shift+I` | WebKitGTK Inspector |
| iOS | Safari > Develop menu | Safari Inspector |
| Android | `chrome://inspect` | Chrome DevTools |

---

## 7. Debugging Techniques

### Development-Only Code

```rust
#[cfg(dev)]
fn dev_only_function() { /* only in dev mode */ }

if tauri::is_dev() { /* runtime check */ }

#[cfg(debug_assertions)]
fn debug_only() { /* dev mode AND `tauri build --debug` */ }
```

### Stack Traces

```bash
RUST_BACKTRACE=1 tauri dev     # Basic traces
RUST_BACKTRACE=full tauri dev  # Full verbose traces
```

### Programmatic DevTools

```rust
use tauri::Manager;
tauri::Builder::default()
    .setup(|app| {
        #[cfg(debug_assertions)]
        { app.get_webview_window("main").unwrap().open_devtools(); }
        Ok(())
    })
```

### Production Debugging

`tauri build --debug` creates a debug binary with inspector. Or enable DevTools in release (prevents App Store submission):

```toml
tauri = { version = "2.0", features = ["devtools"] }
```

### Native Debugging

VS Code with CodeLLDB extension or CLion for Rust breakpoints.

### Mobile

- **iOS**: Safari (enable "Show features for web developers"); Xcode for native
- **Android**: `chrome://inspect` (enable USB Debugging for physical devices)

---

## 8. Testing

### Three Approaches

1. **Frontend API mocking** -- `@tauri-apps/api/mocks` for isolated unit tests
2. **Rust mock runtime** -- `tauri::test::mock_builder` for backend logic
3. **WebDriver E2E** -- `tauri-driver` (Windows + Linux only; no macOS support)

### Frontend API Mocking

Always call `clearMocks()` after each test.

```typescript
import { mockIPC, clearMocks } from "@tauri-apps/api/mocks";
import { invoke } from "@tauri-apps/api/core";

afterEach(() => { clearMocks(); });

test("invoke command", async () => {
  mockIPC((cmd, args) => {
    if (cmd === "add") return (args.a as number) + (args.b as number);
  });
  expect(await invoke("add", { a: 12, b: 15 })).toBe(27);
});
```

**Mock with spy:**

```typescript
const spy = vi.spyOn(window.__TAURI_INTERNALS__, "invoke");
expect(invoke("add", { a: 12, b: 15 })).resolves.toBe(27);
expect(spy).toHaveBeenCalled();
```

**Mock sidecar/shell:**

```typescript
mockIPC(async (cmd, args) => {
  if (args.message.cmd === 'execute') {
    const emitter = window[`_${args.message.onEventFn}`];
    emitter({ event: 'Stdout', payload: 'some data' });
    emitter({ event: 'Terminated', payload: { code: 0, signal: 'kill' } });
  }
});
```

**Mock events (v2.7.0+):**

```typescript
mockIPC(() => {}, { shouldMockEvents: true });
const handler = vi.fn();
listen('test-event', handler);
emit('test-event', { foo: 'bar' });
expect(handler).toHaveBeenCalledWith({ event: 'test-event', payload: { foo: 'bar' } });
```

**Mock windows:**

```typescript
mockWindows('main', 'second', 'third');
const { getCurrent, getAll } = await import('@tauri-apps/api/webviewWindow');
expect(getCurrent()).toHaveProperty('label', 'main');
```

### Rust Mock Runtime

```rust
#[cfg(test)]
mod tests {
    use tauri::test::{mock_builder, MockRuntime};

    #[test]
    fn test_command() {
        let app = mock_builder()
            .invoke_handler(tauri::generate_handler![my_command])
            .build(MockRuntime)
            .expect("failed to build app");
    }
}
```

### WebDriver E2E

Install: `cargo install tauri-driver --locked`. Linux needs `webkit2gtk-driver`; Windows needs Edge Driver matching exact Edge version.

**WebdriverIO config:**

```javascript
export const config = {
  host: '127.0.0.1', port: 4444,
  specs: ['./test/specs/**/*.js'],
  maxInstances: 1,
  capabilities: [{ 'tauri:options': { application: '../src-tauri/target/debug/tauri-app' } }],
  framework: 'mocha',
  mochaOpts: { ui: 'bdd', timeout: 60000 },
};
```

**Test:**

```javascript
describe('Hello Tauri', () => {
  it('should be cordial', async () => {
    const text = await $('body > h1').getText();
    expect(text).toMatch(/^[hH]ello/);
  });
});
```

### CI/CD

Use `tauri-action` for GitHub Actions. Set `CI` env var for non-interactive mode.
