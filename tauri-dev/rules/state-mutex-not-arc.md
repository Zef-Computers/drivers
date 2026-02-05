---
title: Use Mutex Without Arc for Tauri State
impact: CRITICAL
impactDescription: Wrapping state in Arc<Mutex<T>> when Tauri already manages state behind an Arc causes unnecessary double-wrapping, extra indirection, and confusing access patterns.
tags:
  - state
  - rust
  - concurrency
  - tauri-managed-state
---

Tauri's `.manage()` method wraps the provided value in an `Arc` internally, making it safe to share across command handlers without you adding your own `Arc`. When you wrap your state in `Arc<Mutex<T>>` before passing it to `.manage()`, Tauri wraps that in another `Arc`, giving you `Arc<Arc<Mutex<T>>>` -- an unnecessary layer of indirection.

Place the `Mutex` (or `RwLock`) inside a struct and pass that struct directly to `.manage()`.

## Incorrect

Double-wrapping state with Arc when Tauri already provides one:

```rust
// src-tauri/src/lib.rs

use std::sync::{Arc, Mutex};
use std::collections::HashMap;

// Double Arc: Tauri wraps this Arc<Mutex<...>> in another Arc internally,
// resulting in Arc<Arc<Mutex<HashMap<...>>>>
type AppCache = Arc<Mutex<HashMap<String, CachedDocument>>>;

pub fn run() {
    let cache: AppCache = Arc::new(Mutex::new(HashMap::new()));

    tauri::Builder::default()
        .manage(cache)
        .invoke_handler(tauri::generate_handler![get_cached_doc, cache_doc])
        .run(tauri::generate_context!())
        .expect("error running tauri app");
}

// src-tauri/src/commands/cache.rs

use std::sync::{Arc, Mutex};
use std::collections::HashMap;
use tauri::State;

// State<'_, Arc<Mutex<...>>> -- the outer Arc is redundant
#[tauri::command]
async fn get_cached_doc(
    key: String,
    cache: State<'_, Arc<Mutex<HashMap<String, CachedDocument>>>>,
) -> Result<Option<CachedDocument>, String> {
    let map = cache.lock().map_err(|e| e.to_string())?;
    Ok(map.get(&key).cloned())
}

#[tauri::command]
async fn cache_doc(
    key: String,
    doc: CachedDocument,
    cache: State<'_, Arc<Mutex<HashMap<String, CachedDocument>>>>,
) -> Result<(), String> {
    let mut map = cache.lock().map_err(|e| e.to_string())?;
    map.insert(key, doc);
    Ok(())
}
```

## Correct

Let Tauri handle the `Arc` -- put the `Mutex` inside a named struct:

```rust
// src-tauri/src/state.rs

use std::sync::Mutex;
use std::collections::HashMap;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CachedDocument {
    pub content: String,
    pub last_modified: u64,
    pub mime_type: String,
}

pub struct AppCache {
    pub docs: Mutex<HashMap<String, CachedDocument>>,
}

impl AppCache {
    pub fn new() -> Self {
        Self {
            docs: Mutex::new(HashMap::new()),
        }
    }
}

// src-tauri/src/lib.rs

mod state;
use state::AppCache;

pub fn run() {
    tauri::Builder::default()
        // Tauri wraps AppCache in Arc internally.
        // Commands receive State<'_, AppCache> which derefs through Arc.
        .manage(AppCache::new())
        .invoke_handler(tauri::generate_handler![get_cached_doc, cache_doc])
        .run(tauri::generate_context!())
        .expect("error running tauri app");
}

// src-tauri/src/commands/cache.rs

use crate::state::{AppCache, CachedDocument};
use tauri::State;

#[tauri::command]
async fn get_cached_doc(
    key: String,
    cache: State<'_, AppCache>,
) -> Result<Option<CachedDocument>, String> {
    let map = cache.docs.lock().map_err(|e| e.to_string())?;
    Ok(map.get(&key).cloned())
}

#[tauri::command]
async fn cache_doc(
    key: String,
    doc: CachedDocument,
    cache: State<'_, AppCache>,
) -> Result<(), String> {
    let mut map = cache.docs.lock().map_err(|e| e.to_string())?;
    map.insert(key, doc);
    Ok(())
}
```

A named struct also lets you group related state and add methods, making the code easier to maintain as the application grows.

## Reference

- [Tauri v2 State Management](https://v2.tauri.app/develop/state-management/)
