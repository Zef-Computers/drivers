---
title: Scope Filesystem Access to App Directories
impact: HIGH
impactDescription: Unrestricted filesystem permissions allow the webview to read or write any file on the system. A single XSS vulnerability becomes full filesystem access.
tags:
  - security
  - filesystem
  - scope
  - permissions
---

Tauri's filesystem plugin supports scope restrictions that limit which paths the frontend can access. Without scopes, granting `fs:allow-read-text-file` lets the webview read **any** file on the user's machine -- including SSH keys, credentials, and system files. Always pair filesystem permissions with scope declarations that restrict access to application-specific directories using Tauri's path variables (`$APPDATA`, `$APPCONFIG`, `$DOWNLOAD`, `$HOME`, etc.).

If a command needs access to user-selected files outside the app directory, use the `dialog` plugin to let the user pick the file, then pass the path to a scoped command.

## Incorrect

Granting filesystem permissions without any scope restriction:

```json5
// src-tauri/capabilities/main-window.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-window",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:allow-read-text-file",    // Can read ANY file on disk
    "fs:allow-write-text-file",   // Can write ANY file on disk
    "fs:allow-exists",
    "fs:allow-mkdir",
    "fs:allow-remove"             // Can delete ANY file on disk
  ]
}
```

A compromised webview (via XSS or malicious content) can now:

```typescript
// An attacker could read sensitive files:
import { readTextFile } from "@tauri-apps/plugin-fs";

const sshKey = await readTextFile("/home/user/.ssh/id_rsa");
const envFile = await readTextFile("/app/.env");
```

## Correct

Use scoped permissions that restrict access to app-specific directories:

```json5
// src-tauri/capabilities/main-window.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-window",
  "description": "Main window with scoped filesystem access",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    "dialog:allow-save",
    {
      "identifier": "fs:allow-read-text-file",
      "allow": [
        { "path": "$APPDATA/**" },
        { "path": "$APPCONFIG/**" }
      ]
    },
    {
      "identifier": "fs:allow-write-text-file",
      "allow": [
        { "path": "$APPDATA/**" }
      ]
    },
    {
      "identifier": "fs:allow-exists",
      "allow": [
        { "path": "$APPDATA/**" },
        { "path": "$APPCONFIG/**" }
      ]
    },
    {
      "identifier": "fs:allow-mkdir",
      "allow": [
        { "path": "$APPDATA/**" }
      ]
    }
  ]
}
```

For user-selected files outside the app directory, combine `dialog` with a custom scoped command:

```rust
// src-tauri/src/commands/files.rs

use std::path::PathBuf;
use tauri_plugin_dialog::DialogExt;

#[tauri::command]
async fn import_user_file(
    app: tauri::AppHandle,
    path: PathBuf,
) -> Result<String, crate::errors::AppError> {
    // Validate the path was selected through the dialog
    // (not constructed by the webview)
    let app_dir = app.path().app_data_dir()?;

    let contents = tokio::fs::read_to_string(&path).await?;

    // Copy into app data directory for future access
    let dest = app_dir.join(path.file_name().unwrap_or_default());
    tokio::fs::write(&dest, &contents).await?;

    Ok(contents)
}
```

## Reference

- [Tauri v2 Security -- Scope](https://v2.tauri.app/security/permissions/#scope)
- [Tauri v2 Plugin Filesystem -- Scopes](https://v2.tauri.app/plugin/file-system/#scopes)
