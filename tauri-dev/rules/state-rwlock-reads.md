---
title: Use RwLock for Read-Heavy State
impact: MEDIUM
impactDescription: Using Mutex for state that is read frequently and written rarely forces all readers to wait in line, limiting throughput of concurrent commands.
tags:
  - state
  - rust
  - concurrency
  - performance
---

`Mutex` provides exclusive access -- only one thread can hold the lock at a time, whether reading or writing. For state that is read far more often than it is written (application config, user preferences, cached metadata), this creates unnecessary contention. Multiple commands that only need to read the data are forced to wait for each other.

`RwLock` allows multiple concurrent readers while still providing exclusive access for writers. When your state follows a read-heavy, write-rarely pattern, `RwLock` provides better throughput.

## Incorrect

Using Mutex for application settings that are read on almost every command but written only when the user changes a preference:

```rust
// src-tauri/src/state.rs

use std::sync::Mutex;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AppSettings {
    pub theme: String,
    pub editor_font_size: u32,
    pub autosave_interval_ms: u64,
    pub recent_projects: Vec<String>,
    pub telemetry_enabled: bool,
}

pub struct AppState {
    // Mutex forces all readers to serialize -- only one command
    // can read settings at a time, even though reads don't
    // conflict with each other.
    pub settings: Mutex<AppSettings>,
}

// src-tauri/src/commands/settings.rs

use crate::state::AppState;
use tauri::State;

// This command is called frequently (on navigation, editor load, etc.)
// With Mutex, concurrent calls block each other unnecessarily.
#[tauri::command]
fn get_editor_font_size(state: State<'_, AppState>) -> Result<u32, String> {
    let settings = state.settings.lock().map_err(|e| e.to_string())?;
    Ok(settings.editor_font_size)
}

#[tauri::command]
fn get_theme(state: State<'_, AppState>) -> Result<String, String> {
    let settings = state.settings.lock().map_err(|e| e.to_string())?;
    Ok(settings.theme.clone())
}

#[tauri::command]
fn get_settings(state: State<'_, AppState>) -> Result<AppSettings, String> {
    let settings = state.settings.lock().map_err(|e| e.to_string())?;
    Ok(settings.clone())
}
```

## Correct

Use RwLock to allow concurrent reads, with exclusive access only for writes:

```rust
// src-tauri/src/state.rs

use std::sync::RwLock;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AppSettings {
    pub theme: String,
    pub editor_font_size: u32,
    pub autosave_interval_ms: u64,
    pub recent_projects: Vec<String>,
    pub telemetry_enabled: bool,
}

impl Default for AppSettings {
    fn default() -> Self {
        Self {
            theme: "dark".to_string(),
            editor_font_size: 14,
            autosave_interval_ms: 1000,
            recent_projects: Vec::new(),
            telemetry_enabled: false,
        }
    }
}

pub struct AppState {
    // RwLock allows many concurrent readers. Writers get exclusive
    // access only when needed (settings changes are rare).
    pub settings: RwLock<AppSettings>,
}

impl AppState {
    pub fn new(settings: AppSettings) -> Self {
        Self {
            settings: RwLock::new(settings),
        }
    }
}

// src-tauri/src/commands/settings.rs

use crate::state::{AppSettings, AppState};
use tauri::State;

// Multiple commands can read settings concurrently -- no blocking.
#[tauri::command]
fn get_editor_font_size(state: State<'_, AppState>) -> Result<u32, String> {
    let settings = state.settings.read().map_err(|e| e.to_string())?;
    Ok(settings.editor_font_size)
}

#[tauri::command]
fn get_theme(state: State<'_, AppState>) -> Result<String, String> {
    let settings = state.settings.read().map_err(|e| e.to_string())?;
    Ok(settings.theme.clone())
}

#[tauri::command]
fn get_settings(state: State<'_, AppState>) -> Result<AppSettings, String> {
    let settings = state.settings.read().map_err(|e| e.to_string())?;
    Ok(settings.clone())
}

// Only the update command needs write access -- this blocks readers
// briefly, but it happens rarely (user manually changes a setting).
#[tauri::command]
async fn update_settings(
    updates: AppSettings,
    state: State<'_, AppState>,
) -> Result<(), String> {
    {
        let mut settings = state.settings.write().map_err(|e| e.to_string())?;
        *settings = updates.clone();
    } // Write lock released

    // Persist to disk outside the lock
    save_settings_to_disk(&updates)
        .await
        .map_err(|e| format!("Failed to persist settings: {e}"))?;

    Ok(())
}

async fn save_settings_to_disk(settings: &AppSettings) -> Result<(), std::io::Error> {
    let json = serde_json::to_string_pretty(settings)
        .map_err(|e| std::io::Error::new(std::io::ErrorKind::Other, e))?;
    let config_path = dirs::config_dir()
        .ok_or_else(|| std::io::Error::new(
            std::io::ErrorKind::NotFound,
            "Config directory not found",
        ))?
        .join("my-app")
        .join("settings.json");
    tokio::fs::write(&config_path, json).await
}
```

Use `RwLock` when:
- Reads outnumber writes by 10x or more
- Read operations are frequent (every command, every render cycle)
- Write operations are infrequent (user actions, config changes)

Stick with `Mutex` when:
- Reads and writes are roughly equal
- Lock hold time is very short (the overhead of RwLock's bookkeeping is not worth it)
- You only have a single writer and no concurrent readers

## Reference

- [std::sync::RwLock documentation](https://doc.rust-lang.org/std/sync/struct.RwLock.html)
