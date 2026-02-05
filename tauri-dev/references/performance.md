# Tauri v2 Performance Optimization

Reference for binary size, memory, startup time, IPC performance, Rust backend optimization, frontend/WebView optimization, production builds, development speed, and platform-specific considerations.

---

## Table of Contents

1. [Binary Size Optimization](#1-binary-size-optimization)
2. [Memory Optimization](#2-memory-optimization)
3. [Startup Time Optimization](#3-startup-time-optimization)
4. [IPC Performance](#4-ipc-performance)
5. [Rust Backend Optimization](#5-rust-backend-optimization)
6. [Frontend / WebView Optimization](#6-frontend--webview-optimization)
7. [Production Build Configuration](#7-production-build-configuration)
8. [Development Build Speed](#8-development-build-speed)
9. [Common Performance Pitfalls](#9-common-performance-pitfalls)
10. [Platform-Specific Considerations](#10-platform-specific-considerations)
11. [Benchmarks & Size Expectations](#11-benchmarks--size-expectations)

---

## 1. Binary Size Optimization

### 1.1 Release Profile (Stable Toolchain)

```toml
# src-tauri/Cargo.toml
[profile.release]
codegen-units = 1    # Single codegen unit for better LLVM optimization
lto = true           # Link-time optimization across all crates
opt-level = "s"      # Optimize for size ("z" for smaller, "3" for speed)
panic = "abort"      # Remove panic unwinding code (~10% smaller)
strip = true         # Remove debug symbols
```

- `codegen-units = 1`: Slower compilation, smaller/faster binary (whole-crate optimization)
- `lto = true`: Cross-crate optimization at link time; significant size reduction
- `opt-level`: `"s"` is usually best balance; test both `"s"` and `"z"` with your app
- `panic = "abort"`: Eliminates unwinding machinery; functions abort on panic
- `strip = true`: Strips function/variable names (Rust 1.59+)

### 1.2 Release Profile (Nightly Toolchain)

```toml
[profile.release]
codegen-units = 1
lto = true
opt-level = "s"
panic = "abort"
strip = true
trim-paths = "all"    # Remove file paths from binary
rustflags = [
  "-Cdebuginfo=0",    # Exclude all debug info
  "-Zthreads=8",      # Parallel compilation
]
```

### 1.3 Removing Unused Commands (v2.4+)

```json
{
  "app": {
    "removeUnusedCommands": true
  }
}
```

The CLI communicates permitted commands from ACL capability files to the build system. The `generate_handler` macro excludes code for unlisted commands. Specify only exact commands in capabilities instead of using defaults:

```json
{
  "permissions": [
    "core:default",
    "fs:allow-read-text-file",
    "window:allow-close"
  ]
}
```

### 1.4 UPX Compression

```bash
brew install upx  # macOS
yarn tauri build
upx --ultra-brute src-tauri/target/release/bundle/macos/app.app/Contents/macOS/app
```

Typically 50-70% reduction. Caveats: increases startup time, may trigger false-positive virus detection, not recommended for App Store distribution.

### 1.5 Analyzing Binary Size

```bash
cargo install cargo-bloat
cd src-tauri
cargo bloat --release --crates      # Size by crate
cargo bloat --release -n 50         # Top 50 largest functions
```

### 1.6 Disable Unused Cargo Features

```toml
tauri = { version = "2", features = [] }  # CLI manages features automatically
serde = { version = "1", default-features = false, features = ["derive"] }
```

### 1.7 Nightly Build-Std (Maximum Reduction)

```bash
cargo +nightly build --release \
  -Z build-std=std,panic_abort \
  -Z build-std-features=panic_immediate_abort \
  --target x86_64-apple-darwin
```

Recompiles the standard library with your optimization settings.

---

## 2. Memory Optimization

### 2.1 Memory Architecture

| Component | Typical Usage |
|-----------|---------------|
| Rust process | ~5 MB |
| System WebView | 25-45 MB |
| Total idle | 30-50 MB |

Most memory comes from the OS-provided WebView (WebView2, WKWebView, WebKitGTK). Tauri has limited control over this.

### 2.2 Windows WebView Memory Level API

```rust
#[cfg(target_os = "windows")]
{
    use tauri::webview::WebviewExtWindows;
    // When app goes to background
    webview.set_memory_usage_level(tauri::webview::MemoryUsageLevel::Low);
    // When app returns to foreground
    webview.set_memory_usage_level(tauri::webview::MemoryUsageLevel::Normal);
}
```

### 2.3 Rust-Side: Stream Instead of Buffer

```rust
// BAD: Loads entire file into memory
#[tauri::command]
fn read_large_file(path: String) -> Vec<u8> {
    std::fs::read(&path).unwrap()
}

// GOOD: Stream via Channel API
#[tauri::command]
async fn read_large_file(path: std::path::PathBuf, channel: tauri::ipc::Channel<&[u8]>) {
    let mut file = tokio::fs::File::open(path).await.unwrap();
    let mut chunk = vec![0; 4096];
    loop {
        let len = file.read(&mut chunk).await.unwrap();
        if len == 0 { break; }
        channel.send(&chunk[..len]).unwrap();
    }
}
```

### 2.4 Resource Cleanup

```rust
struct DatabaseState { connection: Option<Connection> }

impl Drop for DatabaseState {
    fn drop(&mut self) {
        if let Some(conn) = self.connection.take() {
            conn.close().ok();
        }
    }
}
```

### 2.5 Frontend Memory

- Clean up event listeners on unmount
- Keep large data in Rust state, not JavaScript
- Use virtual scrolling for large lists
- Lazy-load images and heavy components
- Close unused WebView windows (each: 25-50 MB)
- Use CSS animations over JS animations (GPU-accelerated)
- Profile with browser DevTools in dev mode

---

## 3. Startup Time Optimization

### 3.1 Targets

| Metric | Target |
|--------|--------|
| Window appearance | < 200ms |
| WebView rendered | 1-3 seconds |
| Fully interactive | 2-5 seconds |
| Memory at startup | ~15-30 MB |

### 3.2 Non-Blocking Setup

```rust
tauri::Builder::default()
    .setup(|app| {
        let handle = app.handle().clone();
        // Spawn heavy init on background thread
        tauri::async_runtime::spawn(async move {
            initialize_database(&handle).await;
            warm_caches(&handle).await;
            handle.emit("backend-ready", ()).unwrap();
        });
        Ok(())  // Return immediately
    })
```

Never block the setup closure with sync operations.

### 3.3 Splashscreen Pattern

```json
{
  "app": {
    "windows": [
      { "label": "main", "visible": false },
      { "label": "splashscreen", "url": "/splashscreen", "decorations": false,
        "width": 400, "height": 300, "resizable": false }
    ]
  }
}
```

```rust
#[tauri::command]
async fn set_complete(app: AppHandle, state: State<'_, Mutex<SetupState>>, task: String) -> Result<(), ()> {
    let mut s = state.lock().unwrap();
    match task.as_str() {
        "frontend" => s.frontend_task = true,
        "backend" => s.backend_task = true,
        _ => return Err(()),
    }
    if s.backend_task && s.frontend_task {
        app.get_webview_window("splashscreen").unwrap().close().unwrap();
        app.get_webview_window("main").unwrap().show().unwrap();
    }
    Ok(())
}
```

Tauri docs note: prefer progressive loading in the main window over a splashscreen.

### 3.4 Frontend Startup

- Code splitting with `React.lazy()` / dynamic `import()`
- Minimize initial bundle (only first-screen code)
- Defer non-essential scripts (analytics, telemetry)
- `<link rel="preload">` for critical assets
- Inline critical CSS, load rest async

### 3.5 Backend Readiness Pattern

```typescript
import { listen } from '@tauri-apps/api/event';

async function waitForBackend() {
    return new Promise<void>((resolve) => {
        listen('backend-ready', () => resolve());
    });
}
```

---

## 4. IPC Performance

### 4.1 Architecture

Tauri v2 uses custom protocols (`ipc://`) with the Fetch API, significantly faster than v1's `postMessage`-based approach. Binary-capable, async, typed responses.

### 4.2 Method Comparison

| Method | Overhead | Use Case | Data Size |
|--------|----------|----------|-----------|
| Commands (JSON) | JSON ser/de | General RPC | Small-medium |
| Commands (Raw/Response) | Minimal | File transfers, binary | Large |
| Channel API | Minimal per-msg | Streaming, real-time | Any (chunked) |
| Events | Low (no return) | Notifications, state | Small |
| Raw Request API | Minimal | Custom protocols | Any |

### 4.3 Minimize JSON Payloads

```rust
// BAD: Sending all fields
#[tauri::command]
fn get_items() -> Vec<FullItem> { database.get_all_items() }

// GOOD: Send only needed fields
#[derive(serde::Serialize)]
struct ItemSummary { id: u64, name: String, status: String }

#[tauri::command]
fn get_items() -> Vec<ItemSummary> {
    database.get_all_items().into_iter()
        .map(|i| ItemSummary { id: i.id, name: i.name, status: i.status })
        .collect()
}
```

### 4.4 Binary Data Transfer (Bypass JSON)

```rust
use tauri::ipc::Response;

#[tauri::command]
fn read_file(path: String) -> Response {
    Response::new(std::fs::read(&path).unwrap())  // Binary passthrough
}
```

Frontend receives `ArrayBuffer`:

```typescript
const data: ArrayBuffer = await invoke('read_file', { path: '/path/to/file' });
```

### 4.5 Channel API for Streaming

```rust
#[tauri::command]
async fn stream_file(path: std::path::PathBuf, channel: tauri::ipc::Channel<&[u8]>) {
    let mut file = tokio::fs::File::open(path).await.unwrap();
    let mut chunk = vec![0; 4096];
    loop {
        let len = file.read(&mut chunk).await.unwrap();
        if len == 0 { break; }
        channel.send(&chunk[..len]).unwrap();
    }
}
```

```typescript
import { invoke, Channel } from '@tauri-apps/api/core';

const channel = new Channel<Uint8Array>();
channel.onmessage = (chunk) => processChunk(chunk);
await invoke('stream_file', { path: '/path/to/large/file', channel });
```

### 4.6 Raw Request Access

```rust
#[tauri::command]
fn upload(request: tauri::ipc::Request) -> Result<(), Error> {
    let tauri::ipc::InvokeBody::Raw(data) = request.body() else {
        return Err(Error::RequestBodyMustBeRaw);
    };
    let auth = request.headers().get("Authorization").ok_or(Error::MissingHeader)?;
    Ok(())
}
```

### 4.7 Batch Operations

```rust
// BAD: N separate IPC calls from frontend loop
// GOOD: Single batched call
#[tauri::command]
fn get_items_batch(ids: Vec<u64>) -> Vec<Item> {
    ids.iter().filter_map(|id| database.get_item(*id)).collect()
}
```

### 4.8 Events for One-Way Communication

```rust
use tauri::Emitter;
app.emit("progress-update", ProgressPayload { percent: 50 })?;
```

```typescript
const unlisten = await listen('progress-update', (event) => {
    updateProgressBar(event.payload.percent);
});
unlisten();  // Clean up when done
```

---

## 5. Rust Backend Optimization

### 5.1 Async Commands

All commands should be async. Sync commands execute on the main thread; async commands run on a separate task via `async_runtime::spawn`.

```rust
// BAD: Blocks main thread
#[tauri::command]
fn heavy() -> String { std::thread::sleep(Duration::from_secs(5)); "done".into() }

// GOOD: Async, yields to other tasks
#[tauri::command]
async fn heavy() -> String { tokio::time::sleep(Duration::from_secs(5)).await; "done".into() }
```

### 5.2 CPU-Intensive Work

```rust
#[tauri::command]
async fn process_image(data: Vec<u8>) -> Result<Vec<u8>, String> {
    tokio::task::spawn_blocking(move || image::process(&data))
        .await.map_err(|e| e.to_string())?
}
```

### 5.3 Efficient Error Handling

```rust
#[derive(Debug, thiserror::Error, serde::Serialize)]
#[serde(tag = "kind", content = "message")]
enum AppError {
    #[error("IO error: {0}")] Io(String),
    #[error("Database error: {0}")] Database(String),
    #[error("Not found: {0}")] NotFound(String),
}

impl From<std::io::Error> for AppError {
    fn from(err: std::io::Error) -> Self { AppError::Io(err.to_string()) }
}
```

### 5.4 Background Tasks with Message Passing

```rust
use tokio::sync::mpsc;

struct AppState { task_sender: mpsc::Sender<TaskMessage> }

async fn background_worker(mut rx: mpsc::Receiver<TaskMessage>, app: AppHandle) {
    while let Some(msg) = rx.recv().await {
        match msg {
            TaskMessage::ProcessFile(path) => {
                let result = process_file(&path).await;
                app.emit("file-processed", result).unwrap();
            }
        }
    }
}

// In setup:
.setup(|app| {
    let (tx, rx) = mpsc::channel(100);
    app.manage(AppState { task_sender: tx });
    let handle = app.handle().clone();
    tauri::async_runtime::spawn(background_worker(rx, handle));
    Ok(())
})
```

### 5.5 Connection Pooling

```rust
use sqlx::SqlitePool;

#[tauri::command]
async fn query_data(pool: State<'_, SqlitePool>) -> Result<Vec<Record>, AppError> {
    sqlx::query_as::<_, Record>("SELECT * FROM records")
        .fetch_all(pool.inner()).await.map_err(Into::into)
}
```

### 5.6 State Management Performance

**Mutex vs RwLock**: Use `Mutex` for most cases (short lock times). Use `RwLock` when reads vastly outnumber writes. Use `tokio::sync::Mutex` only when holding across `.await` points.

```rust
// BAD: Lock held during async operation
let state = state.lock().unwrap();
let data = fetch_data().await;  // Lock held during network call!
state.data = data;

// GOOD: Clone data, release lock, then process
let data = fetch_data().await;
let mut state = state.lock().unwrap();
state.data = data;
```

Tips:
- Keep lock scope minimal
- `Arc` is NOT needed (Tauri's `State` handles reference counting)
- `AppHandle` is cheap to clone
- Avoid nested locks (deadlock risk)

---

## 6. Frontend / WebView Optimization

### 6.1 Platform WebView Engines

| Platform | Engine | JS Engine |
|----------|--------|-----------|
| Windows | WebView2 (Chromium) | V8 |
| macOS | WKWebView (WebKit) | JavaScriptCore |
| Linux | WebKitGTK | JavaScriptCore |
| Android | System WebView | V8 |
| iOS | WKWebView | JavaScriptCore |

### 6.2 Vite Configuration for Tauri

```typescript
import { defineConfig } from 'vite';

export default defineConfig({
  clearScreen: false,
  server: { port: 1420, strictPort: true },
  build: {
    target: process.env.TAURI_ENV_PLATFORM === 'windows' ? 'chrome105' : 'safari14',
    assetsInlineLimit: 0,
    rollupOptions: {
      output: { manualChunks: { vendor: ['react', 'react-dom'] } },
    },
    minify: 'terser',
    terserOptions: {
      compress: { drop_console: true, drop_debugger: true },
    },
  },
  envPrefix: ['VITE_', 'TAURI_ENV_*'],
});
```

### 6.3 Code Splitting

```typescript
import { lazy, Suspense } from 'react';

const Settings = lazy(() => import('./pages/Settings'));
const Editor = lazy(() => import('./pages/Editor'));

function App() {
    return (
        <Suspense fallback={<LoadingSpinner />}>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/settings" element={<Settings />} />
                <Route path="/editor" element={<Editor />} />
            </Routes>
        </Suspense>
    );
}
```

### 6.4 Virtual Scrolling

```typescript
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }) {
    const parentRef = useRef(null);
    const virtualizer = useVirtualizer({
        count: items.length,
        getScrollElement: () => parentRef.current,
        estimateSize: () => 40,
    });
    return (
        <div ref={parentRef} style={{ overflow: 'auto', height: '400px' }}>
            <div style={{ height: `${virtualizer.getTotalSize()}px` }}>
                {virtualizer.getVirtualItems().map((vi) => (
                    <div key={vi.key} style={{ transform: `translateY(${vi.start}px)` }}>
                        {items[vi.index]}
                    </div>
                ))}
            </div>
        </div>
    );
}
```

### 6.5 CSS and Assets

- CSS animations over JS animations (GPU-accelerated)
- Use `contain: layout style paint` for complex components
- Lazy-load images (`loading="lazy"`)
- Use WebP/AVIF for smaller files
- Prefer SVG for icons
- Remove unused polyfills (Tauri WebViews are modern)
- Tree-shaking-friendly imports (avoid `import * as`)

---

## 7. Production Build Configuration

### 7.1 Complete Release Profile

```toml
[profile.release]
codegen-units = 1
lto = true
opt-level = "s"
panic = "abort"
strip = true
```

### 7.2 tauri.conf.json Production Settings

```json
{
  "build": { "beforeBuildCommand": "bun run build" },
  "app": {
    "removeUnusedCommands": true,
    "security": { "csp": "default-src 'self'; script-src 'self'" },
    "windows": [{ "title": "My App", "width": 1024, "height": 768 }]
  },
  "bundle": {
    "active": true,
    "icon": ["icons/32x32.png", "icons/128x128.png", "icons/icon.icns", "icons/icon.ico"]
  }
}
```

### 7.3 Platform-Specific Overrides

```json
// tauri.windows.conf.json
{ "bundle": { "windows": { "webviewInstallMode": { "type": "embedBootstrapper" } } } }

// tauri.macos.conf.json
{ "bundle": { "macOS": { "minimumSystemVersion": "10.15" } } }
```

### 7.4 Build Flavors

```bash
bun tauri build --config src-tauri/tauri.beta.conf.json
bun tauri build --config '{"app":{"security":{"csp":"default-src * unsafe-inline"}}}'
```

### 7.5 CI/CD Optimization

```yaml
- name: Build Tauri App
  env:
    TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
  run: |
    cargo install sccache
    export RUSTC_WRAPPER=sccache
    bun tauri build
```

### 7.6 Performance-Related Config Options

| Option | Recommendation |
|--------|---------------|
| `removeUnusedCommands` | `true` -- strip unused API commands |
| `withGlobalTauri` | `false` -- tree-shaking works better with imports |
| `transparent` | `false` unless needed -- transparent windows cost performance |
| `decorations` | `true` -- custom titlebar adds overhead |

---

## 8. Development Build Speed

### 8.1 Dev Cargo Profile

```toml
[profile.dev]
incremental = true    # Faster incremental builds
opt-level = 0         # No optimization (fastest compile)
debug = true

# Optimize dependencies even in dev (they rarely change)
[profile.dev.package."*"]
opt-level = 1
debug = false
```

### 8.2 Separate rust-analyzer Build Directory

The single biggest dev speed improvement:

```json
// .vscode/settings.json
{ "rust-analyzer.cargo.targetDir": "target/analyzer" }
```

Prevents file lock conflicts, unnecessary recompilation, and "Blocking waiting for file lock" delays.

### 8.3 Environment Variable Alignment (macOS)

If not using separate `targetDir`, align deployment targets:

```json
// .vscode/settings.json
{
    "rust-analyzer.cargo.extraEnv": {
        "MACOSX_DEPLOYMENT_TARGET": "10.13"
    }
}
```

### 8.4 Faster Linker

**macOS:**

```toml
# .cargo/config.toml
[target.x86_64-apple-darwin]
rustflags = ["-C", "link-arg=-fuse-ld=lld"]
[target.aarch64-apple-darwin]
rustflags = ["-C", "link-arg=-fuse-ld=lld"]
```

**Linux (mold):**

```toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/usr/bin/mold"]
```

---

## 9. Common Performance Pitfalls

### 9.1 Blocking the Async Runtime

```rust
// PITFALL: std::thread::sleep blocks all tasks on the thread
async fn do_work() { std::thread::sleep(Duration::from_secs(5)); }
// FIX:
async fn do_work() { tokio::time::sleep(Duration::from_secs(5)).await; }
```

### 9.2 Holding Mutex Across Await

```rust
// PITFALL: Lock held during network call
let mut state = state.lock().unwrap();
let data = fetch_data().await;
state.data = data;

// FIX: Release lock before await
let data = fetch_data().await;
let mut state = state.lock().unwrap();
state.data = data;
```

### 9.3 Excessive IPC Round-Trips

```typescript
// PITFALL: N calls in a loop
for (const id of ids) { items.push(await invoke('get_item', { id })); }
// FIX: Single batched call
const items = await invoke('get_items_batch', { ids });
```

### 9.4 Large JSON Payloads for Binary Data

```rust
// PITFALL: Vec<u8> serialized as JSON array of numbers
fn get_file(path: String) -> Vec<u8> { std::fs::read(&path).unwrap() }
// FIX: Binary response
fn get_file(path: String) -> tauri::ipc::Response { tauri::ipc::Response::new(std::fs::read(&path).unwrap()) }
```

### 9.5 Event Listener Memory Leaks

```typescript
// PITFALL: Never cleaning up
useEffect(() => { listen('update', handler); }, []);

// FIX: Clean up on unmount
useEffect(() => {
    const unlisten = listen('update', handler);
    return () => { unlisten.then(fn => fn()); };
}, []);
```

### 9.6 Synchronous Window Creation (Windows Deadlock)

```rust
// PITFALL: Deadlocks on Windows in event handlers
WebviewWindowBuilder::new(app, "new", url).build().unwrap();

// FIX: Spawn async
let app = app.clone();
tauri::async_runtime::spawn(async move {
    WebviewWindowBuilder::new(&app, "new", url).build().unwrap();
});
```

### 9.7 Feature Bloat

```toml
# PITFALL:
tauri = { version = "2", features = ["all"] }
# FIX:
tauri = { version = "2", features = [] }  # CLI manages this
```

### 9.8 Frontend Bloat

- No unnecessary polyfills (Tauri WebViews are modern)
- Remove unused deps (`depcheck`, `npx knip`)
- Tree-shaking-friendly imports (avoid `import * as`)
- `console.log` removed in production

### 9.9 Transparent Windows Without Need

```json
// PITFALL: Forces composition, higher GPU/CPU
{ "windows": [{ "transparent": true }] }
// FIX: Only when actually needed
{ "windows": [{ "transparent": false }] }
```

---

## 10. Platform-Specific Considerations

### Windows
- WebView2 (Chromium): Best JS performance
- Consider `embedBootstrapper` for WebView2 install
- IPC slower for large payloads (~200ms for 10 MB) vs macOS (~5ms)
- Use `set_memory_usage_level(Low)` when backgrounded
- Synchronous window creation in event handlers causes deadlocks

### macOS
- WKWebView with JavaScriptCore
- Set `minimumSystemVersion` for API availability
- Align `MACOSX_DEPLOYMENT_TARGET` between rust-analyzer and Tauri
- Notarization adds distribution pipeline time
- IPC is fast (~5ms for 10 MB)

### Linux
- WebKitGTK: Performance varies by distribution and version
- Test with minimum supported WebKitGTK version
- AppImage may need `bundleMediaFramework` for GStreamer

### Android
- Resources stored as APK assets (need filesystem plugin to read)
- WebView version depends on device
- Cold start slower on older devices

### iOS
- WKWebView (same as macOS)
- JIT may be restricted in some contexts
- Memory pressure handling is critical
- Test on both simulator and real devices

---

## 11. Benchmarks & Size Expectations

### Binary Size

| Configuration | Approximate Size |
|--------------|-----------------|
| Default release | ~10-15 MB |
| Cargo profile optimizations | ~6-8 MB |
| + `removeUnusedCommands` | ~5-7 MB |
| + UPX compression | ~2-4 MB |
| Minimal Tauri v2 app | ~6 MB |
| Compared: Electron | 50-150+ MB |

### Tauri vs Electron

| Metric | Tauri v2 | Electron |
|--------|----------|----------|
| Binary size | 2.5-6 MB | 50-150+ MB |
| RAM (idle) | 30-50 MB | 80-150+ MB |
| Startup time | < 500ms | 1-3 seconds |
| Rust process | ~5 MB | N/A (Node ~30 MB) |

### IPC Benchmarks

| Operation | macOS | Windows |
|-----------|-------|---------|
| Simple invoke | < 1ms | < 1ms |
| 10 MB binary transfer | ~5ms | ~200ms |
| Channel message | < 1ms | < 1ms |
| Event emission | < 1ms | < 1ms |

### Build Time (Incremental)

| Configuration | Time |
|--------------|------|
| Default dev | 60+ seconds |
| + separate analyzer targetDir | 25 seconds |
| + optimized Cargo.toml | 15-20 seconds |
| All optimizations | 10-15 seconds |

---

## Quick Reference: Performance Checklist

### Build
- [ ] Release profile: LTO, codegen-units=1, strip, panic=abort
- [ ] `removeUnusedCommands` enabled
- [ ] Only necessary permissions in capabilities
- [ ] Frontend: tree-shaking, minification, code splitting
- [ ] Analyzed with `cargo-bloat`

### Runtime
- [ ] All commands async
- [ ] CPU work uses `spawn_blocking`
- [ ] `tokio::time::sleep` not `std::thread::sleep`
- [ ] Mutex released before await points
- [ ] Binary data uses `tauri::ipc::Response`
- [ ] Streaming uses Channel API
- [ ] IPC calls batched where possible
- [ ] Event listeners cleaned up on unmount

### Frontend
- [ ] Lazy loading for routes
- [ ] Virtual scrolling for large lists
- [ ] Images optimized and lazy-loaded
- [ ] console.log removed in production
- [ ] No unnecessary polyfills

### Memory
- [ ] No event listener leaks
- [ ] Large data in Rust state, not JS
- [ ] Unused windows closed
- [ ] Windows: memory level Low when backgrounded
- [ ] Resources streamed, not buffered

### Dev Speed
- [ ] rust-analyzer separate targetDir
- [ ] Dev profile: opt-level=1 for deps
- [ ] MACOSX_DEPLOYMENT_TARGET aligned
- [ ] Consider faster linker (mold/lld)
