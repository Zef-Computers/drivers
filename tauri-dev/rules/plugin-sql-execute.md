---
title: SQL Default Excludes Write Operations
impact: MEDIUM
impactDescription: The sql:default permission only allows SELECT queries. INSERT, UPDATE, and DELETE silently fail unless sql:allow-execute is explicitly added.
tags:
  - plugin
  - permissions
  - capabilities
  - security
---

The `tauri-plugin-sql` default permission set only grants `sql:allow-select` -- read-only database access. Any write operation (`INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`) requires the `sql:allow-execute` permission to be explicitly declared. Without it, write queries fail at runtime with a permission error, even though SELECT queries work fine. This commonly surfaces as "reads work but writes don't" during development.

## Incorrect

Only adding `sql:default` and then attempting write operations:

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "sql:default"
    // sql:default only includes sql:allow-select.
    // All INSERT/UPDATE/DELETE operations will fail.
  ]
}
```

```typescript
// src/lib/db.ts

import Database from "@tauri-apps/plugin-sql";

const db = await Database.load("sqlite:app.db");

// This works -- SELECT is allowed by sql:default
const users = await db.select<User[]>("SELECT * FROM users");

// This FAILS at runtime with a permission error:
// "sql.execute not allowed. Permissions don't allow this"
await db.execute(
  "INSERT INTO users (name, email) VALUES ($1, $2)",
  ["Alice", "alice@example.com"]
);
```

## Correct

Add `sql:allow-execute` alongside the default permission:

```json
// src-tauri/capabilities/default.json

{
  "identifier": "default",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "sql:default",
    "sql:allow-execute"
  ]
}
```

With both permissions declared, all SQL operations work:

```typescript
// src/lib/db.ts

import Database from "@tauri-apps/plugin-sql";

let db: Database | null = null;

export async function getDb(): Promise<Database> {
  if (!db) {
    db = await Database.load("sqlite:app.db");

    // Schema creation requires execute permission
    await db.execute(`
      CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT NOT NULL UNIQUE,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
      )
    `);
  }
  return db;
}

export async function createUser(name: string, email: string): Promise<void> {
  const database = await getDb();
  await database.execute(
    "INSERT INTO users (name, email) VALUES ($1, $2)",
    [name, email]
  );
}

export async function getUsers(): Promise<User[]> {
  const database = await getDb();
  return database.select<User[]>("SELECT * FROM users ORDER BY created_at DESC");
}

export async function deleteUser(id: number): Promise<void> {
  const database = await getDb();
  await database.execute("DELETE FROM users WHERE id = $1", [id]);
}
```

## Reference

- [Tauri v2 SQL Plugin -- Permissions](https://v2.tauri.app/plugin/sql/)
