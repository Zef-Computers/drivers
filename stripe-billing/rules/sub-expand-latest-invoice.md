---
title: Expand latest_invoice.payment_intent for Client Secret
impact: HIGH
impactDescription: Without expanding, you get only IDs and must make additional API calls to retrieve the client secret needed for frontend payment confirmation
tags: subscription, expand, payment-intent, client-secret
---

## Expand latest_invoice.payment_intent for Client Secret

When creating subscriptions via the API, always expand `latest_invoice.payment_intent` to get the `client_secret` in a single API call. Without this expansion, nested objects return as string IDs only.

**Incorrect (no expansion - requires extra API calls):**
```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  payment_behavior: 'default_incomplete',
});
// subscription.latest_invoice is just 'in_xxx' (string ID)
// Need two more API calls to get client_secret
```

**Correct (expand nested objects):**
```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  payment_behavior: 'default_incomplete',
  expand: ['latest_invoice.payment_intent'],
});
// subscription.latest_invoice.payment_intent.client_secret is available
const clientSecret =
  subscription.latest_invoice.payment_intent.client_secret;
```

Reference: [Expanding responses](https://docs.stripe.com/expand)
