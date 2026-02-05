# Tauri v2 Getting Started Reference

> For Claude Code agents assisting with Tauri v2 desktop and mobile development.

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Prerequisites by Platform](#2-prerequisites-by-platform)
3. [Project Creation](#3-project-creation)
4. [Project Structure and Configuration](#4-project-structure-and-configuration)
5. [Frontend Integration (Vite)](#5-frontend-integration-vite)
6. [Commands (Rust-JS IPC)](#6-commands-rust-js-ipc)
7. [Events (Fire-and-Forget IPC)](#7-events-fire-and-forget-ipc)
8. [Security: Permissions, Capabilities, Scopes](#8-security-permissions-capabilities-scopes)
9. [Development Workflow](#9-development-workflow)
10. [Architecture and Optimization](#10-architecture-and-optimization)
11. [Migration from v1 to v2](#11-migration-from-v1-to-v2)

---

## 1. Quick Start

Tauri v2 builds small, fast desktop and mobile apps. The frontend (HTML/CSS/JS) renders in the OS-native webview. The backend is Rust with full system access. IPC is JSON-serialized message passing.

```bash
bun create tauri-app        # interactive: framework, language, package manager
cd my-project && bun install
bun run tauri dev            # first run downloads Rust deps -- takes minutes
```

Key facts: uses OS webview (not bundled browser), apps can be under 600KB, v2 is plugin-centric (most v1 core APIs are now separate packages), same codebase targets desktop and mobile.

---

## 2. Prerequisites by Platform

**All platforms** need the Rust toolchain:
```bash
# Linux/macOS
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
# Windows
winget install --id Rustlang.Rustup && rustup default stable-msvc
```

Node.js LTS required only for JS frontend frameworks. Use `corepack enable` for alt package managers.

**macOS:** `xcode-select --install` (full Xcode only for iOS).

**Linux (Debian/Ubuntu):**
```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file \
  libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

**Linux (Arch):**
```bash
sudo pacman -S webkit2gtk-4.1 base-devel curl wget file openssl \
  appmenu-gtk-module libappindicator-gtk3 librsvg xdotool
```

**Linux (Fedora):**
```bash
sudo dnf install webkit2gtk4.1-devel openssl-devel curl wget file \
  libappindicator-gtk3-devel librsvg2-devel libxdo-devel
```

**Windows:** Microsoft C++ Build Tools ("Desktop development with C++"). WebView2 Runtime is pre-installed on Win 10 1803+.

**Mobile (optional):** Android requires Android Studio + `JAVA_HOME`/`ANDROID_HOME`/`NDK_HOME` env vars + Rust targets (`rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android`). iOS (macOS only) requires `rustup target add aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim` and `brew install cocoapods`.

---

## 3. Project Creation

### create-tauri-app (Recommended)

```bash
bun create tauri-app          # also: npm create tauri-app@latest / pnpm / yarn
cargo install create-tauri-app --locked && cargo create-tauri-app
```

Prompts: project name, bundle ID (e.g., `com.mycompany.app`), frontend language, package manager, UI template. Templates: vanilla, Vue, Svelte, React, SolidJS, Angular, Preact, Yew, Leptos, Sycamore.

### Add Tauri to Existing Project

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app && npm install
npm install -D @tauri-apps/cli@latest
npx tauri init    # creates src-tauri/ directory
npx tauri dev
```

`tauri init` prompts for app name, window title, web assets location, dev server URL, frontend dev/build commands.

---

## 4. Project Structure and Configuration

### Standard Layout

```
my-tauri-app/
├── src/                      # Frontend source
├── src-tauri/                # Rust backend
│   ├── Cargo.toml            # Rust deps (COMMIT this + Cargo.lock)
│   ├── tauri.conf.json       # Main config
│   ├── capabilities/         # Security capability definitions
│   │   └── default.json
│   ├── icons/
│   ├── src/
│   │   ├── lib.rs            # Shared entry (mobile + desktop)
│   │   └── main.rs           # Desktop entry point
│   └── gen/schemas/          # Generated JSON schemas for IDE
├── dist/                     # Built frontend assets
├── package.json
└── vite.config.ts
```

Do NOT commit `src-tauri/target/`.

### Core tauri.conf.json

```json
{
  "productName": "My App",
  "version": "0.1.0",
  "identifier": "com.mycompany.myapp",
  "mainBinaryName": "my-app",
  "build": {
    "beforeDevCommand": "npm run dev",
    "beforeBuildCommand": "npm run build",
    "devUrl": "http://localhost:5173",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [{ "label": "main", "title": "My App", "width": 800, "height": 600 }],
    "security": { "capabilities": [] },
    "withGlobalTauri": false
  },
  "bundle": { "active": true, "targets": "all", "icon": ["icons/icon.icns", "icons/icon.ico"] },
  "plugins": {}
}
```

**Config formats:** JSON (default), JSON5 (`config-json5` feature), TOML (`config-toml` feature). **Platform overrides:** `tauri.{linux,windows,macos,android,ios}.conf.json`.

**Key fields:** `identifier` (required, reverse domain), `build.devUrl` (must match Vite port), `build.frontendDist` (compiled assets path), `build.removeUnusedCommands` (strip unused commands, v2.4+), `app.security.capabilities` (permission grants), `app.security.pattern` (`brownfield` default or `isolation`), `app.withGlobalTauri` (inject `window.__TAURI__`).

**Hook env vars** (available in `beforeDevCommand` etc.): `TAURI_ENV_PLATFORM`, `TAURI_ENV_ARCH`, `TAURI_ENV_DEBUG`, `TAURI_ENV_TARGET_TRIPLE`.

---

## 5. Frontend Integration (Vite)

Tauri serves static HTML/CSS/JS to its webview. Supports SPA, SSG, MPA. **SSR is NOT supported.** Vite is the recommended bundler.

### vite.config.ts

```typescript
import { defineConfig } from 'vite';
const host = process.env.TAURI_DEV_HOST;

export default defineConfig({
  clearScreen: false,
  server: {
    port: 5173,
    strictPort: true,
    host: host || false,
    hmr: host ? { protocol: 'ws', host, port: 1421 } : undefined,
    watch: { ignored: ['**/src-tauri/**'] },
  },
  envPrefix: ['VITE_', 'TAURI_ENV_*'],
  build: {
    target: process.env.TAURI_ENV_PLATFORM == 'windows' ? 'chrome105' : 'safari13',
    minify: !process.env.TAURI_ENV_DEBUG ? 'esbuild' : false,
    sourcemap: !!process.env.TAURI_ENV_DEBUG,
  },
});
```

`port` must match `devUrl`. `strictPort` prevents fallback. `host` adapts to `TAURI_DEV_HOST` for mobile. `ignored` prevents Vite rebuild on Rust changes. `envPrefix` exposes env vars via `import.meta.env`. Build targets: Chrome 105+ (Windows WebView2), Safari 13+ (macOS/Linux).

Meta-frameworks (Next.js, Nuxt, SvelteKit, Qwik) work in SSG/SPA mode only.

---

## 6. Commands (Rust-JS IPC)

Commands are the primary IPC mechanism: request/response, type-safe via serde, with return values.

### Basic Command

```rust
#[tauri::command]
fn greet(name: String) -> String {
    format!("Hello, {}!", name)
}

tauri::Builder::default()
    .invoke_handler(tauri::generate_handler![greet])
    .run(tauri::generate_context!()).expect("error")
```

```typescript
import { invoke } from '@tauri-apps/api/core';
const message = await invoke('greet', { name: 'World' });
```

Command names must be unique. Functions in `lib.rs` cannot be `pub` (macro limitation). JS uses camelCase keys; use `#[tauri::command(rename_all = "snake_case")]` for snake_case.

### Error Handling

```rust
#[derive(Debug, thiserror::Error)]
enum Error {
    #[error(transparent)]
    Io(#[from] std::io::Error),
}

impl serde::Serialize for Error {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::ser::Serializer {
        serializer.serialize_str(self.to_string().as_ref())
    }
}

#[tauri::command]
fn read_config() -> Result<String, Error> {
    Ok(std::fs::read_to_string("config.toml")?)
}
```

### Async Commands

```rust
#[tauri::command]
async fn fetch_data(url: String) -> Result<String, String> {
    Ok("result".into())
}
```

**Limitation:** Borrowed args (`&str`, `State<'_, T>`) fail in async. Use owned types or wrap return in `Result`:
```rust
#[tauri::command]
async fn with_borrowed(value: &str) -> Result<String, ()> { Ok(value.to_string()) }
```

### AppHandle, Window, and State (Auto-Injected)

```rust
struct Database;

#[tauri::command]
async fn my_command(
    app: tauri::AppHandle,
    window: tauri::WebviewWindow,
    db: tauri::State<'_, Database>,
) -> Result<String, String> {
    Ok(format!("Window: {}", window.label()))
}

tauri::Builder::default()
    .manage(Database {})
    .invoke_handler(tauri::generate_handler![my_command])
```

### Channels (Streaming)

```rust
#[tauri::command]
async fn load_image(path: std::path::PathBuf, reader: tauri::ipc::Channel<&[u8]>) {
    let mut file = tokio::fs::File::open(path).await.unwrap();
    let mut chunk = vec![0; 4096];
    loop {
        let len = file.read(&mut chunk).await.unwrap();
        if len == 0 { break; }
        reader.send(&chunk).unwrap();
    }
}
```

### Raw Requests and Binary Responses

```rust
// Raw request (binary upload with headers)
#[tauri::command]
fn upload(request: tauri::ipc::Request) -> Result<(), String> {
    let tauri::ipc::InvokeBody::Raw(data) = request.body() else {
        return Err("Expected raw body".into());
    };
    Ok(())
}

// Large binary response (avoids JSON overhead)
#[tauri::command]
fn read_file() -> tauri::ipc::Response {
    tauri::ipc::Response::new(std::fs::read("/path/to/file").unwrap())
}
```

```typescript
await __TAURI__.core.invoke('upload', new Uint8Array([1, 2, 3]), {
    headers: { Authorization: 'apikey' },
});
```

---

## 7. Events (Fire-and-Forget IPC)

No return values, no type safety beyond JSON. Use for notifications and streaming.

### JavaScript

```typescript
import { emit, emitTo, listen, once } from '@tauri-apps/api/event';

emit('file-selected', '/path/to/file');                                    // global
emitTo('settings', 'config-changed', { key: 'theme', value: 'dark' });    // targeted

const unlisten = await listen<{ url: string }>('download-started', (e) => {
    console.log(e.payload.url);
});
unlisten();  // cleanup

once('ready', (e) => { /* auto-removes after first fire */ });
```

Webview-scoped: `getCurrentWebviewWindow().listen(...)` from `@tauri-apps/api/webviewWindow`.

### Rust

```rust
use tauri::Listener;

tauri::Builder::default().setup(|app| {
    app.listen("download-started", |event| { println!("{}", event.payload()); });
    app.once("ready", |event| { println!("ready"); });
    let id = app.listen("status", |_| {});
    app.unlisten(id);
    Ok(())
})
```

---

## 8. Security: Permissions, Capabilities, Scopes

Every IPC command must be explicitly permitted. Replaces v1 allowlist.

**Trust boundary:** Rust Core has full OS access (trusted). WebView frontend accesses system only through IPC (untrusted).

### Permissions (TOML, in `src-tauri/permissions/`)

```toml
[[permission]]
identifier = "read-files"
description = "Enables file read commands"
commands.allow = ["read_file", "read", "open"]

[[permission]]
identifier = "scope-home"
[[scope.allow]]
path = "$HOME/*"
[[scope.deny]]
path = "$HOME/secret"

[[set]]
identifier = "allow-home-read-extended"
permissions = ["fs:read-files", "fs:scope-home", "fs:allow-mkdir"]
```

Naming: `<plugin>:default`, `<plugin>:<command-name>`. ASCII lowercase, max 116 chars.

### Capabilities (JSON/TOML, in `src-tauri/capabilities/`)

Map permissions to windows:

```json
{
    "$schema": "../gen/schemas/desktop-schema.json",
    "identifier": "main-capability",
    "windows": ["main"],
    "permissions": ["core:path:default", "core:event:default", "core:window:allow-set-title"]
}
```

Reference in `tauri.conf.json`: `"app": { "security": { "capabilities": ["main-capability"] } }`. Can also define inline. Use `"platforms"` field for platform-specific (`linux`, `macOS`, `windows`, `iOS`, `android`). Use `"remote": { "urls": [...] }` for remote URL access.

### Scopes

Granular allow/deny on permissions. **Deny always supersedes allow.** Scopes filter file paths, URLs, etc.

### Isolation Pattern

Optional production hardening: sandboxed iframe intercepts all IPC with AES-GCM encryption. Configure with `"app.security.pattern": { "use": "isolation", "options": { "dir": "../dist-isolation" } }`. The isolation app exports `window.__TAURI_ISOLATION_HOOK__` to validate payloads.

---

## 9. Development Workflow

### Desktop

```bash
bun run tauri dev   # also: npm run tauri dev / cargo tauri dev
```

Hot-reloads frontend, auto-recompiles Rust. Web Inspector: Cmd+Option+I (macOS) / Ctrl+Shift+I. Disable watching: `--no-watch`. Exclude files: `.taurignore` (gitignore syntax).

### Mobile

```bash
bun run tauri android dev
bun run tauri ios dev
bun run tauri ios dev 'iPhone 15'        # specific simulator
bun run tauri ios dev --open --host      # open in Xcode
```

Physical iOS: configure `TAURI_DEV_HOST`. Debug iOS via Safari Dev Tools, Android via `chrome://inspect`. Keep Tauri CLI running while using IDE.

### Browser Testing

Tauri APIs only work in the app webview. Use `tauri-invoke-http` crate to proxy API calls for browser testing.

---

## 10. Architecture and Optimization

### Multi-Process Model

- **Core Process (Rust):** Entry point, full OS access, window management, system tray, state, IPC routing
- **WebView Process(es):** UI via OS webview (WebView2 on Windows, WKWebView on macOS, webkitgtk on Linux) -- dynamically linked, not bundled

### Plugin Installation Pattern

```toml
# Cargo.toml
tauri-plugin-fs = "2"
```
```rust
tauri::Builder::default().plugin(tauri_plugin_fs::init())
```
```bash
npm install @tauri-apps/plugin-fs
```

### App Size Optimization

```toml
[profile.dev]
incremental = true

[profile.release]
codegen-units = 1   # better LLVM optimization
lto = true          # link-time optimization
opt-level = "s"     # size ("3" for speed)
panic = "abort"     # skip unwinding
strip = true        # remove debug symbols
```

In `tauri.conf.json` (v2.4+): `"build": { "removeUnusedCommands": true }` strips commands not in any capability file. List specific commands in capabilities (not defaults) for maximum reduction.

---

## 11. Migration from v1 to v2

Run `npm run tauri migrate` (or `cargo tauri migrate`) for automated migration. Review thoroughly.

### Mobile Support Setup

```toml
# Cargo.toml
[lib]
crate-type = ["staticlib", "cdylib", "rlib"]
```

```rust
// lib.rs
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default().run(tauri::generate_context!()).expect("error");
}
// main.rs
fn main() { app_lib::run(); }
```

### Config Renames

| v1 | v2 |
|----|----|
| `package.productName` / `package.version` | `productName` / `version` (root) |
| `tauri` | `app` |
| `build.distDir` / `build.devPath` | `build.frontendDist` / `build.devUrl` |
| `tauri.systemTray` | `app.trayIcon` |
| `allowlist` | Removed (use capability system) |

### API Renames

| v1 Rust | v2 Rust |
|---------|---------|
| `Window` / `WindowBuilder` | `WebviewWindow` / `WebviewWindowBuilder` |
| `get_window` | `get_webview_window` |
| `api` module | Removed (use plugins) |

| v1 JS | v2 JS |
|-------|-------|
| `@tauri-apps/api/tauri` | `@tauri-apps/api/core` |
| `@tauri-apps/api/window` | `@tauri-apps/api/webviewWindow` |

### Core-to-Plugin Migration

`@tauri-apps/api/{fs,dialog,http,shell,clipboard,notification,os,process,updater,global-shortcut,cli}` moved to `@tauri-apps/plugin-{fs,dialog,http,shell,clipboard-manager,notification,os,process,updater,global-shortcut,cli}`.

### Other Changes

- `emit()` now broadcasts to ALL listeners; use `emit_to()` for targeted. `listen_global` renamed `listen_any`.
- Env vars: `TAURI_PRIVATE_KEY` -> `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_KEY_PASSWORD` -> `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.
- Windows origin: `https://tauri.localhost` -> `http://tauri.localhost`. Set `app.windows.useHttpsScheme: true` to preserve IndexedDB/LocalStorage.
