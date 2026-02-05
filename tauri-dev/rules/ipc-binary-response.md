---
title: Use Binary Response for Large Data
impact: MEDIUM
impactDescription: JSON-serializing binary data (Vec<u8>) causes base64 encoding with 33% size overhead and significant CPU cost for large payloads.
tags:
  - ipc
  - performance
  - rust
  - binary
---

When a Tauri command returns `Vec<u8>`, serde serializes it as a JSON array of numbers or base64 string, adding at least 33% overhead and considerable serialization time. For payloads above a few kilobytes, use `tauri::ipc::Response` to send raw bytes over the IPC bridge without JSON encoding.

On the frontend, `invoke()` returns an `ArrayBuffer` when the backend uses `Response`, which you can process directly or convert to the needed format.

## Incorrect

Returning binary data as a regular command result causes JSON serialization overhead:

```rust
// src-tauri/src/commands/files.rs

#[tauri::command]
async fn read_file_bytes(path: String) -> Result<Vec<u8>, String> {
    // This Vec<u8> gets JSON-serialized as a base64 string or
    // number array. A 10MB file becomes ~13.3MB of JSON, plus
    // the CPU cost of encoding/decoding.
    let bytes = tokio::fs::read(&path)
        .await
        .map_err(|e| format!("Failed to read {path}: {e}"))?;
    Ok(bytes)
}

#[tauri::command]
async fn generate_thumbnail(
    path: String,
    width: u32,
    height: u32,
) -> Result<Vec<u8>, String> {
    let img = image::open(&path)
        .map_err(|e| format!("Failed to open image: {e}"))?;
    let thumb = img.thumbnail(width, height);
    let mut buf = Vec::new();
    thumb
        .write_to(&mut std::io::Cursor::new(&mut buf), image::ImageFormat::Png)
        .map_err(|e| format!("Failed to encode thumbnail: {e}"))?;
    // PNG bytes go through base64 encoding -- wasteful for images
    Ok(buf)
}
```

## Correct

Use `tauri::ipc::Response` to send raw bytes without JSON serialization:

```rust
// src-tauri/src/commands/files.rs

use tauri::ipc::Response;

#[tauri::command]
async fn read_file_bytes(path: String) -> Result<Response, String> {
    let bytes = tokio::fs::read(&path)
        .await
        .map_err(|e| format!("Failed to read {path}: {e}"))?;
    // Raw bytes sent directly over IPC -- no base64, no JSON overhead.
    Ok(Response::new(bytes))
}

#[tauri::command]
async fn generate_thumbnail(
    path: String,
    width: u32,
    height: u32,
) -> Result<Response, String> {
    let img = image::open(&path)
        .map_err(|e| format!("Failed to open image: {e}"))?;
    let thumb = img.thumbnail(width, height);
    let mut buf = Vec::new();
    thumb
        .write_to(&mut std::io::Cursor::new(&mut buf), image::ImageFormat::Png)
        .map_err(|e| format!("Failed to encode thumbnail: {e}"))?;
    Ok(Response::new(buf))
}
```

On the frontend, `invoke()` returns an `ArrayBuffer` that you can use directly:

```typescript
// src/lib/api/files.ts

import { invoke } from "@tauri-apps/api/core";

export async function readFileBytes(path: string): Promise<Uint8Array> {
  try {
    // When the Rust side returns Response, invoke() gives us ArrayBuffer
    const buffer = await invoke<ArrayBuffer>("read_file_bytes", { path });
    return new Uint8Array(buffer);
  } catch (error) {
    throw new Error(`Failed to read file bytes: ${error}`);
  }
}

export async function generateThumbnail(
  path: string,
  width: number,
  height: number
): Promise<string> {
  try {
    const buffer = await invoke<ArrayBuffer>("generate_thumbnail", {
      path,
      width,
      height,
    });
    // Convert raw PNG bytes to a data URL for <img> display
    const blob = new Blob([buffer], { type: "image/png" });
    return URL.createObjectURL(blob);
  } catch (error) {
    throw new Error(`Failed to generate thumbnail: ${error}`);
  }
}
```

## Reference

- [Tauri v2 IPC Response](https://docs.rs/tauri/latest/tauri/ipc/struct.Response.html)
