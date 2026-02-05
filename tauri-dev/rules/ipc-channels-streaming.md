---
title: Use Channels for Streaming Data
impact: MEDIUM
impactDescription: Polling with repeated invoke() calls wastes IPC round-trips and CPU. Using event emitters loses message ordering. Channels provide ordered, efficient streaming.
tags:
  - ipc
  - streaming
  - rust
  - typescript
  - performance
---

When a backend operation produces incremental results -- progress updates, log lines, search results, or file system events -- use `tauri::ipc::Channel<T>` to stream data to the frontend. Channels are ordered, efficient, and designed for this exact pattern.

Avoid polling with repeated `invoke()` calls (wastes round-trips) or using the event system (events are broadcast and unordered). Channels give you a dedicated, type-safe pipe from a specific command invocation to the calling frontend code.

## Incorrect

Polling the backend for progress creates unnecessary IPC overhead:

```typescript
// src/lib/api/indexer.ts

import { invoke } from "@tauri-apps/api/core";

export async function indexProject(
  projectPath: string,
  onProgress: (percent: number) => void
): Promise<void> {
  // Start indexing
  await invoke("start_indexing", { projectPath });

  // Poll for progress -- each call is a full IPC round-trip.
  // At 100ms intervals for a 30-second operation, that is
  // 300 round-trips just for progress updates.
  while (true) {
    const progress = await invoke<number>("get_indexing_progress");
    onProgress(progress);
    if (progress >= 100) break;
    await new Promise((r) => setTimeout(r, 100));
  }
}
```

```rust
// src-tauri/src/commands/indexer.rs

use std::sync::Mutex;
use tauri::State;

struct IndexProgress(Mutex<f64>);

#[tauri::command]
async fn start_indexing(
    project_path: String,
    progress: State<'_, IndexProgress>,
) -> Result<(), String> {
    // Spawn work and update shared progress state
    let progress = progress.0.lock().unwrap();
    *progress = 0.0;
    // ... spawn indexing task that updates progress ...
    Ok(())
}

#[tauri::command]
fn get_indexing_progress(
    progress: State<'_, IndexProgress>,
) -> Result<f64, String> {
    // Called hundreds of times just to check a number
    Ok(*progress.0.lock().unwrap())
}
```

## Correct

Use `Channel<T>` to stream progress directly from the command:

```rust
// src-tauri/src/commands/indexer.rs

use serde::Serialize;
use tauri::ipc::Channel;

#[derive(Clone, Serialize)]
#[serde(rename_all = "camelCase", tag = "type")]
pub enum IndexEvent {
    #[serde(rename_all = "camelCase")]
    Progress {
        percent: f64,
        files_processed: usize,
        total_files: usize,
    },
    #[serde(rename_all = "camelCase")]
    FileIndexed {
        path: String,
    },
    #[serde(rename_all = "camelCase")]
    Complete {
        total_files: usize,
        duration_ms: u64,
    },
    #[serde(rename_all = "camelCase")]
    Error {
        message: String,
        path: Option<String>,
    },
}

#[tauri::command]
async fn index_project(
    project_path: String,
    on_event: Channel<IndexEvent>,
) -> Result<(), String> {
    let entries = collect_file_entries(&project_path)
        .map_err(|e| format!("Failed to scan project: {e}"))?;

    let total = entries.len();
    let start = std::time::Instant::now();

    for (i, entry) in entries.iter().enumerate() {
        match index_file(entry).await {
            Ok(_) => {
                // Send progress update -- delivered in order, no polling needed
                let _ = on_event.send(IndexEvent::Progress {
                    percent: ((i + 1) as f64 / total as f64) * 100.0,
                    files_processed: i + 1,
                    total_files: total,
                });
                let _ = on_event.send(IndexEvent::FileIndexed {
                    path: entry.to_string_lossy().to_string(),
                });
            }
            Err(e) => {
                let _ = on_event.send(IndexEvent::Error {
                    message: e.to_string(),
                    path: Some(entry.to_string_lossy().to_string()),
                });
            }
        }
    }

    let _ = on_event.send(IndexEvent::Complete {
        total_files: total,
        duration_ms: start.elapsed().as_millis() as u64,
    });

    Ok(())
}
```

On the frontend, pass a `Channel` callback to receive events:

```typescript
// src/lib/api/indexer.ts

import { invoke, Channel } from "@tauri-apps/api/core";

type IndexEvent =
  | { type: "progress"; percent: number; filesProcessed: number; totalFiles: number }
  | { type: "fileIndexed"; path: string }
  | { type: "complete"; totalFiles: number; durationMs: number }
  | { type: "error"; message: string; path: string | null };

export async function indexProject(
  projectPath: string,
  onEvent: (event: IndexEvent) => void
): Promise<void> {
  const channel = new Channel<IndexEvent>();
  channel.onmessage = onEvent;

  try {
    await invoke("index_project", {
      projectPath,
      onEvent: channel,
    });
  } catch (error) {
    throw new Error(`Indexing failed: ${error}`);
  }
}

// Usage in a React component:
// indexProject("/path/to/project", (event) => {
//   if (event.type === "progress") setProgress(event.percent);
//   if (event.type === "complete") setDone(true);
// });
```

## Reference

- [Tauri v2 Channels](https://v2.tauri.app/develop/calling-rust/#channels)
