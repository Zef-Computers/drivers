# Tauri v2 Development

**Version 1.0.0**
Tauri Community
February 2026

> **Note:**
> This document is for AI coding agents. It provides a structured overview of Tauri v2 development rules and best practices. Each rule is summarized here with a brief description; full rules with code examples are located in the `rules/` directory. Deep reference documentation for each topic area is in the `references/` directory.

---

## Abstract

Comprehensive development skill covering Tauri v2 desktop and mobile app development with ~25 rules across 8 categories plus 9 reference guides covering commands/IPC, plugins, security, windows, mobile, distribution, config, testing, and performance.

Tauri v2 builds small, fast desktop and mobile applications with Rust backends and web frontends. The frontend renders in an OS-native webview (no bundled browser runtime), producing binaries of 2.5-6 MB. The architecture consists of a Rust core process with full OS access, a webview process for the UI, async IPC for communication, and a deny-by-default capability-based security model.

---

## Table of Contents

1. [Commands & IPC](#1-commands--ipc)
   - 1.1 [Use Async Commands with Owned Types](#11-use-async-commands-with-owned-types)
   - 1.2 [Handle invoke() Rejections on Frontend](#12-handle-invoke-rejections-on-frontend)
   - 1.3 [Batch IPC Calls to Reduce Round-Trips](#13-batch-ipc-calls-to-reduce-round-trips)
   - 1.4 [Return Binary Data with ipc::Response](#14-return-binary-data-with-ipcresponse)
   - 1.5 [Use Channels for Streaming Data](#15-use-channels-for-streaming-data)
2. [State Management](#2-state-management)
   - 2.1 [Wrap Mutable State in Mutex, Not Arc](#21-wrap-mutable-state-in-mutex-not-arc)
   - 2.2 [Minimize Lock Scope in Commands](#22-minimize-lock-scope-in-commands)
   - 2.3 [Use RwLock for Read-Heavy State](#23-use-rwlock-for-read-heavy-state)
3. [Error Handling](#3-error-handling)
   - 3.1 [Use Typed Errors with thiserror](#31-use-typed-errors-with-thiserror)
   - 3.2 [Surface Structured Errors to Frontend](#32-surface-structured-errors-to-frontend)
4. [Security](#4-security)
   - 4.1 [Enforce Deny-by-Default Capabilities](#41-enforce-deny-by-default-capabilities)
   - 4.2 [Scope Filesystem Access per Window](#42-scope-filesystem-access-per-window)
   - 4.3 [Use Platform-Specific Capabilities](#43-use-platform-specific-capabilities)
   - 4.4 [Configure Content Security Policy](#44-configure-content-security-policy)
5. [Window Management](#5-window-management)
   - 5.1 [Create Windows Asynchronously](#51-create-windows-asynchronously)
   - 5.2 [Implement Custom Title Bars Correctly](#52-implement-custom-title-bars-correctly)
   - 5.3 [Hide to System Tray Instead of Closing](#53-hide-to-system-tray-instead-of-closing)
6. [Plugin Usage](#6-plugin-usage)
   - 6.1 [Follow the Four-Step Plugin Install](#61-follow-the-four-step-plugin-install)
   - 6.2 [Declare Clipboard Permissions Explicitly](#62-declare-clipboard-permissions-explicitly)
   - 6.3 [Add Execute Permission for SQL Writes](#63-add-execute-permission-for-sql-writes)
7. [Performance](#7-performance)
   - 7.1 [Configure Release Profile for Size and Speed](#71-configure-release-profile-for-size-and-speed)
   - 7.2 [Separate Target Directories for Dev Build Speed](#72-separate-target-directories-for-dev-build-speed)
   - 7.3 [Remove Unused Commands in Production](#73-remove-unused-commands-in-production)
8. [Distribution](#8-distribution)
   - 8.1 [Configure Code Signing for All Platforms](#81-configure-code-signing-for-all-platforms)

---

## 1. Commands & IPC

**Impact: CRITICAL**

Tauri commands are the primary bridge between the Rust backend and the frontend. Incorrect IPC patterns lead to runtime panics, serialization failures, silent data loss, and security vulnerabilities. Every user-facing feature depends on commands working correctly, making this the highest-leverage area to get right.

### 1.1 Use Async Commands with Owned Types

Async commands are desugared into `Future`s that must be `'static`, so all parameters must be owned types (`String` instead of `&str`, `Vec<T>` instead of `&[T]`). Using borrowed types in async commands causes compile errors that are confusing without this context.

Full rule with code examples: `rules/ipc-async-commands.md`

### 1.2 Handle invoke() Rejections on Frontend

`invoke()` returns a Promise that rejects when the Rust command returns `Err`. Unhandled rejections cause silent failures, lost error context, and unhandled-promise-rejection warnings that crash in strict mode. Always wrap `invoke()` in try/catch or chain `.catch()`.

Full rule with code examples: `rules/ipc-invoke-error-handling.md`

### 1.3 Batch IPC Calls to Reduce Round-Trips

Each `invoke()` is a full IPC round-trip with JSON serialization overhead. Sequential calls for related data add 50-200ms of latency, especially on Windows. Create single commands that return composite data instead of issuing multiple separate calls.

Full rule with code examples: `rules/ipc-batch-operations.md`

### 1.4 Return Binary Data with ipc::Response

Large binary payloads (images, files, buffers) should use `tauri::ipc::Response` to avoid base64-encoding overhead from JSON serialization. This returns raw bytes directly through the IPC bridge, significantly reducing memory usage and transfer time for payloads over a few KB.

Full rule with code examples: `rules/ipc-binary-response.md`

### 1.5 Use Channels for Streaming Data

For long-running operations that produce incremental results (progress bars, log tailing, file scanning), use `tauri::ipc::Channel<T>` instead of repeated `invoke()` calls or events. Channels provide a typed, backpressure-aware streaming mechanism purpose-built for command-scoped data flows.

Full rule with code examples: `rules/ipc-channels-streaming.md`

---

## 2. State Management

**Impact: CRITICAL**

Tauri's managed state is shared across all commands and windows via `tauri::State<T>`. Misusing interior mutability, holding locks across `.await` points, or exposing raw state without synchronization causes deadlocks, data races, and undefined behavior. Correct state patterns are foundational to a stable multi-window application.

### 2.1 Wrap Mutable State in Mutex, Not Arc

`tauri::State<T>` already provides shared ownership (similar to `Arc`). Wrapping state in `Arc<Mutex<T>>` adds unnecessary indirection. Use `Mutex<T>` directly inside your state struct, and access it through the `tauri::State` extractor.

Full rule with code examples: `rules/state-mutex-not-arc.md`

### 2.2 Minimize Lock Scope in Commands

Holding a `Mutex` or `RwLock` guard across `.await` points causes deadlocks because the lock is held while the async runtime polls other futures that may also need the lock. Extract data from the lock in a synchronous block, then use the extracted data in async operations.

Full rule with code examples: `rules/state-lock-scope.md`

### 2.3 Use RwLock for Read-Heavy State

When state is read frequently but written rarely (configuration, cached data, user preferences), use `RwLock<T>` instead of `Mutex<T>`. This allows multiple concurrent readers while still providing exclusive write access, improving throughput in read-heavy command patterns.

Full rule with code examples: `rules/state-rwlock-reads.md`

---

## 3. Error Handling

**Impact: HIGH**

Tauri commands must return `Result<T, E>` where `E` implements `serde::Serialize` to propagate errors to the frontend. Using `.unwrap()`, panicking in commands, or returning opaque error strings makes debugging impossible and crashes the application. Structured, serializable errors enable graceful degradation and actionable frontend error UI.

### 3.1 Use Typed Errors with thiserror

Returning `Result<T, String>` discards error categorization and makes frontend error handling brittle. Define custom error enums with `thiserror::Error` for ergonomic Rust handling, and implement `serde::Serialize` manually (not derived) to control the JSON shape crossing the IPC boundary.

Full rule with code examples: `rules/error-typed-errors.md`

### 3.2 Surface Structured Errors to Frontend

The frontend needs to distinguish error kinds (not-found vs. permission-denied vs. network-error) to show appropriate UI. Return errors as structured JSON with a `kind` field and a human-readable `message`, enabling the TypeScript layer to pattern-match on error types.

Full rule with code examples: `rules/error-frontend-handling.md`

---

## 4. Security

**Impact: HIGH**

Tauri v2 uses a capability-based permission system that controls which IPC commands and plugin APIs the frontend can access. Overly permissive capabilities, disabled CSP, or missing scope restrictions expose the application to remote code execution and filesystem traversal attacks. Security configuration is enforced at build time and must be intentional.

### 4.1 Enforce Deny-by-Default Capabilities

Tauri v2 denies all IPC access by default. Every command and plugin API must be explicitly permitted in capability files (`src-tauri/capabilities/*.json`). Start with minimal permissions and add only what each window needs, rather than granting broad access and trying to restrict later.

Full rule with code examples: `rules/security-deny-by-default.md`

### 4.2 Scope Filesystem Access per Window

Filesystem plugin permissions should include scope restrictions that limit which directories each window can access. Without scopes, granting `fs:allow-read-text-file` permits reading any file on the system. Use `$APPDATA`, `$DOCUMENT`, and other Tauri path variables to constrain access.

Full rule with code examples: `rules/security-scope-filesystem.md`

### 4.3 Use Platform-Specific Capabilities

Some permissions are only needed on specific platforms (e.g., window decorations on macOS, shell execution on Linux). Use the `platforms` field in capability files to restrict permissions to the operating systems where they apply, reducing the attack surface on other platforms.

Full rule with code examples: `rules/security-platform-capabilities.md`

### 4.4 Configure Content Security Policy

The CSP controls which scripts, styles, and connections the webview is allowed to load. A missing or overly permissive CSP enables cross-site scripting and unauthorized network access. Configure CSP in `tauri.conf.json` to allow only trusted sources, and use nonces for inline scripts.

Full rule with code examples: `rules/security-csp-config.md`

---

## 5. Window Management

**Impact: MEDIUM**

Tauri supports creating, customizing, and communicating between multiple windows. Incorrect window configuration causes invisible windows, broken drag regions, memory leaks from undestroyed windows, and cross-window communication failures. Proper window management is essential for desktop-quality UX including splash screens, settings panels, and multi-window workflows.

### 5.1 Create Windows Asynchronously

On Windows, creating a new window synchronously from within a Tauri command causes a deadlock because the command runs on the main thread and window creation also requires the main thread. Always use async window creation with `WebviewWindowBuilder` and `.build()`, or dispatch to the main thread explicitly.

Full rule with code examples: `rules/window-async-creation.md`

### 5.2 Implement Custom Title Bars Correctly

Custom title bars require setting `decorations: false` in the window config and implementing drag regions with the `data-tauri-drag-region` attribute on the frontend. Incorrect implementation breaks window dragging, double-click maximize, and right-click context menus on different platforms.

Full rule with code examples: `rules/window-custom-titlebar.md`

### 5.3 Hide to System Tray Instead of Closing

Desktop applications often need to minimize to the system tray rather than quitting when the window close button is clicked. Intercept the close event, hide the window, and manage visibility through the tray icon to prevent the application from terminating unexpectedly.

Full rule with code examples: `rules/window-hide-to-tray.md`

---

## 6. Plugin Usage

**Impact: MEDIUM**

Tauri v2 plugins provide access to native APIs (filesystem, shell, dialog, notification, etc.) through a unified Rust + JavaScript interface. Using plugins incorrectly -- missing capability declarations, wrong initialization order, or mixing v1 and v2 APIs -- results in silent permission denials and runtime errors that are difficult to diagnose.

### 6.1 Follow the Four-Step Plugin Install

Every Tauri plugin requires four steps: (1) add the Rust crate, (2) add the JS bindings package, (3) register the plugin in `lib.rs`, and (4) add permissions in capability files. Skipping any step causes silent failures where the plugin appears installed but API calls are denied or undefined.

Full rule with code examples: `rules/plugin-four-step-install.md`

### 6.2 Declare Clipboard Permissions Explicitly

Unlike most plugins that include basic operations in their `default` permission set, the clipboard plugin has no default permissions. You must explicitly add `clipboard-manager:allow-read-text` and `clipboard-manager:allow-write-text` to your capabilities, or clipboard operations will silently fail.

Full rule with code examples: `rules/plugin-clipboard-permissions.md`

### 6.3 Add Execute Permission for SQL Writes

The `sql:default` permission only grants `select` access. Any write operations (`INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`) require explicitly adding `sql:allow-execute` to your capabilities. This catches many developers who assume `default` includes full database access.

Full rule with code examples: `rules/plugin-sql-execute.md`

---

## 7. Performance

**Impact: MEDIUM**

Tauri applications ship a native binary with a webview. Unbounded IPC payloads, synchronous command flooding, unnecessary Rust dependencies, and unoptimized builds inflate binary size, increase startup time, and degrade UI responsiveness. Targeted optimizations in IPC batching, async patterns, and build configuration yield significant gains.

### 7.1 Configure Release Profile for Size and Speed

The default Rust release profile does not optimize for binary size. Add `strip = true`, `lto = true`, `codegen-units = 1`, `opt-level = "s"`, and `panic = "abort"` to `[profile.release]` in `Cargo.toml` to reduce binary size by 40-60% and improve runtime performance.

Full rule with code examples: `rules/perf-release-profile.md`

### 7.2 Separate Target Directories for Dev Build Speed

Running `rust-analyzer` and `cargo build` (via `tauri dev`) simultaneously causes frequent recompilation because they share the `target/` directory and invalidate each other's caches. Set `CARGO_TARGET_DIR=target/rust-analyzer` for the language server to eliminate this contention.

Full rule with code examples: `rules/perf-dev-build-speed.md`

### 7.3 Remove Unused Commands in Production

Tauri 2.4+ supports `removeUnusedCommands` in the bundle configuration, which strips IPC commands that are not referenced by any capability. This reduces binary size and attack surface by excluding dead code from the production build.

Full rule with code examples: `rules/perf-unused-commands.md`

---

## 8. Distribution

**Impact: LOW-MEDIUM**

Building, code-signing, and updating Tauri applications requires platform-specific configuration for macOS, Windows, and Linux. Incorrect bundle identifiers, missing signing certificates, broken updater endpoints, or misconfigured installers prevent users from installing or updating the application. Getting distribution right is essential for shipping to real users.

### 8.1 Configure Code Signing for All Platforms

macOS requires notarization with an Apple Developer ID, Windows requires Authenticode signing with an EV or standard certificate, and Linux packages should be signed with GPG. Without code signing, users see security warnings that prevent installation, and macOS Gatekeeper will block the application entirely.

Full rule with code examples: `rules/dist-code-signing.md`

---

## Reference Guides

The following reference documents provide deep documentation on each topic area. Load them as needed based on the development task at hand.

| Reference | File | Covers |
|-----------|------|--------|
| Getting Started | `references/getting-started.md` | Prerequisites, project creation, frontend integration, configuration files, development workflow, migration from v1 |
| Commands & IPC | `references/commands-ipc.md` | Command definition patterns, async commands, error handling, state management, events system, channels, raw requests, binary returns, serialization |
| Plugins | `references/plugins.md` | All ~35 official plugins with install/config/usage, deep dives on FS, HTTP, Shell, Dialog, Store, Notification, SQL, Deep Linking, Updater, Log, and creating custom plugins |
| Security | `references/security.md` | Permissions (TOML format), capabilities (JSON), CSP configuration, ACL system, isolation pattern, security checklist |
| Windows & WebView | `references/windows-webview.md` | WindowConfig properties, custom title bars, window effects/vibrancy, multi-window, splash screen, system tray, menus, WebView versions |
| Mobile | `references/mobile.md` | Android/iOS prerequisites, dev workflow, platform config, mobile-specific plugins, deep linking, Kotlin/Swift plugin development, code signing |
| Distribution | `references/distribution.md` | Build commands, bundle config, platform bundling, code signing, auto-updater, sidecar binaries, CI/CD, app store distribution |
| Config & Testing | `references/config-testing.md` | Full tauri.conf.json schema, Cargo.toml config, environment variables, debugging, testing (mockIPC, WebDriver), hot reload |
| Performance | `references/performance.md` | Binary size optimization, memory management, startup time, IPC performance, Rust backend optimization, frontend/WebView optimization, production build config |
