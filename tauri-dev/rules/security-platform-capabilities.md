---
title: Use Platform-Specific Capabilities
impact: MEDIUM
impactDescription: Desktop and mobile platforms have different security surfaces. A single capability file grants the same permissions everywhere, which is either too permissive on mobile or too restrictive on desktop.
tags:
  - security
  - permissions
  - capabilities
  - mobile
  - cross-platform
---

Tauri v2 supports targeting capabilities to specific platforms using the `platforms` field. Desktop apps may need shell access, system tray controls, or window management -- APIs that do not exist or should not be exposed on mobile. Conversely, mobile apps may need camera or biometric permissions that are irrelevant on desktop. Using a single capability file for all platforms either over-privileges mobile or under-privileges desktop.

Split capabilities by platform and grant only what each surface requires.

## Incorrect

A single capability file grants every permission to every platform:

```json5
// src-tauri/capabilities/default.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Default permissions for all platforms",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:allow-open",
    "shell:allow-execute",       // Dangerous on mobile
    "dialog:allow-open",
    "dialog:allow-save",
    "notification:default",
    "window:allow-set-size",     // Not relevant on mobile
    "window:allow-set-position", // Not relevant on mobile
    "window:allow-set-fullscreen",
    "fs:default",
    "camera:default",            // Not relevant on desktop
    "biometric:default"          // Not relevant on desktop
  ]
}
```

Mobile devices get shell execution access, and desktop builds require camera permissions that are never used.

## Correct

Create separate capability files that target specific platforms:

```json5
// src-tauri/capabilities/base.json
// Shared permissions for all platforms
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "base",
  "description": "Core permissions shared across all platforms",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    "dialog:allow-save",
    "notification:default",
    {
      "identifier": "fs:allow-read-text-file",
      "allow": [{ "path": "$APPDATA/**" }]
    },
    {
      "identifier": "fs:allow-write-text-file",
      "allow": [{ "path": "$APPDATA/**" }]
    }
  ]
}
```

```json5
// src-tauri/capabilities/desktop.json
// Desktop-only permissions
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "desktop",
  "description": "Desktop-specific permissions",
  "platforms": ["linux", "macOS", "windows"],
  "windows": ["main"],
  "permissions": [
    "shell:allow-open",
    "window:allow-set-size",
    "window:allow-set-position",
    "window:allow-set-fullscreen",
    "window:allow-center",
    "window:allow-set-decorations",
    "tray:default"
  ]
}
```

```json5
// src-tauri/capabilities/mobile.json
// Mobile-only permissions
{
  "$schema": "../gen/schemas/mobile-schema.json",
  "identifier": "mobile",
  "description": "Mobile-specific permissions",
  "platforms": ["android", "iOS"],
  "windows": ["main"],
  "permissions": [
    "camera:default",
    "biometric:default",
    "haptics:default"
  ]
}
```

Valid platform values are: `"linux"`, `"macOS"`, `"windows"`, `"android"`, `"iOS"`.

## Reference

- [Tauri v2 Security -- Capabilities Configuration](https://v2.tauri.app/security/capabilities/#configuration)
- [Tauri v2 -- Mobile Development](https://v2.tauri.app/develop/#mobile)
