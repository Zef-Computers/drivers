# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Commands & IPC (ipc-)

**Impact:** CRITICAL

**Description:** Tauri commands are the primary bridge between the Rust backend and the frontend. Incorrect IPC patterns lead to runtime panics, serialization failures, silent data loss, and security vulnerabilities. Every user-facing feature depends on commands working correctly, making this the highest-leverage area to get right.

---

## 2. State Management (state-)

**Impact:** CRITICAL

**Description:** Tauri's managed state is shared across all commands and windows via `tauri::State<T>`. Misusing interior mutability, holding locks across `.await` points, or exposing raw state without synchronization causes deadlocks, data races, and undefined behavior. Correct state patterns are foundational to a stable multi-window application.

---

## 3. Error Handling (error-)

**Impact:** HIGH

**Description:** Tauri commands must return `Result<T, E>` where `E` implements `serde::Serialize` to propagate errors to the frontend. Using `.unwrap()`, panicking in commands, or returning opaque error strings makes debugging impossible and crashes the application. Structured, serializable errors enable graceful degradation and actionable frontend error UI.

---

## 4. Security (security-)

**Impact:** HIGH

**Description:** Tauri v2 uses a capability-based permission system that controls which IPC commands and plugin APIs the frontend can access. Overly permissive capabilities, disabled CSP, or missing scope restrictions expose the application to remote code execution and filesystem traversal attacks. Security configuration is enforced at build time and must be intentional.

---

## 5. Window Management (window-)

**Impact:** MEDIUM

**Description:** Tauri supports creating, customizing, and communicating between multiple windows. Incorrect window configuration causes invisible windows, broken drag regions, memory leaks from undestroyed windows, and cross-window communication failures. Proper window management is essential for desktop-quality UX including splash screens, settings panels, and multi-window workflows.

---

## 6. Plugin Usage (plugin-)

**Impact:** MEDIUM

**Description:** Tauri v2 plugins provide access to native APIs (filesystem, shell, dialog, notification, etc.) through a unified Rust + JavaScript interface. Using plugins incorrectly -- missing capability declarations, wrong initialization order, or mixing v1 and v2 APIs -- results in silent permission denials and runtime errors that are difficult to diagnose.

---

## 7. Performance (perf-)

**Impact:** MEDIUM

**Description:** Tauri applications ship a native binary with a webview. Unbounded IPC payloads, synchronous command flooding, unnecessary Rust dependencies, and unoptimized builds inflate binary size, increase startup time, and degrade UI responsiveness. Targeted optimizations in IPC batching, async patterns, and build configuration yield significant gains.

---

## 8. Distribution (dist-)

**Impact:** LOW-MEDIUM

**Description:** Building, code-signing, and updating Tauri applications requires platform-specific configuration for macOS, Windows, and Linux. Incorrect bundle identifiers, missing signing certificates, broken updater endpoints, or misconfigured installers prevent users from installing or updating the application. Getting distribution right is essential for shipping to real users.
