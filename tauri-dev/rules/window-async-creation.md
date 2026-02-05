---
title: Create Windows Asynchronously
impact: HIGH
impactDescription: Synchronous window creation from Tauri commands deadlocks on Windows because the main thread is blocked waiting for the command to return.
tags:
  - window
  - async
  - multi-window
  - commands
---

Creating a `WebviewWindow` from a synchronous Tauri command blocks the main thread. On Windows, window creation requires the main thread to process OS messages, so a sync command that calls `.build()` will deadlock -- the command is waiting on the main thread, and the main thread is waiting for the command to return. This does not always manifest on macOS, making it a particularly insidious cross-platform bug.

## Incorrect

Synchronous window creation deadlocks on Windows:

```rust
// src-tauri/src/commands/windows.rs

use tauri::{AppHandle, WebviewWindowBuilder, WebviewUrl};

// WRONG: sync command blocks the main thread during window creation.
// On Windows, .build() needs the main thread to process OS window
// messages, but the main thread is blocked by this sync command.
#[tauri::command]
fn open_settings(app: AppHandle) -> Result<(), String> {
    WebviewWindowBuilder::new(&app, "settings", WebviewUrl::App("/settings".into()))
        .title("Settings")
        .inner_size(600.0, 400.0)
        .build()
        .map_err(|e| e.to_string())?;
    Ok(())
}
```

## Correct

Use an async command so the main thread is free to process window messages:

```rust
// src-tauri/src/commands/windows.rs

use tauri::{AppHandle, WebviewWindowBuilder, WebviewUrl};

// Option 1: async command (preferred)
// The async runtime yields control, allowing the main thread to
// process the window creation messages.
#[tauri::command]
async fn open_settings(app: AppHandle) -> Result<(), String> {
    WebviewWindowBuilder::new(&app, "settings", WebviewUrl::App("/settings".into()))
        .title("Settings")
        .inner_size(600.0, 400.0)
        .build()
        .map_err(|e| e.to_string())?;
    Ok(())
}
```

If you must use a sync command (rare), dispatch window creation to the main thread explicitly:

```rust
// src-tauri/src/commands/windows.rs

use tauri::{AppHandle, WebviewWindowBuilder, WebviewUrl};

// Option 2: dispatch to main thread from sync command.
// run_on_main_thread schedules the closure and returns immediately,
// so the sync command does not block window creation.
#[tauri::command]
fn open_settings(app: AppHandle) -> Result<(), String> {
    let app_clone = app.clone();
    app.run_on_main_thread(move || {
        WebviewWindowBuilder::new(
            &app_clone,
            "settings",
            WebviewUrl::App("/settings".into()),
        )
        .title("Settings")
        .inner_size(600.0, 400.0)
        .build()
        .expect("failed to create settings window");
    })
    .map_err(|e| e.to_string())?;
    Ok(())
}
```

Frontend invocation is the same for either approach:

```typescript
// src/lib/api/windows.ts

import { invoke } from "@tauri-apps/api/core";

export async function openSettings(): Promise<void> {
  await invoke("open_settings");
}
```

## Reference

- [Tauri v2 Window Guide -- Creating Windows](https://v2.tauri.app/develop/window-customization/)
- [Tauri v2 Commands Guide -- Async Commands](https://v2.tauri.app/develop/calling-rust/#async-commands)
