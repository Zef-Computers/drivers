---
title: Separate rust-analyzer Target Directory
impact: HIGH
impactDescription: rust-analyzer and cargo build share the same target directory by default, causing constant lock contention and full recompiles that add 30-60 seconds to every build cycle.
tags:
  - performance
  - build
  - startup
---

By default, `rust-analyzer` (used by VS Code, Zed, and other editors) and `cargo build` share the same `target/` directory. Every time rust-analyzer runs a check, it takes a file lock on the target directory and may invalidate build artifacts that `cargo build` needs. This forces a full recompile on the next `cargo build` or `tauri dev`, adding 30-60 seconds to each iteration cycle. The solution is to point rust-analyzer to a separate target directory so both processes can work independently without invalidating each other's caches.

## Incorrect

Letting rust-analyzer and cargo share the default target directory:

```json
// .vscode/settings.json

{
  // No rust-analyzer target dir override.
  // rust-analyzer uses the same target/ directory as cargo build.
  // Every analyzer check invalidates cargo's incremental cache,
  // causing full recompiles on the next `cargo build` or `tauri dev`.
  "rust-analyzer.check.command": "clippy"
}
```

```toml
# src-tauri/Cargo.toml

# Default dev profile -- no optimization for compile speed
[profile.dev]
```

## Correct

Configure rust-analyzer to use its own target directory:

```json
// .vscode/settings.json

{
  // Point rust-analyzer to a separate target directory.
  // This prevents lock contention and cache invalidation between
  // the analyzer and cargo build / tauri dev.
  "rust-analyzer.server.extraEnv": {
    "CARGO_TARGET_DIR": "target/rust-analyzer"
  },
  "rust-analyzer.check.command": "clippy"
}
```

For Zed editor, add to your settings:

```json
// ~/.config/zed/settings.json (or project .zed/settings.json)

{
  "lsp": {
    "rust-analyzer": {
      "initialization_options": {
        "server": {
          "extraEnv": {
            "CARGO_TARGET_DIR": "target/rust-analyzer"
          }
        }
      }
    }
  }
}
```

Combine with an optimized dev profile for faster iteration:

```toml
# src-tauri/Cargo.toml

[profile.dev]
# Disable incremental compilation if you have enough RAM.
# Counter-intuitively, this can be faster for Tauri apps because
# incremental compilation produces more codegen units that take
# longer to link. Test both settings for your project.
# incremental = false

[profile.dev.package."*"]
# Compile dependencies with optimizations in dev mode.
# Your own code stays at opt-level 0 for fast compilation,
# but dependencies (serde, tokio, sqlx, etc.) run much faster
# at opt-level 2. This especially helps with crypto and
# serialization-heavy workflows during development.
opt-level = 2
```

Add the analyzer target directory to `.gitignore`:

```gitignore
# .gitignore

# Rust build artifacts
target/

# If target/ is not already ignored, at minimum ignore the analyzer dir
target/rust-analyzer/
```

## Reference

- [rust-analyzer Manual -- Configuration](https://rust-analyzer.github.io/manual.html#configuration)
- [Cargo Environment Variables](https://doc.rust-lang.org/cargo/reference/environment-variables.html)
