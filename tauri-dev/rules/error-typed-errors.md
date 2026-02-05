---
title: Use Typed Errors with thiserror
impact: HIGH
impactDescription: Returning raw String errors loses error categorization, makes frontend error handling brittle, and prevents pattern matching on error kinds.
tags:
  - error-handling
  - rust
  - thiserror
  - serialization
---

Tauri commands that return `Result<T, String>` force every call site to use `.map_err(|e| e.to_string())`, which discards the original error type and makes it impossible for the frontend to distinguish between "file not found" and "permission denied." Instead, define a custom error enum with `thiserror::Error` for ergonomic Rust error handling, and implement `serde::Serialize` manually so the error crosses the IPC boundary as structured data.

Do **not** derive `Serialize` on the error enum directly -- `thiserror` generates a `source()` method that conflicts with serde's field serialization. Implement `Serialize` by hand to control the shape of the JSON the frontend receives.

## Incorrect

Returning `String` errors discards all type information:

```rust
// src-tauri/src/commands/files.rs

#[tauri::command]
async fn read_config(path: String) -> Result<String, String> {
    let contents = tokio::fs::read_to_string(&path)
        .await
        .map_err(|e| e.to_string())?;

    let parsed: serde_json::Value = serde_json::from_str(&contents)
        .map_err(|e| e.to_string())?;

    Ok(parsed.to_string())
}
```

The frontend receives a plain string like `"No such file or directory (os error 2)"` and has no reliable way to determine the error category.

## Correct

Define a typed error enum with `thiserror` and a manual `Serialize` impl:

```rust
// src-tauri/src/errors.rs

use serde::Serialize;

#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("File not found: {0}")]
    NotFound(String),

    #[error("Permission denied: {0}")]
    PermissionDenied(String),

    #[error("Invalid configuration: {0}")]
    InvalidConfig(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),
}

// Manual Serialize impl -- do NOT #[derive(Serialize)] with thiserror
impl Serialize for AppError {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: serde::Serializer,
    {
        use serde::ser::SerializeStruct;

        let mut state = serializer.serialize_struct("AppError", 2)?;
        let kind = match self {
            AppError::NotFound(_) => "not_found",
            AppError::PermissionDenied(_) => "permission_denied",
            AppError::InvalidConfig(_) => "invalid_config",
            AppError::Io(_) => "io_error",
            AppError::Json(_) => "json_error",
        };
        state.serialize_field("kind", kind)?;
        state.serialize_field("message", &self.to_string())?;
        state.end()
    }
}
```

Use the typed error in commands:

```rust
// src-tauri/src/commands/files.rs

use crate::errors::AppError;
use std::path::PathBuf;

#[tauri::command]
async fn read_config(path: PathBuf) -> Result<String, AppError> {
    let contents = tokio::fs::read_to_string(&path).await.map_err(|e| {
        match e.kind() {
            std::io::ErrorKind::NotFound => AppError::NotFound(path.display().to_string()),
            std::io::ErrorKind::PermissionDenied => {
                AppError::PermissionDenied(path.display().to_string())
            }
            _ => AppError::Io(e),
        }
    })?;

    let parsed: serde_json::Value = serde_json::from_str(&contents)?;
    Ok(parsed.to_string())
}
```

## Reference

- [Tauri v2 Guide -- Error Handling in Commands](https://v2.tauri.app/develop/calling-rust/#error-handling)
- [thiserror crate documentation](https://docs.rs/thiserror/latest/thiserror/)
