---
title: Complete All Four Plugin Installation Steps
impact: HIGH
impactDescription: Missing any of the four plugin installation steps causes silent runtime failures -- the plugin appears installed but its APIs return permission errors or undefined behavior.
tags:
  - plugin
  - security
  - capabilities
  - permissions
---

Every Tauri v2 plugin requires four installation steps: (1) add the Cargo dependency, (2) register the plugin in `lib.rs`, (3) install the npm package, and (4) declare capabilities. Missing the Cargo dep or lib.rs registration causes compile errors, which are easy to catch. But missing the npm package or capability declaration produces **silent runtime failures** -- the JavaScript API exists but calls fail with opaque permission errors or return `undefined`.

## Incorrect

Adding only the Cargo dependency and npm package, but forgetting plugin registration and capabilities:

```toml
# src-tauri/Cargo.toml

[dependencies]
tauri = { version = "2", features = [] }
tauri-plugin-fs = "2"  # Step 1: Cargo dep ✓
```

```rust
// src-tauri/src/lib.rs

pub fn run() {
    tauri::Builder::default()
        // Step 2: MISSING -- forgot .plugin(tauri_plugin_fs::init())
        // The plugin crate is compiled but never registered with Tauri.
        // All fs API calls from the frontend will fail silently.
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```typescript
// src/lib/api/files.ts

// Step 3: npm package installed ✓
// But without plugin registration and capabilities, this returns
// a permission error at runtime.
import { readTextFile } from "@tauri-apps/plugin-fs";

const content = await readTextFile("config.json");
// Error: "fs.readTextFile not allowed. Permissions don't allow this"
```

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default"
    // Step 4: MISSING -- no fs permissions declared.
    // Even if the plugin were registered, the frontend cannot call it.
  ]
}
```

## Correct

Complete all four steps for every plugin. Here is the full process using `tauri-plugin-fs` as an example:

**Step 1: Add the Cargo dependency**

```toml
# src-tauri/Cargo.toml

[dependencies]
tauri = { version = "2", features = [] }
tauri-plugin-fs = "2"
```

**Step 2: Register the plugin in lib.rs**

```rust
// src-tauri/src/lib.rs

pub fn run() {
    tauri::Builder::default()
        // Register EVERY plugin you depend on.
        // Without this line, the Rust side of the plugin is never initialized
        // and all frontend API calls will fail.
        .plugin(tauri_plugin_fs::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**Step 3: Install the npm package**

```bash
# From the project root (or wherever your package.json lives)
npm install @tauri-apps/plugin-fs
# or: bun add @tauri-apps/plugin-fs
```

**Step 4: Declare capabilities**

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:default",
    "fs:allow-read-text-file",
    "fs:allow-write-text-file"
  ]
}
```

Now the frontend can safely use the plugin:

```typescript
// src/lib/api/files.ts

import { readTextFile, writeTextFile } from "@tauri-apps/plugin-fs";

export async function loadConfig(): Promise<AppConfig> {
  const raw = await readTextFile("config.json", {
    baseDir: BaseDirectory.AppConfig,
  });
  return JSON.parse(raw);
}
```

## Reference

- [Tauri v2 Plugin Development -- Using a Plugin](https://v2.tauri.app/develop/plugins/)
- [Tauri v2 Capabilities Guide](https://v2.tauri.app/security/capabilities/)
