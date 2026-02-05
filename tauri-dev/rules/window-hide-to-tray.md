---
title: Hide Window to System Tray on Close
impact: MEDIUM
impactDescription: Without overriding close behavior, clicking the window close button terminates the entire application instead of hiding to the system tray.
tags:
  - window
  - plugin
  - macos
  - windows
  - linux
---

Many desktop applications should minimize to the system tray when the user clicks the close button, rather than quitting entirely. Tauri's default behavior destroys the window and exits the process. To implement hide-to-tray, you must intercept the `CloseRequested` window event, call `prevent_close()` to cancel destruction, and then hide the window. You also need the `tray-icon` feature to create the tray icon itself.

## Incorrect

Default close behavior exits the application with no way to restore it from the tray:

```rust
// src-tauri/src/lib.rs

// With no close handler, clicking the window X button destroys
// the window and exits the app. The user loses any background
// tasks, and there is no tray icon to restore the window.
pub fn run() {
    tauri::Builder::default()
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Correct

Intercept the close event, prevent window destruction, and hide instead:

```rust
// src-tauri/src/lib.rs

use tauri::{
    image::Image,
    tray::TrayIconBuilder,
    Manager, WindowEvent,
};

pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            // Create the system tray icon during setup.
            // The icon file lives in src-tauri/icons/tray-icon.png
            let _tray = TrayIconBuilder::new()
                .icon(Image::from_path("icons/tray-icon.png")?)
                .tooltip("My App")
                .on_tray_icon_event(|tray, event| {
                    use tauri::tray::TrayIconEvent;
                    // Show the window when the tray icon is clicked
                    if matches!(event, TrayIconEvent::Click { .. }) {
                        let app = tray.app_handle();
                        if let Some(window) = app.get_webview_window("main") {
                            let _ = window.show();
                            let _ = window.set_focus();
                        }
                    }
                })
                .build(app)?;

            Ok(())
        })
        .on_window_event(|window, event| {
            // Intercept the close request for the main window.
            // prevent_close() stops the window from being destroyed,
            // and hide() removes it from the taskbar/dock.
            if let WindowEvent::CloseRequested { api, .. } = event {
                if window.label() == "main" {
                    api.prevent_close();
                    let _ = window.hide();
                }
            }
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

Add an explicit "Quit" option so the user can actually exit when they want to:

```rust
// Add a menu item to the tray for quitting

use tauri::{
    menu::{Menu, MenuItem},
    tray::TrayIconBuilder,
    Manager,
};

// Inside .setup(|app| { ... })
let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;
let menu = Menu::with_items(app, &[&quit])?;

let _tray = TrayIconBuilder::new()
    .icon(Image::from_path("icons/tray-icon.png")?)
    .tooltip("My App")
    .menu(&menu)
    .on_menu_event(|app, event| {
        if event.id() == "quit" {
            app.exit(0);
        }
    })
    .on_tray_icon_event(|tray, event| {
        use tauri::tray::TrayIconEvent;
        if matches!(event, TrayIconEvent::Click { .. }) {
            let app = tray.app_handle();
            if let Some(window) = app.get_webview_window("main") {
                let _ = window.show();
                let _ = window.set_focus();
            }
        }
    })
    .build(app)?;
```

## Reference

- [Tauri v2 System Tray Guide](https://v2.tauri.app/develop/system-tray/)
- [Tauri v2 Window Events](https://v2.tauri.app/develop/window-customization/)
