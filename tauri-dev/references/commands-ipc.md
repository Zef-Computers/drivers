# Tauri v2 Commands & IPC Reference

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Defining Commands (Rust)](#2-defining-commands-rust)
3. [Invoking Commands (Frontend)](#3-invoking-commands-frontend)
4. [Async Commands](#4-async-commands)
5. [Error Handling](#5-error-handling)
6. [State Management](#6-state-management)
7. [Accessing Application Context](#7-accessing-application-context)
8. [Events System](#8-events-system)
9. [Channels (Streaming)](#9-channels-streaming)
10. [Raw Requests & Binary Returns](#10-raw-requests--binary-returns)
11. [Security: Permissions & Capabilities](#11-security-permissions--capabilities)
12. [IPC Patterns: Brownfield vs Isolation](#12-ipc-patterns-brownfield-vs-isolation)
13. [Serialization Requirements](#13-serialization-requirements)
14. [Communication Decision Tree](#14-communication-decision-tree)

---

## 1. Architecture Overview

Tauri v2 uses **asynchronous message passing** for IPC. The Rust Core process (full OS access) and WebView processes (HTML/CSS/JS via OS-native webview) exchange serialized requests/responses. The frontend can only access resources explicitly exposed via IPC and permitted by capabilities.

| Primitive | Direction | Pattern | Best For |
|-----------|-----------|---------|----------|
| **Commands** | Frontend -> Backend (request-response) | JSON-RPC-like, returns Promise | Data retrieval, operations needing return values |
| **Events** | Bidirectional, fire-and-forget | Pub/sub, multi-producer multi-consumer | Lifecycle events, state change notifications |
| **Channels** | Rust -> Frontend (streaming) | Ordered data delivery | High-throughput streaming, progress updates |

Additionally, `WebviewWindow#eval` enables arbitrary JS execution from Rust.

---

## 2. Defining Commands (Rust)

### Basic Command

```rust
#[tauri::command]
fn my_custom_command() {
    println!("I was invoked from JavaScript!");
}
```

**Constraints:**
- Command names must be unique across the application.
- Commands in `lib.rs` cannot be marked `pub` (glue code generation limitation).
- Commands in separate modules SHOULD be `pub`.

### Registering Commands

All commands go in a **single** `generate_handler!` call. You cannot call `invoke_handler` multiple times.

```rust
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![cmd_a, cmd_b, commands::cmd_c])
        .run(tauri::generate_context!())
        .expect("error while running tauri application")
}
```

### Module Organization

Commands in separate modules use the Rust path in `generate_handler!` but are invoked by **name only** from JS (module prefix is omitted):

```rust
// src-tauri/src/commands.rs
#[tauri::command]
pub fn my_custom_command() { /* ... */ }
```

```rust
// src-tauri/src/lib.rs
mod commands;
// Register: commands::my_custom_command
// Invoke from JS: invoke('my_custom_command')
```

### Command Arguments

Parameters must implement `serde::Deserialize`. By default, Rust `snake_case` maps to JS `camelCase`:

```rust
#[tauri::command]
fn my_custom_command(invoke_message: String) {
    println!("Message: {}", invoke_message);
}
```

```javascript
invoke('my_custom_command', { invokeMessage: 'Hello!' });
```

To keep snake_case on the JS side:

```rust
#[tauri::command(rename_all = "snake_case")]
fn my_custom_command(invoke_message: String) {}
```

```javascript
invoke('my_custom_command', { invoke_message: 'Hello!' });
```

### Return Types

Return types must implement `serde::Serialize`:

```rust
#[derive(serde::Serialize)]
struct CustomResponse {
    message: String,
    other_val: usize,
}

#[tauri::command]
fn get_data() -> CustomResponse {
    CustomResponse { message: "hello".into(), other_val: 42 }
}
```

---

## 3. Invoking Commands (Frontend)

```typescript
import { invoke } from '@tauri-apps/api/core';

invoke('my_custom_command');                                       // fire and forget
const msg = await invoke<string>('my_custom_command');             // with return value
const res = await invoke<CustomResponse>('get_data', { number: 42 }); // with args

// Errors from Result::Err become promise rejections
invoke('login', { user: 'tauri', password: 'secret' })
    .then((msg) => console.log(msg))
    .catch((error) => console.error(error));
```

When `withGlobalTauri` is enabled: `window.__TAURI__.core.invoke('my_custom_command')`.

---

## 4. Async Commands

Async commands are **preferred** for heavy work to avoid blocking the UI. They run on a separate task via `async_runtime::spawn`. Frontend invocation is identical for sync and async commands.

```rust
#[tauri::command]
async fn my_custom_command(value: String) -> String {
    some_async_function().await;
    value
}
```

### Borrowed Types Limitation

Async commands cannot use borrowed arguments (`&str`, `State<'_, T>`) directly. Workaround -- wrap return in `Result`:

```rust
#[tauri::command]
async fn my_custom_command(value: &str) -> Result<String, ()> {
    some_async_function().await;
    Ok(format!("{}", value))
}
```

---

## 5. Error Handling

### Simple String Errors

```rust
#[tauri::command]
fn login(user: String, password: String) -> Result<String, String> {
    if user == "tauri" && password == "tauri" {
        Ok("logged_in".to_string())
    } else {
        Err("invalid credentials".to_string())
    }
}
```

### Custom Error Types with `thiserror`

Error types must implement `serde::Serialize` manually -- derive does not work for errors crossing IPC:

```rust
#[derive(Debug, thiserror::Error)]
enum Error {
    #[error(transparent)]
    Io(#[from] std::io::Error),
}

impl serde::Serialize for Error {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: serde::ser::Serializer,
    {
        serializer.serialize_str(self.to_string().as_ref())
    }
}

#[tauri::command]
fn my_custom_command() -> Result<(), Error> {
    std::fs::File::open("path/that/does/not/exist")?;
    Ok(())
}
```

### Structured Error Responses

For type-safe frontend error handling, serialize errors as tagged enums:

```rust
#[derive(serde::Serialize)]
#[serde(tag = "kind", content = "message")]
#[serde(rename_all = "camelCase")]
enum ErrorKind { Io(String), Utf8(String) }

impl serde::Serialize for Error {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::ser::Serializer {
        let msg = self.to_string();
        let kind = match self {
            Self::Io(_) => ErrorKind::Io(msg),
            Self::Utf8(_) => ErrorKind::Utf8(msg),
        };
        kind.serialize(serializer)
    }
}
```

```typescript
// Frontend receives { kind: 'io' | 'utf8', message: string }
invoke('read').catch((e: ErrorKind) => {
    if (e.kind === 'io') console.error('IO Error:', e.message);
});
```

### Pragmatic Pattern (`.map_err` with format strings)

Common shorthand for `Result<T, String>` commands:

```rust
let store = qfs::Store::open(&db_path).await
    .map_err(|e| format!("Failed to open search database: {}", e))?;
```

---

## 6. State Management

### Registering State

Use `.manage()` on the builder or in `setup()`:

```rust
// On builder:
Builder::default().manage(MyState("value".into()))

// Or in setup():
Builder::default().setup(|app| {
    app.manage(AppData { welcome_message: "Welcome!" });
    Ok(())
})
```

### Accessing State in Commands

```rust
#[tauri::command]
fn my_command(state: tauri::State<MyState>) {
    println!("{}", state.0);
}
```

### Mutable State with Mutex

State is shared across threads -- use `Mutex` for interior mutability:

```rust
use std::sync::Mutex;

#[derive(Default)]
struct AppState { counter: u32 }

// Register
app.manage(Mutex::new(AppState::default()));

// Sync command
#[tauri::command]
fn increase_counter(state: tauri::State<'_, Mutex<AppState>>) -> u32 {
    let mut state = state.lock().unwrap();
    state.counter += 1;
    state.counter
}

// Async command (must return Result)
#[tauri::command]
async fn increase_counter_async(state: tauri::State<'_, Mutex<AppState>>) -> Result<u32, ()> {
    let mut state = state.lock().unwrap();
    state.counter += 1;
    Ok(state.counter)
}
```

### Accessing State Outside Commands

Use the `Manager` trait on `AppHandle`, `Window`, etc.:

```rust
use tauri::Manager;
let state = app_handle.state::<Mutex<AppState>>();
let mut state = state.lock().unwrap();
state.counter += 1;
```

### Type Alias Pattern (Recommended)

Prevents accidental double-wrapping:

```rust
#[derive(Default)]
struct AppStateInner { counter: u32 }
type AppState = Mutex<AppStateInner>;

// .manage(AppState::default())              -- CORRECT
// .manage(Mutex::new(AppState::default()))  -- WRONG (double Mutex)
```

### Key Notes

- **Arc is NOT required.** Tauri wraps state in `Arc` internally.
- **Standard `std::sync::Mutex`** is usually preferred. Use `tokio::sync::Mutex` only when holding the guard across `.await` points.
- **Type mismatches cause runtime panics**, not compile errors.

---

## 7. Accessing Application Context

Commands can accept Tauri context objects as parameters (not passed from JS). Available types: `tauri::WebviewWindow`, `tauri::AppHandle`, `tauri::Window`. All can be combined with each other, state, and regular arguments:

```rust
#[tauri::command]
async fn my_command(
    window: tauri::Window,           // calling window
    app: tauri::AppHandle,           // app-wide handle
    state: tauri::State<'_, Database>, // managed state
    number: usize,                   // regular arg from JS
) -> Result<CustomResponse, String> {
    println!("Called from {}", window.label());
    Ok(CustomResponse { message: "ok".into(), other_val: number })
}
```

For non-default runtimes (e.g., mock runtime for testing), use generics:

```rust
#[tauri::command]
async fn my_command<R: tauri::Runtime>(
    app: tauri::AppHandle<R>,
    webview: tauri::WebviewWindow<R>,
) { /* ... */ }
```

---

## 8. Events System

Events are bidirectional, fire-and-forget messages with JSON payloads. Best for lifecycle events, state change notifications, and multi-producer multi-consumer patterns.

**Limitations:** Not type-safe, JSON-only payloads, no capabilities support, not optimized for high throughput.

### Emitting Events from Rust

Requires `use tauri::Emitter;`. Payloads must implement `Serialize + Clone`.

```rust
use tauri::{AppHandle, Emitter, EventTarget};

// Global (all listeners receive)
app.emit("download-started", &url).unwrap();

// Webview-specific (by label)
app.emit_to("login", "login-result", result).unwrap();

// Filtered (multiple webviews)
app.emit_filter("open-file", &path, |target| match target {
    EventTarget::WebviewWindow { label } => label == "main" || label == "file-viewer",
    _ => false,
}).unwrap();
```

Structured payload example:

```rust
#[derive(Clone, serde::Serialize)]
#[serde(rename_all = "camelCase")]
struct DownloadStarted<'a> {
    url: &'a str,
    download_id: usize,
    content_length: usize,
}
```

### Frontend: Emitting and Listening

```typescript
import { emit, emitTo, listen, once } from '@tauri-apps/api/event';
import { getCurrentWebviewWindow } from '@tauri-apps/api/webviewWindow';

// Emit
emit('file-selected', '/path/to/file');                          // global
emitTo('settings', 'update-requested', { key: 'notification' }); // targeted
getCurrentWebviewWindow().emit('route-changed', { url: '/' });    // from webview

// Listen
const unlisten = await listen<DownloadStarted>('download-started', (event) => {
    console.log(`downloading from ${event.payload.url}`);
});
unlisten(); // ALWAYS clean up on unmount

once('ready', (event) => {}); // one-time listener

// Webview-specific listener
getCurrentWebviewWindow().listen<string>('logged-in', (event) => {
    localStorage.setItem('session-token', event.payload);
});
```

**Important:** Frontend listeners auto-unregister on page reload but NOT with SPA routers -- manual cleanup required.

### Listening to Events (Rust)

Requires `use tauri::Listener;`. Webview-specific listeners also need `use tauri::Manager;`.

```rust
use tauri::Listener;

app.listen("download-started", |event| {
    if let Ok(payload) = serde_json::from_str::<DownloadStarted>(&event.payload()) {
        println!("downloading {}", payload.url);
    }
});

let event_id = app.listen("download-started", |event| {});
app.unlisten(event_id);  // cleanup

app.once("ready", |event| { println!("app is ready"); });  // one-time

// Webview-specific (requires use tauri::Manager)
let webview = app.get_webview_window("main").unwrap();
webview.listen("logged-in", |event| { /* ... */ });
```

### Key Notes

- `AppHandle` and `WebviewWindow` both implement `Listener` and `Emitter`.
- Events emitted from frontend also trigger Rust listeners (bidirectional).
- Webview-specific events are NOT triggered by global listeners.

---

## 9. Channels (Streaming)

Channels provide **fast, ordered data delivery** -- superior to events for streaming. Used internally for download progress, child process output, and WebSocket messages.

### Rust Side

Define a tagged enum for channel events and accept `Channel<T>` as a command parameter:

```rust
use tauri::ipc::Channel;

#[derive(Clone, serde::Serialize)]
#[serde(rename_all = "camelCase", rename_all_fields = "camelCase",
        tag = "event", content = "data")]
enum DownloadEvent<'a> {
    Started { url: &'a str, download_id: usize, content_length: usize },
    Progress { download_id: usize, chunk_length: usize },
    Finished { download_id: usize },
}

#[tauri::command]
fn download(url: String, on_event: Channel<DownloadEvent>) {
    on_event.send(DownloadEvent::Started { url: &url, download_id: 1, content_length: 1000 }).unwrap();
    for chunk in [15, 150, 500, 300] {
        on_event.send(DownloadEvent::Progress { download_id: 1, chunk_length: chunk }).unwrap();
    }
    on_event.send(DownloadEvent::Finished { download_id: 1 }).unwrap();
}
```

### Frontend Side

```typescript
import { invoke, Channel } from '@tauri-apps/api/core';

type DownloadEvent =
    | { event: 'started'; data: { url: string; downloadId: number; contentLength: number } }
    | { event: 'progress'; data: { downloadId: number; chunkLength: number } }
    | { event: 'finished'; data: { downloadId: number } };

const onEvent = new Channel<DownloadEvent>();
onEvent.onmessage = (message) => console.log(`got ${message.event}`);
await invoke('download', { url: 'https://example.com/file.json', onEvent });
```

### Streaming Binary Data

Use `Channel<&[u8]>` for efficient binary streaming (avoids JSON serialization):

```rust
#[tauri::command]
async fn load_image(path: std::path::PathBuf, reader: tauri::ipc::Channel<&[u8]>) {
    let mut file = tokio::fs::File::open(path).await.unwrap();
    let mut chunk = vec![0; 4096];
    loop {
        let len = file.read(&mut chunk).await.unwrap();
        if len == 0 { break; }
        reader.send(&chunk[..len]).unwrap();
    }
}
```

### Direct JavaScript Evaluation

```rust
use tauri::Manager;
app.get_webview_window("main").unwrap().eval("console.log('hello from Rust')")?;
```

---

## 10. Raw Requests & Binary Returns

### Raw Request Access

Access full IPC request including body and headers via `tauri::ipc::Request`:

```rust
#[tauri::command]
fn upload(request: tauri::ipc::Request) -> Result<(), Error> {
    let tauri::ipc::InvokeBody::Raw(data) = request.body() else { return Err(Error::RequestBodyMustBeRaw) };
    let Some(auth) = request.headers().get("Authorization") else { return Err(Error::MissingHeader("Authorization")) };
    Ok(())
}
```

```javascript
await __TAURI__.core.invoke('upload', new Uint8Array([1, 2, 3]), { headers: { Authorization: 'apikey' } });
```

### Optimized Binary Returns

For large binary data, use `tauri::ipc::Response` to skip JSON serialization:

```rust
use tauri::ipc::Response;

#[tauri::command]
fn read_file() -> Response {
    let data = std::fs::read("/path/to/file").unwrap();
    tauri::ipc::Response::new(data)
}
```

The frontend receives this as an `ArrayBuffer`.

---

## 11. Security: Permissions & Capabilities

### Capabilities

Capabilities link windows/webviews to sets of permissions. Files in `src-tauri/capabilities/` are auto-enabled.

```json
{
    "$schema": "../gen/schemas/desktop-schema.json",
    "identifier": "main-capability",
    "windows": ["main"],
    "permissions": ["core:path:default", "core:event:default", "core:window:default"]
}
```

Can also be inlined in `tauri.conf.json` under `app.security.capabilities`.

### Platform-Specific & Remote Capabilities

Use `"platforms"` to target specific OSes and `"remote"` for non-bundled code:

```json
{ "identifier": "desktop-cap", "platforms": ["linux", "macOS", "windows"], "permissions": ["global-shortcut:allow-register"] }
{ "identifier": "mobile-cap", "platforms": ["iOS", "android"], "permissions": ["nfc:allow-scan"] }
{ "identifier": "remote-cap", "remote": { "urls": ["https://*.tauri.app"] }, "permissions": ["nfc:allow-scan"] }
```

**Caveat:** On Linux and Android, Tauri cannot distinguish iframe requests from window requests.

### Custom Command Restrictions

Restrict accessible commands via build manifest:

```rust
// build.rs
fn main() {
    tauri_build::try_build(
        tauri_build::Attributes::new()
            .app_manifest(tauri_build::AppManifest::new().commands(&["your_command"])),
    ).unwrap();
}
```

### Permissions (TOML)

```toml
[[permission]]
identifier = "my-identifier"
description = "This describes the impact."
commands.allow = ["read_file"]

[[scope.allow]]
my-scope = "$HOME/*"

[[scope.deny]]
my-scope = "$HOME/secret"
```

Permission sets group multiple permissions:

```toml
[[set]]
identifier = "allow-home-read-extended"
permissions = ["fs:read-files", "fs:scope-home", "fs:allow-mkdir"]
```

### Key Rules

- Naming: `<name>:default` (plugin default), `<name>:<command-name>` (individual). Lowercase ASCII, max 116 chars.
- Security boundaries depend on **window labels** (not titles).
- Multiple capabilities on a window merge their permissions.
- Tauri generates JSON schemas in `gen/schemas/` for IDE autocompletion.

---

## 12. IPC Patterns: Brownfield vs Isolation

### Brownfield (Default)

Default pattern. No configuration required. Designed for seamless adoption with existing web frontends.

```json
{
    "app": {
        "security": {
            "pattern": { "use": "brownfield" }
        }
    }
}
```

### Isolation (Security-Enhanced)

Interposes a sandboxed JavaScript layer (iframe) between frontend IPC calls and Tauri Core. Messages are encrypted via AES-GCM with runtime-generated keys. Tauri **highly recommends** this when feasible.

```json
{ "app": { "security": { "pattern": { "use": "isolation", "options": { "dir": "../dist-isolation" } } } } }
```

```javascript
// dist-isolation/index.js
window.__TAURI_ISOLATION_HOOK__ = (payload) => {
    // Validate, modify, or reject the payload
    return payload;
};
```

**Limitations:** ES Modules do NOT work in isolation apps. On Windows, external files do not load in sandboxed iframes (mitigated by build-time script inlining). Keep the isolation app minimal.

---

## 13. Serialization Requirements

| Context | Trait Required |
|---------|---------------|
| Command arguments | `serde::Deserialize` |
| Command return values | `serde::Serialize` |
| Event payloads | `serde::Serialize` + `Clone` |
| Error types | `serde::Serialize` (manual impl required) |
| Channel data | `serde::Serialize` |

### Serde Rename Pattern

Use `#[serde(rename_all = "camelCase")]` on all types crossing the IPC boundary so Rust `snake_case` fields map to JS `camelCase`:

```rust
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct DriveFile {
    pub path: String,
    pub name: String,
    #[serde(rename = "type")]             // handles reserved words
    pub file_type: String,
    pub modified_at: u64,                  // becomes modifiedAt in JS
    #[serde(skip_serializing_if = "Option::is_none")]
    pub color: Option<String>,             // omitted from JSON when None
}
```

---

## 14. Quick Reference

**JS -> Rust:** Commands (`invoke`) for request-response, Events for fire-and-forget.
**Rust -> JS:** Events (`emit`) for notifications, Channels for streaming, `WebviewWindow#eval` for arbitrary JS.

### Required Rust Traits

- `use tauri::Emitter;` -- for `emit()`, `emit_to()`, `emit_filter()`
- `use tauri::Listener;` -- for `listen()`, `once()`, `unlisten()`
- `use tauri::Manager;` -- for `get_webview_window()`, `state()`

All implemented by `AppHandle` and `WebviewWindow`.

### Frontend Imports

```typescript
import { invoke, Channel } from '@tauri-apps/api/core';
import { listen, emit, emitTo, once } from '@tauri-apps/api/event';
import { getCurrentWebviewWindow } from '@tauri-apps/api/webviewWindow';
```
