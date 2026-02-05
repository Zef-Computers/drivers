---
title: Rule Title Here
impact: MEDIUM
impactDescription: Optional one-line description of why the impact level was chosen
tags: tag1, tag2, tag3
---

## Rule Title Here

**Impact: MEDIUM (optional impact description)**

Brief explanation of why this rule matters and what problem it prevents. Keep this to 1-3 sentences. Focus on the consequence of getting it wrong.

**Incorrect (description of what's wrong):**

```rust
// Rust backend - bad pattern
#[tauri::command]
fn bad_example() -> String {
    // Problematic code with explanation
    "example".to_string()
}
```

```typescript
// TypeScript frontend - bad pattern
import { invoke } from "@tauri-apps/api/core";

// Problematic code with explanation
const result = await invoke("bad_example");
```

**Correct (description of the fix):**

```rust
// Rust backend - correct pattern
#[tauri::command]
fn good_example() -> Result<String, String> {
    // Correct code with explanation
    Ok("example".to_string())
}
```

```typescript
// TypeScript frontend - correct pattern
import { invoke } from "@tauri-apps/api/core";

// Correct code with explanation
try {
  const result = await invoke<string>("good_example");
} catch (error) {
  console.error("Command failed:", error);
}
```

**Why this matters:**

- Concrete consequence 1 if the rule is violated
- Concrete consequence 2 if the rule is violated

Reference: [Tauri v2 Documentation - Relevant Section](https://v2.tauri.app/develop/)

---

<!-- INSTRUCTIONS FOR RULE AUTHORS

File naming convention:
  {section-prefix}{NNN}-{kebab-case-name}.md
  Examples:
    ipc-001-use-result-return-type.md
    state-001-use-mutex-for-shared-state.md
    error-001-implement-serializable-errors.md
    security-001-scope-capabilities-per-window.md
    window-001-configure-drag-regions.md
    plugin-001-declare-capabilities.md
    perf-001-batch-ipc-calls.md
    dist-001-configure-bundle-identifier.md

Impact levels:
  CRITICAL - Causes crashes, data loss, or security vulnerabilities
  HIGH     - Causes bugs that are hard to diagnose or affect many users
  MEDIUM   - Causes suboptimal behavior or developer experience issues
  LOW      - Style preferences or minor optimizations

Tags (use from this list, add new ones sparingly):
  commands, invoke, ipc, serialization, async, state, mutex, rwlock,
  error-handling, result, security, capabilities, csp, permissions,
  window, webview, multi-window, drag-region, plugin, fs, shell,
  dialog, notification, performance, binary-size, startup, build,
  distribution, signing, updater, bundle, macos, windows, linux

Code block languages used in Tauri rules:
  rust       - Rust backend code (src-tauri/src/)
  typescript - Frontend TypeScript code (src/)
  json       - tauri.conf.json, capability files, package.json
  toml       - Cargo.toml configuration

Each rule file should contain exactly ONE rule. If a rule has sub-points,
they should all support the single main assertion of the rule.

When both Rust and TypeScript are relevant, show BOTH sides of the IPC
boundary to give a complete picture of the pattern.
-->
