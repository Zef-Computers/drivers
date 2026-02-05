# Tauri v2 Plugins Reference

## Table of Contents

1. [Plugin System Overview](#1-plugin-system-overview)
2. [Installation Pattern](#2-installation-pattern)
3. [Permission System](#3-permission-system)
4. [Official Plugins Catalog](#4-official-plugins-catalog)
5. [File System (fs)](#5-file-system-fs)
6. [HTTP Client (http)](#6-http-client-http)
7. [Shell (shell)](#7-shell-shell)
8. [Dialog (dialog)](#8-dialog-dialog)
9. [Store (store)](#9-store-store)
10. [Notification (notification)](#10-notification-notification)
11. [SQL (sql)](#11-sql-sql)
12. [Deep Linking (deep-link)](#12-deep-linking-deep-link)
13. [Updater (updater)](#13-updater-updater)
14. [Log (log)](#14-log-log)
15. [Other Notable Plugins](#15-other-notable-plugins)
16. [Creating Custom Plugins](#16-creating-custom-plugins)
17. [Gotchas and Common Pitfalls](#17-gotchas-and-common-pitfalls)

---

## 1. Plugin System Overview

Tauri v2 uses a modular plugin architecture. Core framework deliberately excludes features not needed by every app, providing plugins to extend functionality.

- Plugins are Cargo crates with optional NPM packages for JS/TS bindings
- Mobile support via Kotlin (Android) and Swift (iOS) libraries
- Permission-based security: every plugin command requires explicit capability grants
- Naming: Rust crate = `tauri-plugin-{name}`, NPM = `@tauri-apps/plugin-{name}`

A plugin consists of: Rust backend (commands, state, lifecycle hooks), optional TypeScript frontend (`guest-js/` bindings calling `invoke('plugin:{name}|{command}')`), permissions (TOML/JSON files), and optional mobile native code (Kotlin/Swift).

---

## 2. Installation Pattern

Every official plugin follows the same four-step flow.

**Step 1: Add Rust dependency**
```bash
cargo tauri add <plugin-name>    # automatic (recommended)
```

**Step 2: Register in `src-tauri/src/lib.rs`**
```rust
tauri::Builder::default()
    .plugin(tauri_plugin_<plugin_name>::init())
    .run(tauri::generate_context!())
    .expect("error while running tauri application")
```

**Step 3: Install NPM package (if using JS/TS API)**
```bash
npm install @tauri-apps/plugin-<plugin-name>
```

**Step 4: Configure permissions in `src-tauri/capabilities/default.json`**
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": ["<plugin-name>:default"]
}
```

Some plugins accept config in `tauri.conf.json` under `"plugins": { "<plugin-name>": { ... } }`.

**Init style varies by plugin:**
- `::init()` -- fs, http, shell, dialog, notification, clipboard, deep-link
- `::Builder::new().build()` -- store, sql, log, updater, window-state

---

## 3. Permission System

Permissions control what plugin commands the frontend can invoke.

- `<plugin>:default` -- the plugin's recommended default set
- `<plugin>:allow-<command>` -- allow a specific command
- `<plugin>:deny-<command>` -- deny a specific command (takes precedence)

**Scoped permissions** restrict command arguments:
```json
{ "identifier": "fs:allow-exists", "allow": [{ "path": "$APPDATA/*" }] }
```

**Permission sets** group related permissions (defined in plugin TOML):
```toml
[[set]]
identifier = "allow-websocket"
description = "Allows connecting and sending messages"
permissions = ["allow-connect", "allow-send"]
```

---

## 4. Official Plugins Catalog

### Core Functionality
| Plugin | NPM Package | Crate |
|--------|-------------|-------|
| File System | `@tauri-apps/plugin-fs` | `tauri-plugin-fs` |
| HTTP Client | `@tauri-apps/plugin-http` | `tauri-plugin-http` |
| Shell | `@tauri-apps/plugin-shell` | `tauri-plugin-shell` |
| Dialog | `@tauri-apps/plugin-dialog` | `tauri-plugin-dialog` |
| Process | `@tauri-apps/plugin-process` | `tauri-plugin-process` |
| Opener | `@tauri-apps/plugin-opener` | `tauri-plugin-opener` |

### Storage and Data
| Plugin | NPM Package | Crate |
|--------|-------------|-------|
| Store | `@tauri-apps/plugin-store` | `tauri-plugin-store` |
| SQL | `@tauri-apps/plugin-sql` | `tauri-plugin-sql` |
| Stronghold | `@tauri-apps/plugin-stronghold` | `tauri-plugin-stronghold` |

### System Integration
| Plugin | NPM Package | Crate |
|--------|-------------|-------|
| Notification | `@tauri-apps/plugin-notification` | `tauri-plugin-notification` |
| Clipboard | `@tauri-apps/plugin-clipboard-manager` | `tauri-plugin-clipboard-manager` |
| Global Shortcut | `@tauri-apps/plugin-global-shortcut` | `tauri-plugin-global-shortcut` |
| OS Information | `@tauri-apps/plugin-os` | `tauri-plugin-os` |
| Autostart | `@tauri-apps/plugin-autostart` | `tauri-plugin-autostart` |

### Window and Lifecycle
| Plugin | NPM Package | Crate |
|--------|-------------|-------|
| Window State | `@tauri-apps/plugin-window-state` | `tauri-plugin-window-state` |
| Single Instance | -- | `tauri-plugin-single-instance` |
| Deep Linking | `@tauri-apps/plugin-deep-link` | `tauri-plugin-deep-link` |
| Updater | `@tauri-apps/plugin-updater` | `tauri-plugin-updater` |
| Log | `@tauri-apps/plugin-log` | `tauri-plugin-log` |

### Mobile-Specific
Biometric, Barcode Scanner, Geolocation, Haptics, NFC.

---

## 5. File System (fs)

**Install:** `cargo tauri add fs` + `npm install @tauri-apps/plugin-fs`
**Register:** `.plugin(tauri_plugin_fs::init())`
**Watch feature:** `tauri-plugin-fs = { version = "2", features = ["watch"] }` in Cargo.toml

**Permissions:** `fs:default` includes `create-app-specific-dirs` and `read-app-specific-dirs-recursive`. All operations are path-scoped:
```json
{
  "permissions": [
    "fs:default",
    { "identifier": "fs:allow-read", "allow": [{ "path": "$APPDATA/**" }] },
    { "identifier": "fs:allow-write", "allow": [{ "path": "$APPDATA/**" }] }
  ]
}
```
Key permissions: `fs:allow-create`, `fs:allow-exists`, `fs:allow-open`, `fs:allow-read`, `fs:allow-write`, `fs:allow-remove`, `fs:allow-copy-file`, `fs:allow-rename`, `fs:allow-stat`, `fs:allow-mkdir`, `fs:allow-read-dir`, `fs:allow-watch`.

Base directories: `$APPCONFIG`, `$APPDATA`, `$APPLOCALDATA`, `$APPCACHE`, `$APPLOG`, `$DESKTOP`, `$DOCUMENT`, `$DOWNLOAD`, `$HOME`, `$RESOURCE`, `$TEMP`, and more.

### JS API
```typescript
import {
  readTextFile, writeTextFile, readFile, writeFile, open, exists,
  stat, remove, rename, copyFile, mkdir, readDir, BaseDirectory,
} from '@tauri-apps/plugin-fs';

await writeTextFile('config.json', JSON.stringify(data), { baseDir: BaseDirectory.AppConfig });
const text = await readTextFile('config.toml', { baseDir: BaseDirectory.AppConfig });
const bytes = await readFile('icon.png', { baseDir: BaseDirectory.Resources });
const fileExists = await exists('token', { baseDir: BaseDirectory.AppLocalData });

// Open with options -- always close handles!
const file = await open('data.txt', { write: true, create: true, baseDir: BaseDirectory.AppData });
await file.write(new TextEncoder().encode('content'));
await file.close();

// Directory ops
await mkdir('images', { baseDir: BaseDirectory.AppLocalData });
const entries = await readDir('users', { baseDir: BaseDirectory.AppLocalData });
await remove('images', { baseDir: BaseDirectory.AppLocalData, recursive: true });
```

**File watching (requires `watch` feature):**
```typescript
import { watch, watchImmediate } from '@tauri-apps/plugin-fs';
const unwatch = await watch('app.log', (event) => { console.log(event); },
  { baseDir: BaseDirectory.AppLog, delayMs: 500 });
```

**Rust API:** `use tauri_plugin_fs::FsExt;` -- `app.fs_scope().allow_directory(path, recursive);`

**Security:** Path traversal (`../`) is blocked. `$RESOURCES` is read-only on Linux/macOS.

---

## 6. HTTP Client (http)

**Install:** `cargo tauri add http` + `npm install @tauri-apps/plugin-http`
**Register:** `.plugin(tauri_plugin_http::init())`

**Permissions** use URL-based scoping -- you must allow target domains:
```json
{
  "permissions": [{
    "identifier": "http:default",
    "allow": [{ "url": "https://*.myapi.com" }],
    "deny": [{ "url": "https://private.myapi.com" }]
  }]
}
```

### JS API (mirrors Web Fetch)
```typescript
import { fetch } from '@tauri-apps/plugin-http';
const response = await fetch('https://api.example.com/data.json');
const data = await response.json();

const res = await fetch('https://api.example.com/items', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'item' }),
});
```

Enable forbidden headers (Host, Origin): `features = ["unsafe-headers"]` in Cargo.toml.

**Rust API:** Re-exports `reqwest` -- `use tauri_plugin_http::reqwest;`

---

## 7. Shell (shell)

**Install:** `cargo tauri add shell` + `npm install @tauri-apps/plugin-shell`
**Register:** `.plugin(tauri_plugin_shell::init())`

**Permissions:** Security-sensitive. Must define exactly which commands/args are allowed:
```json
{
  "permissions": [
    {
      "identifier": "shell:allow-execute",
      "allow": [{
        "name": "exec-sh", "cmd": "sh",
        "args": ["-c", { "validator": "\\S+" }],
        "sidecar": false
      }]
    },
    "shell:allow-open"
  ]
}
```
The `args` field supports `validator` regex patterns. Always use the most restrictive scope possible.

### JS API
```typescript
import { Command } from '@tauri-apps/plugin-shell';
const result = await Command.create('exec-sh', ['-c', "echo 'Hello!'"]).execute();
console.log(result.stdout, result.stderr, result.code);
```

**Rust API:** `use tauri_plugin_shell::ShellExt;` -- `app_handle.shell().command("echo").args(["Hello"]).output().await`

**Platform:** Desktop = full execution. Mobile = URL opening only. Sidecar: `sidecar: true` in scope.

---

## 8. Dialog (dialog)

**Install:** `cargo tauri add dialog` + `npm install @tauri-apps/plugin-dialog`
**Register:** `.plugin(tauri_plugin_dialog::init())`
**Permissions:** `dialog:default` includes `allow-ask`, `allow-confirm`, `allow-message`, `allow-save`, `allow-open`.

### JS API
```typescript
import { ask, confirm, message, open, save } from '@tauri-apps/plugin-dialog';

const answer = await ask('Are you sure?', { title: 'Confirm', kind: 'warning' });
const confirmed = await confirm('Delete?', { title: 'Confirm', kind: 'warning' });
await message('File not found', { title: 'Error', kind: 'error' });

const filePath = await open({
  multiple: false, filters: [{ name: 'Images', extensions: ['png', 'jpg'] }],
});
const dirPath = await open({ directory: true });
const savePath = await save({ filters: [{ name: 'Images', extensions: ['png'] }] });
```

**Rust API:** `use tauri_plugin_dialog::DialogExt;` -- blocking (`blocking_show()`, `blocking_pick_file()`) and non-blocking variants available.

**Platform:** Android/iOS: no folder picker. iOS returns `file://` URIs; Android returns content URIs.

---

## 9. Store (store)

**Install:** `cargo tauri add store` + `npm install @tauri-apps/plugin-store`
**Register:** `.plugin(tauri_plugin_store::Builder::new().build())` (Builder pattern)
**Permissions:** `store:default` includes all operations.

### JS API
```typescript
import { load, LazyStore } from '@tauri-apps/plugin-store';

const store = await load('store.json', { autoSave: false });
await store.set('key', { value: 5 });
const val = await store.get<{ value: number }>('key');
await store.delete('key');
await store.save();    // manual save when autoSave: false
await store.reload();  // reload from disk

const lazyStore = new LazyStore('settings.json'); // deferred loading
```

**Rust API:** `use tauri_plugin_store::StoreExt;` -- `app.store("store.json")?` returns store. Values must be `serde_json::Value`.

**Key details:** Auto-save defaults to debounced 100ms. Same store accessible from both JS and Rust simultaneously.

---

## 10. Notification (notification)

**Install:** `cargo tauri add notification` + `npm install @tauri-apps/plugin-notification`
**Register:** `.plugin(tauri_plugin_notification::init())`
**Permissions:** `notification:default` includes all standard operations.

### JS API
```typescript
import { isPermissionGranted, requestPermission, sendNotification,
  createChannel, Importance } from '@tauri-apps/plugin-notification';

let granted = await isPermissionGranted();
if (!granted) { granted = (await requestPermission()) === 'granted'; }

if (granted) {
  sendNotification({ title: 'Tauri', body: 'Tauri is awesome!' });
}

// Android channels (required for Android 8.0+)
await createChannel({ id: 'messages', name: 'Messages', importance: Importance.High });
sendNotification({ title: 'New Message', body: 'Hello', channelId: 'messages' });
```

**Rust API:** `use tauri_plugin_notification::NotificationExt;` -- `app.notification().builder().title("T").body("B").show()`

**Platform:** Windows shows PowerShell attribution in dev mode. Actions/channels are primarily mobile features.

---

## 11. SQL (sql)

**Install:** `cargo add tauri-plugin-sql --features sqlite` (or `mysql`, `postgres`) + `npm install @tauri-apps/plugin-sql`
**Register:** `.plugin(tauri_plugin_sql::Builder::default().build())` (Builder pattern)

**Permissions:** `sql:default` includes `allow-close`, `allow-load`, `allow-select`. **`sql:allow-execute` is NOT in the default** -- add explicitly for INSERT/UPDATE/DELETE.

### JS API
```typescript
import Database from '@tauri-apps/plugin-sql';

const db = await Database.load('sqlite:test.db');
const results = await db.select('SELECT * FROM todos WHERE status = $1', ['active']);
const result = await db.execute(
  'INSERT INTO todos (id, title) VALUES ($1, $2)', [1, 'Buy milk']
);
console.log(result.rowsAffected, result.lastInsertId);
await db.close();
```

**Parameter syntax:** SQLite/PostgreSQL use `$1`, `$2`. MySQL uses `?`.

### Migrations (Rust-side)
```rust
use tauri_plugin_sql::{Builder, Migration, MigrationKind};

let migrations = vec![Migration {
    version: 1, description: "create_tables",
    sql: "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT);",
    kind: MigrationKind::Up,
}];

tauri::Builder::default()
    .plugin(Builder::default().add_migrations("sqlite:mydb.db", migrations).build())
```

Use `include_str!("../migrations/0001.sql")` to load from files. Migrations run automatically on load, execute within transactions, and require unique version numbers.

---

## 12. Deep Linking (deep-link)

**Install:** `cargo tauri add deep-link` + `npm install @tauri-apps/plugin-deep-link`
**Register:** `.plugin(tauri_plugin_deep_link::init())`
**Permissions:** `deep-link:default` is sufficient.

**Desktop schemes in `tauri.conf.json`:**
```json
{ "plugins": { "deep-link": { "desktop": { "schemes": ["myapp"] } } } }
```

**Desktop single-instance integration** (deep links arrive as CLI args):
```toml
[target.'cfg(any(target_os = "macos", windows, target_os = "linux"))'.dependencies]
tauri-plugin-single-instance = { version = "2", features = ["deep-link"] }
```

### JS API
```typescript
import { getCurrent, onOpenUrl } from '@tauri-apps/plugin-deep-link';
const startUrls = await getCurrent();  // check if launched via deep link
await onOpenUrl((urls) => { console.log('Deep link:', urls); });
```

**Rust API:** `use tauri_plugin_deep_link::DeepLinkExt;` -- `app.deep_link().get_current()`, `app.deep_link().on_open_url(...)`, `app.deep_link().register_all()` (Linux/Windows only).

**Testing:** Windows: `start myapp://url`. Linux: `xdg-open myapp://url`. macOS: must test bundled app.

**Gotchas:** macOS runtime registration NOT supported. Linux AppImage registration invalidates on move. Always validate URL format (users can fake deep links via CLI).

---

## 13. Updater (updater)

Desktop-only plugin.

**Install:** `cargo tauri add updater` + `npm install @tauri-apps/plugin-updater`

```toml
[target.'cfg(any(target_os = "macos", windows, target_os = "linux"))'.dependencies]
tauri-plugin-updater = "2"
```

**Register (desktop only):** `#[cfg(desktop)] app.handle().plugin(tauri_plugin_updater::Builder::new().build());`

**Config in `tauri.conf.json`:**
```json
{
  "bundle": { "createUpdaterArtifacts": true },
  "plugins": {
    "updater": {
      "pubkey": "<PUBLIC_KEY_CONTENT>",
      "endpoints": ["https://releases.myapp.com/{{target}}/{{arch}}/{{current_version}}"]
    }
  }
}
```

Variables: `{{current_version}}`, `{{target}}` (linux/windows/darwin), `{{arch}}` (x86_64/aarch64/etc).

**Signing keys:** `npm run tauri signer generate -- -w ~/.tauri/myapp.key`. Set `TAURI_SIGNING_PRIVATE_KEY` env var when building.

**Server response:** Return `200 OK` with `{ "version", "platforms": { "<os>-<arch>": { "url", "signature" } } }` or `204 No Content` for no update.

### JS API
```typescript
import { check } from '@tauri-apps/plugin-updater';
import { relaunch } from '@tauri-apps/plugin-process';

const update = await check();
if (update) {
  await update.downloadAndInstall((event) => {
    if (event.event === 'Progress') console.log(`chunk: ${event.data.chunkLength}`);
  });
  await relaunch();
}
```

**Rust API:** `use tauri_plugin_updater::UpdaterExt;` -- `app.updater()?.check().await?` then `update.download_and_install(progress_cb, done_cb).await?`.

**Gotchas:** pubkey must be content not file path. Windows auto-exits during install. Set `createUpdaterArtifacts: true`. Signature files (`.sig`) generated alongside installers.

---

## 14. Log (log)

**Install:** `cargo tauri add log` + `npm install @tauri-apps/plugin-log`
**Register:** `.plugin(tauri_plugin_log::Builder::new().build())` (Builder pattern)
**Permissions:** `log:default` is sufficient.

### JS API
```typescript
import { trace, debug, info, warn, error, attachConsole } from '@tauri-apps/plugin-log';
info('Info message');
error('Error message');
const detach = await attachConsole(); // receive Rust logs in browser devtools
```

### Rust API
Add `log = "0.4"` to Cargo.toml, then use `log::info!()`, `log::error!()`, etc.

### Configuration
```rust
tauri_plugin_log::Builder::new()
    .level(log::LevelFilter::Info)
    .level_for("my_crate::commands", log::LevelFilter::Trace)
    .filter(|metadata| metadata.target() != "hyper")
    .target(tauri_plugin_log::Target::new(tauri_plugin_log::TargetKind::LogDir {
        file_name: Some("logs".to_string()),
    }))
    .max_file_size(50_000) // bytes; triggers rotation
    .rotation_strategy(tauri_plugin_log::RotationStrategy::KeepAll)
    .timezone_strategy(tauri_plugin_log::TimezoneStrategy::UseLocal)
    .build()
```

**Log targets:** `Stdout`, `Stderr`, `Webview` (needs `attachConsole()` on JS side), `LogDir`, `Folder`.

**Platform log locations:** Linux: `$XDG_DATA_HOME/{bundleId}/logs`. macOS: `~/Library/Logs/{bundleId}`. Windows: `{FOLDERID_LocalAppData}/{bundleId}/logs`.

---

## 15. Other Notable Plugins

### Clipboard Manager
Install: `cargo tauri add clipboard-manager`. **No default permissions** -- must explicitly grant `clipboard-manager:allow-read-text`, `clipboard-manager:allow-write-text`, etc.
```typescript
import { writeText, readText } from '@tauri-apps/plugin-clipboard-manager';
await writeText('Hello'); const text = await readText();
```
Rust: `use tauri_plugin_clipboard_manager::ClipboardExt;`. Mobile: plain-text only.

### Window State
Desktop-only. Install: `cargo tauri add window-state`. Register conditionally with `#[cfg(desktop)]`. Uses Builder pattern. Automatically saves/restores window position, size, state. Set `visible: false` in window config to prevent flash on restore.
```typescript
import { saveWindowState, StateFlags } from '@tauri-apps/plugin-window-state';
await saveWindowState(StateFlags.ALL);
```
Rust: `use tauri_plugin_window_state::{AppHandleExt, WindowExt, StateFlags};`

---

## 16. Creating Custom Plugins

### Scaffolding
```bash
npx @tauri-apps/cli plugin new <name>   # --no-api, --android, --ios
```

### Structure
```
tauri-plugin-<name>/
├── src/lib.rs, commands.rs, desktop.rs, mobile.rs, error.rs, models.rs
├── permissions/default.toml
├── guest-js/index.ts
├── build.rs
└── Cargo.toml
```

### Plugin Init (lib.rs)
```rust
use tauri::plugin::{Builder, Runtime, TauriPlugin};

pub fn init<R: Runtime>() -> TauriPlugin<R> {
    Builder::<R>::new("<plugin-name>")
        .setup(|app, api| {
            app.manage(MyPluginState::default());
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![commands::my_command])
        .build()
}
```

### Lifecycle Hooks

- **setup** -- init state, spawn background tasks
- **on_navigation** -- URL validation; return `false` to cancel
- **on_webview_ready** -- per-window init
- **on_event** -- event loop (ExitRequested, Exit for cleanup)
- **on_drop** -- plugin destruction

```rust
Builder::new("<name>")
    .setup(|app, _| { app.manage(State::default()); Ok(()) })
    .on_navigation(|_win, url| url.scheme() != "forbidden")
    .on_event(|app, event| { match event { RunEvent::Exit => { /* cleanup */ }, _ => {} } })
    .on_drop(|_app| { /* cleanup */ })
```

### Commands and Guest Bindings

```rust
// commands.rs
#[command]
async fn upload<R: Runtime>(app: AppHandle<R>, on_progress: Channel, url: String) {
    on_progress.send(100).unwrap();
}
```

```typescript
// guest-js/index.ts -- note the invoke format for plugins
import { invoke, Channel } from '@tauri-apps/api/core';
export async function upload(url: string, onProgress: (n: number) => void) {
    const ch = new Channel<number>();
    ch.onmessage = onProgress;
    await invoke('plugin:<plugin-name>|upload', { url, onProgress: ch });
}
```

### Plugin State
```rust
struct MyState { count: Mutex<i32> }
// setup: app.manage(MyState { count: Mutex::new(0) });
// command: fn inc(state: tauri::State<'_, MyState>) -> i32 { ... }
```

### Permissions (build.rs)
```rust
const COMMANDS: &[&str] = &["upload", "download"];
fn main() { tauri_plugin::Builder::new(COMMANDS).build(); }
```
Auto-generates `allow-upload`, `deny-upload`, etc. Define defaults in `permissions/default.toml`:
```toml
[default]
permissions = ["allow-upload", "allow-download"]
```

### Command Scopes
Restrict command arguments with `CommandScope<'_, Entry>` or `GlobalScope<'_, Entry>`. Generate schema in build.rs with `.global_scope_schema(schemars::schema_for!(scope::Entry))`.

### Extension Traits
Plugins expose Rust APIs as managed state accessed via extension traits (e.g., `app.global_shortcut().register(...)`).

---

## 17. Gotchas and Common Pitfalls

### Plugin Registration
1. **Order matters** -- register dependencies before dependents
2. **Desktop-only** -- use `#[cfg(desktop)]` and target-specific Cargo deps
3. All plugins require **Rust 1.77.2+**

### Permission Pitfalls
| Plugin | Pitfall |
|--------|---------|
| Clipboard | NO default permissions; must explicitly grant every operation |
| SQL | Default does NOT include `execute`; only load/select/close |
| Shell | Requires scoped permissions defining exactly which commands are allowed |
| HTTP | Requires URL-based scoping; must allow target domains |
| FS | Path-scoped; use base directory variables like `$APPDATA/*` |

### Common Mistakes
1. **Forgetting permissions** in `capabilities/default.json` -- commands silently fail
2. **Not closing file handles** -- always `.close()` after fs `open()` operations
3. **Path traversal blocked** -- FS blocks `../`; use base directories or path API
4. **MySQL uses `?`** while SQLite/PostgreSQL use `$1`, `$2`
5. **Store autoSave defaults to true** -- set `{ autoSave: false }` for manual control
6. **Updater pubkey** must be key content, not a file path
7. **Deep linking on macOS** does not support runtime registration
8. **Window state flash** -- set `visible: false` in window config

### Invoke Format
Plugin commands: `invoke('plugin:<plugin-name>|<command>', { args })`
App commands: `invoke('<command>', { args })`

### Extension Trait Quick Reference
```rust
use tauri_plugin_fs::FsExt;
use tauri_plugin_shell::ShellExt;
use tauri_plugin_dialog::DialogExt;
use tauri_plugin_notification::NotificationExt;
use tauri_plugin_clipboard_manager::ClipboardExt;
use tauri_plugin_deep_link::DeepLinkExt;
use tauri_plugin_updater::UpdaterExt;
use tauri_plugin_store::StoreExt;
use tauri_plugin_window_state::{AppHandleExt, WindowExt};
```

### Mobile Limitations
| Feature | Limitation |
|---------|-----------|
| Shell | URL opening only; no command execution |
| Clipboard | Plain-text only |
| Dialog | No folder picker |
| Window State / Updater | Desktop only |
| Notification actions/channels | Mobile only features |
| Deep linking app links | Requires server-side verification files |
