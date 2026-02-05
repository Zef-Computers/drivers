---
title: Implement Custom Title Bars with Drag Regions
impact: MEDIUM
impactDescription: Missing drag regions or incorrect decoration settings produce windows that cannot be moved, or that render a native title bar on top of the custom one.
tags:
  - window
  - drag-region
  - macos
  - windows
  - linux
---

Custom title bars require disabling the native window decorations and marking specific HTML elements with `data-tauri-drag-region` so Tauri knows which areas should allow window dragging. Forgetting either step results in a window that cannot be moved by the user, or a double title bar where the native one renders on top of your custom one.

## Incorrect

Enabling a custom title bar without disabling decorations or marking drag regions:

```json
// src-tauri/tauri.conf.json

{
  "app": {
    "windows": [
      {
        "label": "main",
        "title": "My App",
        "width": 1200,
        "height": 800
      }
    ]
  }
}
```

```html
<!-- src/components/TitleBar.tsx renders this HTML -->
<!-- Without data-tauri-drag-region, the user cannot drag the window -->
<!-- Without decorations: false, the native title bar still renders -->
<div class="titlebar">
  <span>My App</span>
  <div class="titlebar-buttons">
    <button>—</button>
    <button>✕</button>
  </div>
</div>
```

## Correct

Disable native decorations in `tauri.conf.json` and use `data-tauri-drag-region` on the title bar element:

```json
// src-tauri/tauri.conf.json

{
  "app": {
    "windows": [
      {
        "label": "main",
        "title": "My App",
        "width": 1200,
        "height": 800,
        "decorations": false
      }
    ]
  }
}
```

Build the custom title bar component with drag region and window controls:

```typescript
// src/components/TitleBar.tsx

import { getCurrentWindow } from "@tauri-apps/api/window";

export function TitleBar() {
  const appWindow = getCurrentWindow();

  return (
    // data-tauri-drag-region enables OS-native window dragging on
    // this element. Any interactive children (buttons, inputs) will
    // still receive click events normally.
    <div
      data-tauri-drag-region
      className="flex h-8 select-none items-center justify-between bg-neutral-900 px-3"
    >
      <span className="text-sm font-medium text-white">My App</span>

      <div className="flex gap-1">
        <button
          onClick={() => appWindow.minimize()}
          className="rounded px-2 py-0.5 text-neutral-400 hover:bg-neutral-700"
        >
          &#x2014;
        </button>
        <button
          onClick={() => appWindow.toggleMaximize()}
          className="rounded px-2 py-0.5 text-neutral-400 hover:bg-neutral-700"
        >
          &#x25A1;
        </button>
        <button
          onClick={() => appWindow.close()}
          className="rounded px-2 py-0.5 text-neutral-400 hover:bg-red-600 hover:text-white"
        >
          &#x2715;
        </button>
      </div>
    </div>
  );
}
```

On macOS, if you want the traffic light buttons to remain, use `hiddenTitle` and `titleBarStyle` instead of disabling decorations entirely:

```json
// src-tauri/tauri.conf.json (macOS-friendly variant)

{
  "app": {
    "windows": [
      {
        "label": "main",
        "title": "My App",
        "width": 1200,
        "height": 800,
        "titleBarStyle": "Overlay",
        "hiddenTitle": true
      }
    ]
  }
}
```

## Reference

- [Tauri v2 Window Customization -- Title Bar](https://v2.tauri.app/develop/window-customization/#title-bar)
