---
title: Configure Permissions Before Production
impact: CRITICAL
impactDescription: Tauri v2 denies all IPC access by default. Commands that work in development will silently fail in production builds without explicit capability declarations.
tags:
  - security
  - permissions
  - capabilities
  - production
---

Tauri v2 uses a deny-by-default permission model. Every IPC command and plugin API the frontend calls must be explicitly allowed through capability files in `src-tauri/capabilities/`. During development, some commands may appear to work due to development-mode behavior, but production builds strictly enforce the capability system. If a command is not listed in any capability, the frontend's `invoke()` call will reject with a permission error.

Always create capability files early in development and test with production builds before shipping.

## Incorrect

No capability files exist -- relying on dev-mode permissiveness:

```
src-tauri/
├── capabilities/        # empty directory or missing entirely
├── src/
│   └── commands/
│       └── files.rs     # defines read_file, write_file, list_dir
├── tauri.conf.json
└── Cargo.toml
```

```typescript
// src/lib/api/files.ts

// These calls work in `tauri dev` but FAIL silently in production:
export const readFile = (path: string) =>
  invoke<string>("read_file", { path });

export const writeFile = (path: string, contents: string) =>
  invoke("write_file", { path, contents });

export const listDir = (path: string) =>
  invoke<string[]>("list_dir", { path });
```

In production, every `invoke()` call rejects with:

```
Unhandled Promise Rejection: command read_file not found
```

## Correct

Define explicit capabilities that grant each window access to the commands it needs:

```json5
// src-tauri/capabilities/main-window.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-window",
  "description": "Permissions for the main application window",
  "windows": ["main"],
  "permissions": [
    // Custom app commands
    "read_file",
    "write_file",
    "list_dir",

    // Plugin permissions (also deny-by-default)
    "core:default",
    "dialog:allow-open",
    "dialog:allow-save",
    "fs:allow-read-text-file",
    "fs:allow-write-text-file",
    "shell:allow-open"
  ]
}
```

Register the capabilities directory in `tauri.conf.json` (this is the default location, but verify it exists):

```json5
// src-tauri/tauri.conf.json
{
  "app": {
    "security": {
      "capabilities": []
      // When empty, Tauri auto-discovers from src-tauri/capabilities/
    }
  }
}
```

Verify permissions work in a production build:

```bash
# Build and test with production permissions
cargo tauri build --debug

# Or use the built-in capability validation
cargo tauri info
```

## Reference

- [Tauri v2 Security -- Capabilities](https://v2.tauri.app/security/capabilities/)
- [Tauri v2 Security -- Permissions](https://v2.tauri.app/security/permissions/)
