---
title: Minimize Lock Scope in Commands
impact: HIGH
impactDescription: Holding a Mutex lock across .await points blocks other commands from accessing state and can cause deadlocks in async contexts.
tags:
  - state
  - rust
  - concurrency
  - async
  - deadlock
---

`std::sync::Mutex` is not designed for async code -- its guard is not `Send`, and holding it across an `.await` point will either fail to compile or (with `tokio::sync::Mutex`) block the entire task scheduler. Even when it compiles, holding a lock while awaiting I/O means no other command can access that state until the I/O completes, turning concurrent commands into sequential ones.

The fix is to scope the lock tightly: acquire the lock, clone or extract the data you need, drop the lock, then perform async work.

## Incorrect

Holding a lock across `.await` blocks other commands and risks deadlocks:

```rust
// src-tauri/src/commands/sync.rs

use crate::state::AppState;
use tauri::State;

#[tauri::command]
async fn sync_workspace(
    workspace_id: String,
    state: State<'_, AppState>,
) -> Result<String, String> {
    // Lock acquired here...
    let mut data = state.workspaces.lock().map_err(|e| e.to_string())?;

    let workspace = data
        .get(&workspace_id)
        .ok_or_else(|| format!("Workspace {workspace_id} not found"))?
        .clone();

    // Lock is STILL held across this .await -- any other command
    // that needs state.workspaces is now blocked until this HTTP
    // request completes (could be seconds or timeout).
    let response = reqwest::get(&workspace.remote_url)
        .await
        .map_err(|e| format!("Sync request failed: {e}"))?;

    let remote_data = response
        .text()
        .await
        .map_err(|e| format!("Failed to read response: {e}"))?;

    // Update state after network call
    data.get_mut(&workspace_id)
        .ok_or_else(|| "Workspace disappeared".to_string())?
        .last_sync = Some(chrono::Utc::now().to_rfc3339());

    Ok(remote_data)
    // Lock finally dropped here -- potentially seconds later
}
```

## Correct

Scope the lock tightly -- clone data out, drop the lock, do async work, then re-acquire:

```rust
// src-tauri/src/commands/sync.rs

use crate::state::AppState;
use tauri::State;

#[tauri::command]
async fn sync_workspace(
    workspace_id: String,
    state: State<'_, AppState>,
) -> Result<String, String> {
    // 1. Acquire lock, extract what we need, release immediately
    let remote_url = {
        let data = state.workspaces.lock().map_err(|e| e.to_string())?;
        let workspace = data
            .get(&workspace_id)
            .ok_or_else(|| format!("Workspace {workspace_id} not found"))?;
        workspace.remote_url.clone()
    }; // Lock dropped here -- other commands can proceed

    // 2. Perform async work without holding any lock
    let response = reqwest::get(&remote_url)
        .await
        .map_err(|e| format!("Sync request failed: {e}"))?;

    let remote_data = response
        .text()
        .await
        .map_err(|e| format!("Failed to read response: {e}"))?;

    // 3. Re-acquire lock briefly to update state
    {
        let mut data = state.workspaces.lock().map_err(|e| e.to_string())?;
        if let Some(workspace) = data.get_mut(&workspace_id) {
            workspace.last_sync = Some(chrono::Utc::now().to_rfc3339());
        }
    } // Lock dropped immediately after update

    Ok(remote_data)
}
```

Key principles:
- Use block scoping (`{ ... }`) to make lock lifetimes explicit and visible
- Clone data out of the lock before any `.await`
- Re-acquire the lock for updates rather than holding it the entire time
- Check that the data still exists after re-acquiring (it may have been removed concurrently)

## Reference

- [Tokio docs: Holding a MutexGuard across an .await](https://tokio.rs/tokio/tutorial/shared-state#holding-a-mutexguard-across-an-await)
