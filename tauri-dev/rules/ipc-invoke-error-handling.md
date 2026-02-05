---
title: Handle invoke() Rejections on Frontend
impact: CRITICAL
impactDescription: Unhandled invoke() rejections cause silent failures, lost error context, and unhandled promise rejection warnings that crash in strict mode.
tags:
  - ipc
  - typescript
  - error-handling
  - frontend
---

`invoke()` returns a `Promise` that rejects when the Rust command returns an `Err` variant. If you do not handle the rejection, errors are silently swallowed or produce unhandled-rejection warnings. In production, this leads to UI states that appear frozen or broken with no feedback to the user.

Always wrap `invoke()` in `try/catch` or chain `.catch()`, and surface errors to the user or logging system.

## Incorrect

Calling `invoke()` without error handling silently drops backend failures:

```typescript
// src/lib/api/workspace.ts

import { invoke } from "@tauri-apps/api/core";

export async function loadWorkspace(id: string) {
  // If the Rust command returns Err, this rejects silently.
  // The caller gets undefined instead of workspace data,
  // and no error is shown to the user.
  const workspace = await invoke("get_workspace", { id });
  return workspace;
}

// src/components/WorkspaceLoader.tsx

function WorkspaceLoader({ id }: { id: string }) {
  const [workspace, setWorkspace] = useState(null);

  useEffect(() => {
    // No .catch() -- unhandled rejection if command fails.
    // React won't catch this. The component stays in loading
    // state forever with no indication of what went wrong.
    loadWorkspace(id).then(setWorkspace);
  }, [id]);

  if (!workspace) return <LoadingSpinner />;
  return <WorkspaceView workspace={workspace} />;
}
```

## Correct

Handle errors explicitly and surface them to the user:

```typescript
// src/lib/api/workspace.ts

import { invoke } from "@tauri-apps/api/core";

// Define a typed error structure matching your Rust error type
interface CommandError {
  kind: string;
  message: string;
}

export async function loadWorkspace(id: string) {
  try {
    const workspace = await invoke<Workspace>("get_workspace", { id });
    return workspace;
  } catch (error) {
    // Tauri passes the Err value as-is. If your Rust command returns
    // Result<T, String>, error will be a string. If it returns a
    // serializable error struct, you get that object.
    const message =
      typeof error === "string" ? error : (error as CommandError).message;

    console.error(`Failed to load workspace ${id}:`, message);
    throw new Error(`Workspace load failed: ${message}`);
  }
}

// src/components/WorkspaceLoader.tsx

function WorkspaceLoader({ id }: { id: string }) {
  const [workspace, setWorkspace] = useState<Workspace | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;

    loadWorkspace(id)
      .then((ws) => {
        if (!cancelled) setWorkspace(ws);
      })
      .catch((err: Error) => {
        if (!cancelled) setError(err.message);
      });

    return () => {
      cancelled = true;
    };
  }, [id]);

  if (error) return <ErrorBanner message={error} />;
  if (!workspace) return <LoadingSpinner />;
  return <WorkspaceView workspace={workspace} />;
}
```

The corresponding Rust command should return a structured error:

```rust
// src-tauri/src/commands/workspace.rs

use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct CommandError {
    pub kind: String,
    pub message: String,
}

impl From<std::io::Error> for CommandError {
    fn from(err: std::io::Error) -> Self {
        CommandError {
            kind: "io".to_string(),
            message: err.to_string(),
        }
    }
}

#[tauri::command]
async fn get_workspace(id: String) -> Result<Workspace, CommandError> {
    let workspace = load_from_disk(&id)?;
    Ok(workspace)
}
```

## Reference

- [Tauri v2 Commands Guide -- Error Handling](https://v2.tauri.app/develop/calling-rust/#error-handling)
