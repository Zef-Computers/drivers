---
title: Remove Unused Commands from Binary (Tauri 2.4+)
impact: MEDIUM
impactDescription: Unused IPC commands and their dependencies are still compiled into the binary, increasing build times and binary size unnecessarily.
tags:
  - performance
  - binary-size
  - build
  - commands
---

When you register commands with `.invoke_handler(tauri::generate_handler![...])`, every command in the list is compiled into the final binary -- even if no frontend code ever calls it. In Tauri 2.4+, the `removeUnusedCommands` configuration option enables tree-shaking at the IPC layer: commands that are not referenced by any capability permission are excluded from the binary. This reduces both binary size and compilation time by eliminating dead code and its transitive dependencies.

## Incorrect

Registering commands that are no longer used by the frontend:

```rust
// src-tauri/src/lib.rs

pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![
            commands::get_workspace,
            commands::save_workspace,
            commands::export_to_csv,     // Feature was removed months ago
            commands::legacy_migrate,     // One-time migration, already ran
            commands::debug_dump_state,   // Dev-only, should not ship
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default"
    // Only get_workspace and save_workspace are actually used,
    // but all 5 commands are compiled into the binary.
  ]
}
```

## Correct

Enable `removeUnusedCommands` in `tauri.conf.json` (requires Tauri 2.4+):

```json
// src-tauri/tauri.conf.json

{
  "app": {
    "security": {
      "capabilities": [],
      "removeUnusedCommands": true
    }
  }
}
```

With this flag enabled, only commands that are referenced by at least one capability permission will be included in the binary. Commands not mentioned in any capability file are stripped at build time.

Declare permissions only for the commands your frontend actually uses:

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "workspace:allow-get-workspace",
    "workspace:allow-save-workspace"
  ]
}
```

The commands can still all be registered in the handler -- unused ones will be automatically excluded:

```rust
// src-tauri/src/lib.rs

pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![
            commands::get_workspace,
            commands::save_workspace,
            commands::export_to_csv,     // Automatically excluded -- no capability references it
            commands::legacy_migrate,     // Automatically excluded
            commands::debug_dump_state,   // Automatically excluded
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

For a cleaner codebase, also remove truly dead commands from the source. The `removeUnusedCommands` flag is a safety net, not a substitute for housekeeping.

## Reference

- [Tauri v2 Security Configuration](https://v2.tauri.app/reference/config/#securityconfig)
