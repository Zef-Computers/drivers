---
title: Configure Content Security Policy
impact: MEDIUM
impactDescription: Tauri injects CSP for built assets automatically, but custom scripts, styles, or connections to external APIs bypass this protection without explicit directives.
tags:
  - security
  - csp
  - configuration
  - xss
---

Tauri v2 automatically adds Content Security Policy headers for assets bundled at build time, protecting against basic XSS injection. However, if your application loads external scripts, connects to remote APIs, uses inline styles from a CSS-in-JS library, or embeds third-party content, you must configure CSP directives explicitly. Disabling CSP modification with `dangerousDisableAssetCspModification` removes all automatic protection and should never be used in production.

Configure CSP in `tauri.conf.json` under `app.security.csp` to whitelist only the specific origins and content types your application requires.

## Incorrect

Disabling CSP to work around loading issues:

```json5
// src-tauri/tauri.conf.json
{
  "app": {
    "security": {
      "dangerousDisableAssetCspModification": true
      // All CSP protection is removed.
      // Any injected script can execute freely.
    }
  }
}
```

Or using an overly permissive CSP:

```json5
// src-tauri/tauri.conf.json
{
  "app": {
    "security": {
      "csp": "default-src * 'unsafe-inline' 'unsafe-eval'"
      // Allows loading scripts from any origin
      // Allows inline scripts and eval()
      // Effectively no protection at all
    }
  }
}
```

## Correct

Define a strict CSP that whitelists only what the application needs:

```json5
// src-tauri/tauri.conf.json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' asset: https://avatars.githubusercontent.com; connect-src 'self' ipc: http://ipc.localhost https://api.myapp.com; font-src 'self' data:"
    }
  }
}
```

Breaking down each directive:

```
default-src 'self'
  -- Only allow resources from the app origin by default

script-src 'self'
  -- Only execute scripts bundled with the app
  -- No 'unsafe-inline' or 'unsafe-eval'

style-src 'self' 'unsafe-inline'
  -- Allow bundled stylesheets and inline styles
  -- 'unsafe-inline' is needed for most CSS-in-JS and Tailwind

img-src 'self' asset: https://avatars.githubusercontent.com
  -- Allow bundled images, Tauri asset protocol, and specific CDN

connect-src 'self' ipc: http://ipc.localhost https://api.myapp.com
  -- Allow IPC calls and connections to your specific API domain
  -- ipc: and http://ipc.localhost are required for Tauri IPC

font-src 'self' data:
  -- Allow bundled fonts and data: URIs (common for icon fonts)
```

For applications that need to load content from multiple known origins, enumerate them explicitly rather than using wildcards:

```json5
// src-tauri/tauri.conf.json -- app with specific external dependencies
{
  "app": {
    "security": {
      "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' asset: https://images.mycdn.com https://avatars.githubusercontent.com; connect-src 'self' ipc: http://ipc.localhost https://api.myapp.com https://auth.myapp.com wss://realtime.myapp.com; font-src 'self' data: https://fonts.gstatic.com"
    }
  }
}
```

## Reference

- [Tauri v2 Security -- Content Security Policy](https://v2.tauri.app/security/csp/)
- [MDN -- Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
