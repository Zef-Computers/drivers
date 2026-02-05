---
title: Optimize Cargo Release Profile for Small Binaries
impact: HIGH
impactDescription: Default release builds produce binaries 2-5x larger than necessary. Proper profile configuration can reduce binary size from ~50MB to ~10-15MB.
tags:
  - performance
  - binary-size
  - build
  - distribution
---

Cargo's default release profile prioritizes compilation speed over binary size. For desktop applications distributed to end users, binary size directly impacts download times and perceived quality. Without optimization, a Tauri app that should be 10-15MB ships at 40-50MB. The key settings are `strip` (removes debug symbols), `lto` (link-time optimization eliminates dead code across crate boundaries), `codegen-units` (fewer units enable better optimization), and `opt-level` (optimize for size instead of speed).

## Incorrect

Using the default release profile produces unnecessarily large binaries:

```toml
# src-tauri/Cargo.toml

[profile.release]
# Default Cargo release settings:
# - No stripping: debug symbols included (~10-20MB of symbols)
# - No LTO: dead code across crate boundaries is kept
# - codegen-units = 16: faster compilation but worse optimization
# - opt-level = 3: optimizes for speed, not size
#
# Result: 40-50MB binary for a typical Tauri app
```

## Correct

Configure the release profile for minimal binary size:

```toml
# src-tauri/Cargo.toml

[profile.release]
# Remove debug symbols from the final binary.
# Saves 10-20MB depending on dependency count.
strip = true

# Enable link-time optimization across all crates.
# Allows the linker to eliminate dead code that spans crate boundaries.
# Increases build time significantly but reduces binary size by 20-40%.
lto = true

# Compile the entire crate graph as a single codegen unit.
# Enables maximum optimization at the cost of longer compile times.
# Default is 16, which parallelizes compilation but limits optimization.
codegen-units = 1

# Optimize for binary size instead of execution speed.
# "s" optimizes for size; "z" optimizes even more aggressively for size.
# For most Tauri apps, "s" is the right choice -- "z" can sometimes
# produce larger binaries due to disabled loop vectorization.
opt-level = "s"

# Optional: enable panic = "abort" to remove unwinding machinery.
# Saves ~200KB but means panics terminate immediately with no backtrace.
# Only use this if you handle all errors via Result and never rely on
# catch_unwind or Drop impls during panics.
# panic = "abort"
```

For context, here is the typical impact of each setting on a mid-size Tauri app:

| Setting | Size Reduction | Build Time Impact |
|---------|---------------|-------------------|
| `strip = true` | -10 to -20MB | None |
| `lto = true` | -5 to -15MB | +60-120s |
| `codegen-units = 1` | -1 to -3MB | +30-60s |
| `opt-level = "s"` | -2 to -5MB | Negligible |

Keep the dev profile fast for iteration:

```toml
# src-tauri/Cargo.toml

[profile.dev]
# Dev builds should compile fast, not be small.
# Incremental compilation is on by default for dev.
opt-level = 0

# Optional: slightly optimize dependencies in dev mode.
# Your own code compiles at opt-level 0 (fast), but dependencies
# like serde, tokio, etc. get opt-level 2 (fewer runtime errors
# from overflow checks, faster execution during testing).
[profile.dev.package."*"]
opt-level = 2
```

## Reference

- [Tauri v2 Binary Size Guide](https://v2.tauri.app/develop/debug/binary-size/)
- [Cargo Profiles Reference](https://doc.rust-lang.org/cargo/reference/profiles.html)
