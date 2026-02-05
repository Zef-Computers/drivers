---
title: Propagate Error Context to Frontend
impact: HIGH
impactDescription: Generic error messages make debugging impossible for users and developers. Structured errors enable the frontend to show actionable feedback and recover gracefully.
tags:
  - error-handling
  - typescript
  - ipc
  - frontend
---

When a Tauri command returns an error, the frontend receives it as a rejected promise. By default, the error is a plain string -- the `Display` output of the Rust error type. If the backend returns structured errors (with a `kind` and `message` field), the frontend can parse the error object, match on the kind, and display context-appropriate UI instead of a generic "Something went wrong" toast.

Always type your error responses on the frontend and handle specific error kinds explicitly.

## Incorrect

Catching all errors with a generic message:

```typescript
// src/lib/api/config.ts

import { invoke } from "@tauri-apps/api/core";

export async function loadConfig(path: string): Promise<Config> {
  try {
    return await invoke<Config>("read_config", { path });
  } catch (error) {
    // User sees "Something went wrong" for every failure --
    // file not found, permission denied, invalid JSON, etc.
    throw new Error("Something went wrong");
  }
}
```

```tsx
// src/components/ConfigLoader.tsx

function ConfigLoader({ path }: { path: string }) {
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    loadConfig(path).catch(() => {
      // No way to distinguish error types
      setError("Failed to load configuration");
    });
  }, [path]);

  return error ? <div className="text-red-500">{error}</div> : null;
}
```

## Correct

Define a typed error interface matching the backend's serialized shape, and handle each kind:

```typescript
// src/lib/api/errors.ts

export interface AppError {
  kind:
    | "not_found"
    | "permission_denied"
    | "invalid_config"
    | "io_error"
    | "json_error";
  message: string;
}

export function isAppError(value: unknown): value is AppError {
  return (
    typeof value === "object" &&
    value !== null &&
    "kind" in value &&
    "message" in value
  );
}
```

```typescript
// src/lib/api/config.ts

import { invoke } from "@tauri-apps/api/core";
import type { AppError } from "./errors";
import { isAppError } from "./errors";

export async function loadConfig(path: string): Promise<Config> {
  try {
    return await invoke<Config>("read_config", { path });
  } catch (error: unknown) {
    if (isAppError(error)) {
      throw error; // Preserve the structured error
    }
    // Unexpected error shape -- wrap it
    throw { kind: "io_error", message: String(error) } satisfies AppError;
  }
}
```

```tsx
// src/components/ConfigLoader.tsx

import { isAppError } from "@/lib/api/errors";

function ConfigLoader({ path }: { path: string }) {
  const [error, setError] = useState<AppError | null>(null);

  useEffect(() => {
    loadConfig(path).catch((err: unknown) => {
      if (isAppError(err)) {
        setError(err);
      } else {
        setError({ kind: "io_error", message: String(err) });
      }
    });
  }, [path]);

  if (!error) return null;

  return (
    <div className="rounded-md border border-red-200 bg-red-50 p-4">
      {error.kind === "not_found" && (
        <p>Configuration file not found at <code>{path}</code>.</p>
      )}
      {error.kind === "permission_denied" && (
        <p>Cannot read configuration -- check file permissions.</p>
      )}
      {error.kind === "invalid_config" && (
        <p>Configuration file is malformed: {error.message}</p>
      )}
      {(error.kind === "io_error" || error.kind === "json_error") && (
        <p>Unexpected error: {error.message}</p>
      )}
    </div>
  );
}
```

## Reference

- [Tauri v2 Guide -- Error Handling in Commands](https://v2.tauri.app/develop/calling-rust/#error-handling)
