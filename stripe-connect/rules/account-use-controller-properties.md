---
title: "Prefer Controller Properties for New Integrations"
impact: "medium"
impactDescription: "Using the legacy type property misses clearer semantics about fee payer, loss liability, and dashboard access."
tags: ["stripe-connect", "accounts", "controller", "v2"]
---

For new integrations, prefer the `controller` properties approach over the legacy `type` property. Controller properties provide explicit control over fee payer, loss liability, and dashboard access. Existing accounts using `type` continue to work.

## Incorrect

```typescript
// Legacy type property
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});
```

## Correct

```typescript
// Controller properties (recommended for new integrations)
const account = await stripe.accounts.create({
  controller: {
    fees: { payer: 'application' },          // Platform pays Stripe fees
    losses: { payments: 'application' },     // Platform bears dispute losses
    stripe_dashboard: { type: 'express' },   // Express Dashboard access
  },
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  country: 'US',
  email: 'seller@example.com',
});
```
