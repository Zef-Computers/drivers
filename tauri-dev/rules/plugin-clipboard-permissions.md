---
title: Clipboard Has No Default Permissions
impact: MEDIUM
impactDescription: Unlike most Tauri plugins, clipboard-manager:default grants zero permissions. Clipboard operations silently fail until you explicitly add read and write permissions.
tags:
  - plugin
  - permissions
  - capabilities
  - security
---

Most Tauri v2 plugins include a `:default` permission set that grants basic read/write access. The clipboard plugin is an exception -- `clipboard-manager:default` grants **no permissions at all**. This is a deliberate security decision because clipboard access can expose sensitive data like passwords and tokens. If you only add the default permission, all clipboard operations will fail with a permission error at runtime, with no compile-time warning.

## Incorrect

Adding only the default permission grants nothing:

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "clipboard-manager:default"
    // This grants ZERO clipboard permissions.
    // clipboard-manager:default is intentionally empty.
  ]
}
```

```typescript
// src/lib/clipboard.ts

import { writeText, readText } from "@tauri-apps/plugin-clipboard-manager";

// Both of these will fail at runtime with a permission error:
// "clipboard-manager.writeText not allowed"
await writeText("Hello, world!");
const text = await readText();
```

## Correct

Explicitly declare `allow-read` and `allow-write` permissions:

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "clipboard-manager:default",
    "clipboard-manager:allow-read",
    "clipboard-manager:allow-write"
  ]
}
```

If your app only needs to write to the clipboard (e.g., a "Copy to clipboard" button) but never read from it, omit the read permission to follow the principle of least privilege:

```json
// src-tauri/capabilities/default.json (write-only)

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "clipboard-manager:default",
    "clipboard-manager:allow-write"
  ]
}
```

With correct permissions, the frontend API works as expected:

```typescript
// src/lib/clipboard.ts

import { writeText, readText } from "@tauri-apps/plugin-clipboard-manager";

export async function copyToClipboard(text: string): Promise<void> {
  try {
    await writeText(text);
  } catch (error) {
    console.error("Failed to copy to clipboard:", error);
  }
}

export async function pasteFromClipboard(): Promise<string> {
  try {
    return await readText();
  } catch (error) {
    console.error("Failed to read clipboard:", error);
    return "";
  }
}
```

## Reference

- [Tauri v2 Clipboard Plugin -- Permissions](https://v2.tauri.app/plugin/clipboard/)
