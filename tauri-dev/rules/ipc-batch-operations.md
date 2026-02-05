---
title: Batch IPC Calls to Reduce Round-Trips
impact: HIGH
impactDescription: Each invoke() is a full IPC round-trip with serialization overhead. Sequential calls for related data can add 50-200ms of latency, especially on Windows.
tags:
  - ipc
  - performance
  - typescript
  - rust
---

Every `invoke()` call involves JSON serialization on the frontend, message passing through the Tauri IPC bridge, JSON deserialization in Rust, execution, then the reverse path back. On macOS this round-trip is approximately 5ms for small payloads, but on Windows with larger payloads it can reach 200ms or more.

When you need multiple related pieces of data, create a single command that returns all of them at once rather than issuing separate calls.

## Incorrect

Making multiple sequential IPC calls for data that could be fetched together:

```typescript
// src/lib/api/project.ts

import { invoke } from "@tauri-apps/api/core";

export async function loadProjectView(projectId: string) {
  // Each invoke() is a full round-trip. 4 calls = 4x the latency.
  // On Windows this can easily add 200-400ms to page load.
  const project = await invoke<Project>("get_project", { projectId });
  const files = await invoke<FileEntry[]>("list_project_files", { projectId });
  const config = await invoke<ProjectConfig>("get_project_config", { projectId });
  const recentSessions = await invoke<Session[]>("get_recent_sessions", {
    projectId,
    limit: 10,
  });

  return { project, files, config, recentSessions };
}
```

```rust
// src-tauri/src/commands/project.rs

// Four separate commands, each doing its own disk I/O and serialization
#[tauri::command]
async fn get_project(project_id: String) -> Result<Project, String> { /* ... */ }

#[tauri::command]
async fn list_project_files(project_id: String) -> Result<Vec<FileEntry>, String> { /* ... */ }

#[tauri::command]
async fn get_project_config(project_id: String) -> Result<ProjectConfig, String> { /* ... */ }

#[tauri::command]
async fn get_recent_sessions(
    project_id: String,
    limit: usize,
) -> Result<Vec<Session>, String> { /* ... */ }
```

## Correct

Combine related data into a single command that returns everything at once:

```rust
// src-tauri/src/commands/project.rs

use serde::Serialize;

#[derive(Serialize)]
pub struct ProjectView {
    pub project: Project,
    pub files: Vec<FileEntry>,
    pub config: ProjectConfig,
    pub recent_sessions: Vec<Session>,
}

#[tauri::command]
async fn get_project_view(
    project_id: String,
    session_limit: usize,
) -> Result<ProjectView, String> {
    let project = load_project(&project_id)
        .map_err(|e| format!("Failed to load project: {e}"))?;

    let files = list_files(&project.root_path)
        .map_err(|e| format!("Failed to list files: {e}"))?;

    let config = load_config(&project_id)
        .map_err(|e| format!("Failed to load config: {e}"))?;

    let recent_sessions = query_sessions(&project_id, session_limit)
        .map_err(|e| format!("Failed to load sessions: {e}"))?;

    Ok(ProjectView {
        project,
        files,
        config,
        recent_sessions,
    })
}
```

```typescript
// src/lib/api/project.ts

import { invoke } from "@tauri-apps/api/core";

interface ProjectView {
  project: Project;
  files: FileEntry[];
  config: ProjectConfig;
  recentSessions: Session[];
}

export async function loadProjectView(
  projectId: string
): Promise<ProjectView> {
  // Single round-trip for all related data.
  // Tauri handles camelCase <-> snake_case conversion via serde.
  try {
    return await invoke<ProjectView>("get_project_view", {
      projectId,
      sessionLimit: 10,
    });
  } catch (error) {
    throw new Error(
      `Failed to load project view: ${error}`
    );
  }
}
```

Keep the individual commands available for cases where only one piece of data is needed (e.g., refreshing just the file list). The batched command is for the common case of loading a full view.

## Reference

- [Tauri v2 Performance Guide](https://v2.tauri.app/concept/inter-process-communication/)
