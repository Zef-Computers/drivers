---
title: "Never Use Hosted Onboarding in Web Views"
impact: "high"
impactDescription: "Stripe-hosted onboarding is not supported in embedded web views and will fail inside mobile or desktop applications."
tags: ["stripe-connect", "onboarding", "mobile", "webview"]
---

Stripe-hosted onboarding (Account Links) is not supported in embedded web views inside mobile or desktop applications. Use embedded onboarding (Connect.js) for in-app experiences, or open the hosted onboarding link in the system browser.

## Incorrect

```typescript
// Opening Account Link in a WebView -- NOT SUPPORTED
const accountLink = await stripe.accountLinks.create({
  account: accountId,
  refresh_url: 'myapp://onboarding/refresh',
  return_url: 'myapp://onboarding/complete',
  type: 'account_onboarding',
});
// webView.loadUrl(accountLink.url); // Will fail
```

## Correct

```typescript
// Option 1: Use embedded onboarding (Connect.js) for in-app
const accountSession = await stripe.accountSessions.create({
  account: accountId,
  components: {
    account_onboarding: { enabled: true },
  },
});
// Render <ConnectAccountOnboarding /> component in your app

// Option 2: Open in system browser
const accountLink = await stripe.accountLinks.create({
  account: accountId,
  refresh_url: 'https://example.com/onboarding/refresh',
  return_url: 'https://example.com/onboarding/complete',
  type: 'account_onboarding',
});
// Open accountLink.url in the system browser, not a WebView
```
