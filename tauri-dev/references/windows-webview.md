# Tauri v2 Windows, WebView, and UI Reference

## Table of Contents

1. [Window Configuration](#1-window-configuration)
2. [Custom Title Bars](#2-custom-title-bars)
3. [Window Effects and Vibrancy](#3-window-effects-and-vibrancy)
4. [Multi-Window Patterns](#4-multi-window-patterns)
5. [System Tray](#5-system-tray)
6. [Menus](#6-menus)
7. [Splash Screen](#7-splash-screen)
8. [Window State Plugin](#8-window-state-plugin)
9. [JavaScript Window and WebviewWindow API](#9-javascript-window-and-webviewwindow-api)
10. [Rust WebviewWindowBuilder Reference](#10-rust-webviewwindowbuilder-reference)
11. [WebView Engine Versions](#11-webview-engine-versions)

---

## 1. Window Configuration

Windows are defined in `tauri.conf.json` under `app.windows`. Each requires a unique `label`.

```json
{
  "app": {
    "windows": [{
      "label": "main", "title": "My App",
      "width": 1024, "height": 768, "minWidth": 400, "minHeight": 300,
      "center": true, "decorations": true, "resizable": true, "visible": true, "theme": "Dark"
    }]
  }
}
```

### Property Reference

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `label` | `String` | `"main"` | Unique identifier (alphanumeric) |
| `create` | `bool` | `true` | Create at startup |
| `url` | `WebviewUrl` | `"index.html"` | Webview URL |
| `title` | `String` | `"Tauri"` | Title bar text |
| `width` / `height` | `f64` | `800` / `600` | Dimensions (logical px) |
| `minWidth` / `minHeight` | `Option<f64>` | `null` | Min size constraints |
| `maxWidth` / `maxHeight` | `Option<f64>` | `null` | Max size constraints |
| `x` / `y` | `Option<f64>` | `null` | Position (logical px) |
| `center` | `bool` | `false` | Center on screen |
| `resizable` | `bool` | `true` | Allow resizing |
| `maximizable` / `minimizable` / `closable` | `bool` | `true` | Button controls |
| `fullscreen` | `bool` | `false` | Start fullscreen |
| `maximized` | `bool` | `false` | Start maximized |
| `visible` | `bool` | `true` | Initial visibility |
| `focus` / `focusable` | `bool` | `true` | Focus behavior |
| `decorations` | `bool` | `true` | Native title bar and borders |
| `transparent` | `bool` | `false` | Enable transparency (required for effects) |
| `always_on_top` / `always_on_bottom` | `bool` | `false` | Z-order |
| `visible_on_all_workspaces` | `bool` | `false` | All virtual desktops |
| `content_protected` | `bool` | `false` | Prevent screen capture |
| `skip_taskbar` | `bool` | `false` | Hide from taskbar |
| `shadow` | `bool` | `true` | Window shadow |
| `theme` | `Option<Theme>` | `null` | `"Light"`, `"Dark"`, or null (system) |
| `title_bar_style` | `TitleBarStyle` | `"Visible"` | macOS: `Visible`, `Transparent`, `Overlay` |
| `traffic_light_position` | `Option<LogicalPosition>` | `null` | macOS controls position |
| `hidden_title` | `bool` | `false` | Hide title text (macOS) |
| `accept_first_mouse` | `bool` | `false` | Click-through inactive (macOS) |
| `window_classname` | `Option<String>` | `null` | Window class (Windows) |
| `additional_browser_args` | `Option<String>` | `null` | Browser args (Windows) |
| `window_effects` | `Option<WindowEffectsConfig>` | `null` | Visual effects |
| `incognito` | `bool` | `false` | Private browsing |
| `parent` | `Option<String>` | `null` | Parent window label |
| `proxy_url` | `Option<Url>` | `null` | Proxy URL |
| `zoom_hotkeys_enabled` | `bool` | `false` | Ctrl/Cmd zoom |
| `devtools` | `Option<bool>` | `null` | Dev tools |
| `background_color` | `Option<Color>` | `null` | Background RGBA |
| `background_throttling` | `Option` | `null` | `Disabled`, `Throttle`, `Suspend` |
| `user_agent` | `Option<String>` | `null` | Custom user agent |
| `drag_drop_enabled` | `bool` | `true` | Native drag/drop |

**TitleBarStyle:** `Visible` (default) | `Transparent` (content extends behind) | `Overlay` (transparent overlay)

---

## 2. Custom Title Bars

### Config and Capabilities

Set `"decorations": false` in window config. Add permissions to `src-tauri/capabilities/default.json`:

```json
{
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": ["core:window:default", "core:window:allow-start-dragging"]
}
```

Other permissions: `core:window:allow-close`, `core:window:allow-minimize`, `core:window:allow-toggle-maximize`.

### HTML Structure

```html
<div class="titlebar">
  <div data-tauri-drag-region></div>
  <div class="controls">
    <button id="titlebar-minimize">-</button>
    <button id="titlebar-maximize">[]</button>
    <button id="titlebar-close">x</button>
  </div>
</div>
```

`data-tauri-drag-region` applies only to the element itself (not children). For Windows touch/pen: `*[data-tauri-drag-region] { app-region: drag; }`

### JS Handlers

```javascript
import { getCurrentWindow } from '@tauri-apps/api/window';
const appWindow = getCurrentWindow();

document.getElementById('titlebar-minimize')?.addEventListener('click', () => appWindow.minimize());
document.getElementById('titlebar-maximize')?.addEventListener('click', () => appWindow.toggleMaximize());
document.getElementById('titlebar-close')?.addEventListener('click', () => appWindow.close());
```

### Manual Drag Alternative

```javascript
document.getElementById('titlebar')?.addEventListener('mousedown', (e) => {
  if (e.buttons === 1) {
    e.detail === 2 ? appWindow.toggleMaximize() : appWindow.startDragging();
  }
});
```

### macOS Transparent Titlebar with Background Color

Requires `cocoa = "0.26"` in platform-specific Cargo.toml dependencies:

```rust
use tauri::{TitleBarStyle, WebviewUrl, WebviewWindowBuilder};

let win_builder = WebviewWindowBuilder::new(app, "main", WebviewUrl::default())
    .title("My App").inner_size(800.0, 600.0);

#[cfg(target_os = "macos")]
let win_builder = win_builder.title_bar_style(TitleBarStyle::Transparent);
let window = win_builder.build().unwrap();

#[cfg(target_os = "macos")]
{
    use cocoa::appkit::{NSColor, NSWindow};
    use cocoa::base::{id, nil};
    let ns_window = window.ns_window().unwrap() as id;
    unsafe {
        let bg_color = NSColor::colorWithRed_green_blue_alpha_(nil, 50.0/255.0, 158.0/255.0, 163.5/255.0, 1.0);
        ns_window.setBackgroundColor_(bg_color);
    }
}
```

---

## 3. Window Effects and Vibrancy

Requires `transparent: true`. Not supported on Linux.

### Config

```json
{
  "windowEffects": {
    "effects": ["mica"],
    "state": "followsWindowActiveState",
    "radius": 10.0,
    "color": [0, 0, 0, 128]
  }
}
```

Fields: `effects` (all platforms), `state` (macOS: `Active` | `Inactive` | `FollowsWindowActiveState`), `radius` (macOS), `color` (Windows, Blur/Acrylic on Win10 1903+).

### macOS Effects

`Titlebar` (10.10+), `Selection` (10.10+), `Menu` (10.11+), `Popover` (10.11+), `Sidebar` (10.11+), `HeaderView` (10.14+), `Sheet` (10.14+), `WindowBackground` (10.14+), `HudWindow` (10.14+), `FullScreenUI` (10.14+), `Tooltip` (10.14+), `ContentBackground` (10.14+), `UnderWindowBackground` (10.14+), `UnderPageBackground` (10.14+). Deprecated: `AppearanceBased`, `Light`, `Dark`, `MediumLight`, `UltraDark`.

### Windows Effects

`Mica` / `MicaDark` / `MicaLight` (Win11), `Tabbed` / `TabbedDark` / `TabbedLight` (Win11), `Blur` (Win7/10/11), `Acrylic` (Win10/11). Blur and Acrylic have performance issues.

### Rust EffectsBuilder

```rust
use tauri::window::{Effect, EffectState, EffectsBuilder};

let effects = EffectsBuilder::new()
    .effect(Effect::Sidebar)
    .state(EffectState::FollowsWindowActiveState)  // macOS
    .radius(10.0)                                    // macOS
    .build();

WebviewWindowBuilder::new(app, "main", WebviewUrl::default())
    .transparent(true).effects(effects).build()?;
```

### JavaScript Runtime

```javascript
await getCurrentWindow().setEffects({ effects: ['mica'], state: 'followsWindowActiveState' });
await getCurrentWindow().clearEffects();
```

---

## 4. Multi-Window Patterns

### Creating Windows (Rust)

```rust
let url = WebviewUrl::App("index.html".into());
WebviewWindowBuilder::new(app, "first", url.clone()).title("First").build()?;
WebviewWindowBuilder::new(app, "second", url).title("Second").build()?;
```

### Creating Windows (JavaScript)

```javascript
import { WebviewWindow } from '@tauri-apps/api/webviewWindow';

const webview = new WebviewWindow('settings', {
    url: '/settings', title: 'Settings', width: 600, height: 400, center: true,
});
webview.once('tauri://created', () => console.log('created'));
webview.once('tauri://error', (e) => console.error(e));
```

### Getting References and Communication

```javascript
const current = getCurrentWindow();
const settings = await WebviewWindow.getByLabel('settings');  // null if not found
const all = await Window.getAll();

// Communication
await current.emit('event', payload);                          // to all
await current.emitTo('settings', 'event', payload);           // to specific
const unlisten = await current.listen('event', (e) => console.log(e.payload));
```

Rust: `app.get_webview_window("main").unwrap()`

### Parent-Child Windows

```rust
let main = WebviewWindowBuilder::new(app, "main", WebviewUrl::default()).build()?;
let child = WebviewWindowBuilder::new(app, "child", WebviewUrl::App("/child".into()))
    .parent(&main)?.build()?;
```

Child windows follow parent z-order, minimization, and destruction.

### Per-Window Capabilities

```json
{
    "identifier": "fs-read-home",
    "local": true,
    "windows": ["first"],
    "permissions": ["fs:allow-home-read"],
    "platforms": ["linux", "windows"]
}
```

---

## 5. System Tray

Enable `tray-icon` feature: `tauri = { version = "2.0.0", features = ["tray-icon"] }`

### Rust

```rust
use tauri::tray::{MouseButton, MouseButtonState, TrayIconBuilder, TrayIconEvent};
use tauri::menu::{Menu, MenuItem};

let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;
let show = MenuItem::with_id(app, "show", "Show", true, None::<&str>)?;
let menu = Menu::with_items(app, &[&show, &quit])?;

TrayIconBuilder::new()
    .icon(app.default_window_icon().unwrap().clone())
    .menu(&menu)
    .menu_on_left_click(true)
    .on_menu_event(|app, event| match event.id.as_ref() {
        "quit" => app.exit(0),
        "show" => {
            if let Some(w) = app.get_webview_window("main") {
                let _ = w.show(); let _ = w.set_focus();
            }
        }
        _ => {}
    })
    .on_tray_icon_event(|tray, event| {
        if let TrayIconEvent::Click { button: MouseButton::Left, button_state: MouseButtonState::Up, .. } = event {
            if let Some(w) = tray.app_handle().get_webview_window("main") {
                let _ = w.show(); let _ = w.set_focus();
            }
        }
    })
    .build(app)?;
```

### JavaScript

```javascript
import { TrayIcon } from '@tauri-apps/api/tray';
import { Menu } from '@tauri-apps/api/menu';

const menu = await Menu.new({ items: [{ id: 'quit', text: 'Quit', action: () => {} }] });
const tray = await TrayIcon.new({ icon: await defaultWindowIcon(), menu, menuOnLeftClick: true });
```

Tray events: `Click`, `DoubleClick`, `Enter`, `Move`, `Leave`. Linux does not support tray events but shows context menus on right-click.

### Hide to Tray on Close

```rust
.on_window_event(|window, event| {
    if let tauri::WindowEvent::CloseRequested { api, .. } = event {
        api.prevent_close();
        let _ = window.hide();
    }
})
```

---

## 6. Menus

### Menu Item Types

| Type | Description |
|------|-------------|
| `MenuItem` | Text item with `id`, `text`, `enabled`, `accelerator` |
| `CheckMenuItem` | Toggle with `checked` state |
| `IconMenuItem` | Item with `icon` |
| `PredefinedMenuItem` | OS items: `Copy`, `Cut`, `Paste`, `Undo`, `Redo`, `SelectAll`, `Separator` |
| `Submenu` | Nested container |

### Rust

```rust
use tauri::menu::{MenuBuilder, SubmenuBuilder, CheckMenuItemBuilder};

let file = SubmenuBuilder::new(app, "File").text("open", "Open").text("quit", "Quit").build()?;
let menu = MenuBuilder::new(app).items(&[&file]).copy().paste().build()?;
app.set_menu(menu)?;

app.on_menu_event(move |_app, event| match event.id().0.as_str() {
    "open" => println!("open"),
    _ => {}
});
```

### JavaScript

```javascript
import { Menu, MenuItem, Submenu } from '@tauri-apps/api/menu';

const fileSubmenu = await Submenu.new({
    text: 'File',
    items: [
        await MenuItem.new({ id: 'new', text: 'New', action: () => console.log('New') }),
    ]
});
const menu = await Menu.new({ items: [fileSubmenu] });
await menu.setAsAppMenu();
```

### Accelerators

Strings like `"Ctrl+S"`, `"Ctrl+Shift+S"`. Set at runtime: `item.set_accelerator(Some("Ctrl+L"))?;`

**macOS:** All items must be in submenus (top-level items ignored). First submenu goes under About menu. Submenu icons require Tauri 2.8.0+ and `image-png` feature.

---

## 7. Splash Screen

Two-window pattern: visible `splashscreen`, hidden `main`. Both frontend and backend signal completion.

```json
{ "app": { "windows": [
  { "label": "main", "visible": false },
  { "label": "splashscreen", "url": "/splashscreen" }
]}}
```

```rust
use std::sync::Mutex;
use tauri::{AppHandle, Manager, State};

struct SetupState { frontend_task: bool, backend_task: bool }

#[tauri::command]
async fn set_complete(app: AppHandle, state: State<'_, Mutex<SetupState>>, task: String) -> Result<(), ()> {
    let mut s = state.lock().unwrap();
    match task.as_str() {
        "frontend" => s.frontend_task = true,
        "backend" => s.backend_task = true,
        _ => panic!("invalid task"),
    }
    if s.backend_task && s.frontend_task {
        app.get_webview_window("splashscreen").unwrap().close().unwrap();
        app.get_webview_window("main").unwrap().show().unwrap();
    }
    Ok(())
}
```

Frontend calls `invoke('set_complete', { task: 'frontend' })`. Never use `std::thread::sleep` in async -- use `tokio::time::sleep`.

---

## 8. Window State Plugin

Saves/restores window position and size. Desktop only.

```bash
bun tauri add window-state
```

```rust
#[cfg(desktop)]
app.handle().plugin(tauri_plugin_window_state::Builder::default().build());
```

Set `"visible": false` in config to prevent flash during restore. Add `"window-state:default"` to capabilities.

```javascript
import { saveWindowState, restoreStateCurrent, StateFlags } from '@tauri-apps/plugin-window-state';
await saveWindowState(StateFlags.ALL);
await restoreStateCurrent(StateFlags.ALL);
```

---

## 9. JavaScript Window and WebviewWindow API

```javascript
import { Window, getCurrentWindow } from '@tauri-apps/api/window';
import { WebviewWindow, getCurrentWebviewWindow } from '@tauri-apps/api/webviewWindow';
```

`WebviewWindow` inherits all `Window` methods plus webview-specific ones.

### Static Methods

`Window.getAll()`, `Window.getByLabel(label)`, `Window.getFocusedWindow()`, `getCurrentWindow()`, `WebviewWindow.getByLabel(label)`, `getCurrentWebviewWindow()`, `getAllWebviewWindows()`

### State Queries (all return `Promise<boolean>`)

`isVisible()`, `isFocused()`, `isMaximized()`, `isMinimized()`, `isFullscreen()`, `isResizable()`, `isClosable()`, `isMaximizable()`, `isMinimizable()`, `isAlwaysOnTop()`, `isEnabled()`, `isDecorated()`

### Position/Size

`setPosition(x,y)`, `getPosition()`, `innerPosition()`, `outerPosition()`, `setSize(w,h)`, `getSize()`, `innerSize()`, `outerSize()`, `center()`, `setSizeConstraints()`, `scaleFactor()`

### State

`show()`, `hide()`, `maximize()`, `minimize()`, `unmaximize()`, `unminimize()`, `toggleMaximize()`, `setFullscreen()`, `close()`, `destroy()`, `setFocus()`

### Styling

`setTitle()`, `setIcon()`, `setBackgroundColor()`, `setDecorations()`, `setEffects()`, `clearEffects()`, `setTitleBarStyle()`, `setTheme()`, `setContentProtected()`

### Cursor

`setCursorIcon()`, `setCursorPosition()`, `setCursorVisible()`, `setCursorGrab()`, `setIgnoreCursorEvents()`

### Events

`onCloseRequested()`, `onFocusChanged()`, `onResized()`, `onMoved()`, `onScaleChanged()`, `onThemeChanged()`, `onDragDropEvent()`

### WebviewWindow-Only Methods

`clearAllBrowsingData()`, `setAutoResize(flag)`, `setZoom(scale)`, `reparent(window)`

### Monitors

```javascript
import { currentMonitor, primaryMonitor, availableMonitors, cursorPosition } from '@tauri-apps/api/window';
```

### Settings Window Pattern

```javascript
async function openSettings() {
    const existing = await WebviewWindow.getByLabel('settings');
    if (existing) { await existing.setFocus(); return; }

    const settings = new WebviewWindow('settings', {
        url: '/settings', title: 'Settings', width: 600, height: 400, center: true, resizable: false,
    });
    settings.once('tauri://error', (e) => console.error('Failed:', e));
}
```

---

## 10. Rust WebviewWindowBuilder Reference

```rust
WebviewWindowBuilder::new(app, "label", WebviewUrl::default())   // from scratch
WebviewWindowBuilder::from_config(app, &window_config)?          // from config
```

**Warning:** `new()` can deadlock on Windows in synchronous command handlers. Use async commands.

### Positioning/Sizing

`center()`, `position(f64, f64)`, `inner_size(f64, f64)`, `min_inner_size(f64, f64)`, `max_inner_size(f64, f64)`, `inner_size_constraints(WindowSizeConstraints)`, `prevent_overflow()`, `prevent_overflow_with_margin(i32)`

### Appearance

`title(&str)`, `visible(bool)`, `maximized(bool)`, `fullscreen(bool)`, `decorations(bool)`, `theme(Option<Theme>)`, `transparent(bool)`, `shadow(bool)`, `effects(WindowEffectsConfig)`, `background_color(Color)`, `content_protected(bool)`

### Controls

`resizable(bool)`, `closable(bool)`, `minimizable(bool)`, `maximizable(bool)`, `focusable(bool)`, `focused(bool)`

### Layering

`always_on_top(bool)`, `always_on_bottom(bool)`, `visible_on_all_workspaces(bool)`, `skip_taskbar(bool)`

### Parenting

`parent(&WebviewWindow)`, `transient_for(&WebviewWindow)` (Linux/BSD)

### Platform-Specific

`icon(Image)`, `window_classname(&str)` (Windows), `accept_first_mouse(bool)` (macOS), `title_bar_style(TitleBarStyle)` (macOS)

### Webview Event Handlers

`on_web_resource_request(f)` (intercept HTTP), `on_navigation(f)` (return false to cancel), `on_new_window(f)` (window.open), `on_document_title_changed(f)`, `on_download(f)` (false prevents), `on_page_load(f)`, `menu(Menu)`, `on_menu_event(f)`

### Scripts/Content

`initialization_script(&str)` (JS before HTML, main frame), `initialization_script_for_all_frames(&str)`, `user_agent(&str)`, `disable_javascript()`

### Security/Features

`additional_browser_args(&str)` (Windows), `enable_clipboard_access()` (Linux/Windows), `incognito(bool)`, `disable_drag_drop_handler()` (HTML5 drag-drop on Windows)

### Data/Storage

`data_directory(PathBuf)`, `data_store_identifier([u8;16])` (macOS 14+), `use_https_scheme(bool)` (Win/Android)

### Behavior

`auto_resize()`, `devtools(bool)`, `zoom_hotkeys_enabled(bool)`, `background_throttling(BackgroundThrottlingPolicy)`, `scroll_bar_style(ScrollBarStyle)`, `browser_extensions_enabled(bool)`, `extensions_path(PathBuf)`, `proxy_url(Url)`

---

## 11. WebView Engine Versions

| Platform | Engine | Notes |
|----------|--------|-------|
| **Windows** | WebView2 (Chromium) | Auto-updates. Pre-installed Win11. Tauri installer handles Win7+. |
| **macOS** | WKWebView (WebKit) | Updated via OS. Since 10.10. |
| **iOS** | WKWebView (WebKit) | Same as macOS |
| **Linux** | webkit2gtk (WebKit) | Varies by distro |

### macOS Safari Equivalents

Sonoma 14.0 = Safari 17.0, Ventura 13.4.1 = Safari 16.5.1, Monterey 12.6 = Safari 15.6+, Big Sur 11.6+ = Safari 14.x, Catalina 10.15.7 = Safari 13.1.3

### Linux webkit2gtk

Debian 11/Ubuntu 22.04 (2.36) = Safari 16.0, Debian 10/Ubuntu 20.04 (2.34) = Safari 15.4, Ubuntu 18.04 (2.20) = Safari 12.0

Check macOS version: `awk '/CFBundleVersion/{getline;gsub(/<[^>]*>/,"");print}' /System/Library/Frameworks/WebKit.framework/Resources/Info.plist`
