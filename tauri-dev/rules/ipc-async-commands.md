---
title: Use Async Commands with Owned Types
impact: CRITICAL
impactDescription: Async commands that borrow arguments will fail to compile. This is the most common Tauri IPC mistake.
tags:
  - ipc
  - rust
  - async
  - commands
---

Tauri async commands are desugared into functions that return `Future`s, and Rust futures must be `'static` (they cannot borrow from their caller). This means all command parameters must be **owned types** -- `String` instead of `&str`, `Vec<T>` instead of `&[T]`, `PathBuf` instead of `&Path`, etc.

Synchronous commands _can_ borrow because they execute immediately, but async commands cannot. Since most Tauri commands should be async (to avoid blocking the main thread), prefer owned types by default.

## Incorrect

Using borrowed types in an async command causes a compile error:

```rust
// src-tauri/src/commands/files.rs

#[tauri::command]
async fn read_file(path: &str) -> Result<String, String> {
    // ERROR: borrowed data escapes outside of function
    // `path` is borrowed from the invoke handler but the
    // future must be 'static
    let contents = tokio::fs::read_to_string(path)
        .await
        .map_err(|e| e.to_string())?;
    Ok(contents)
}

#[tauri::command]
async fn write_files(paths: &[String], contents: &[String]) -> Result<(), String> {
    // ERROR: same issue -- slices are borrowed references
    for (path, content) in paths.iter().zip(contents.iter()) {
        tokio::fs::write(path, content)
            .await
            .map_err(|e| e.to_string())?;
    }
    Ok(())
}
```

The compiler will reject both commands because the generated `Future` would hold references to data owned by the invoke handler's stack frame, which is dropped before the future completes.

## Correct

Use owned types for all async command parameters:

```rust
// src-tauri/src/commands/files.rs

use std::path::PathBuf;

#[tauri::command]
async fn read_file(path: PathBuf) -> Result<String, String> {
    let contents = tokio::fs::read_to_string(&path)
        .await
        .map_err(|e| format!("Failed to read {}: {}", path.display(), e))?;
    Ok(contents)
}

#[tauri::command]
async fn write_files(
    paths: Vec<PathBuf>,
    contents: Vec<String>,
) -> Result<(), String> {
    for (path, content) in paths.iter().zip(contents.iter()) {
        tokio::fs::write(path, content)
            .await
            .map_err(|e| format!("Failed to write {}: {}", path.display(), e))?;
    }
    Ok(())
}
```

On the frontend, simply pass the values -- Tauri's JSON serialization handles the conversion:

```typescript
// src/lib/api/files.ts

import { invoke } from "@tauri-apps/api/core";

export async function readFile(path: string): Promise<string> {
  return invoke<string>("read_file", { path });
}

export async function writeFiles(
  paths: string[],
  contents: string[]
): Promise<void> {
  return invoke("write_files", { paths, contents });
}
```

## Reference

- [Tauri v2 Commands Guide -- Async Commands](https://v2.tauri.app/develop/calling-rust/#async-commands)
