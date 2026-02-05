---
title: "Default to Express Accounts"
impact: "high"
impactDescription: "Account type is permanent. Choosing wrong locks you into a suboptimal integration with no migration path."
tags: ["stripe-connect", "accounts", "express"]
---

Use Express accounts unless you have a specific reason not to. Express provides Stripe-managed onboarding, all three charge flows, and an Express Dashboard for connected accounts. Only use Standard if connected accounts are sophisticated merchants who need full Stripe Dashboard access, and Custom only if you have significant engineering resources for a fully white-labeled experience.

## Incorrect

```typescript
// Defaulting to Custom without needing full white-label
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  // Now you must build onboarding UI, dashboard, handle compliance updates...
});
```

## Correct

```typescript
// Express covers most marketplace use cases
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  business_type: 'individual',
  business_profile: {
    product_description: 'Handmade jewelry',
    url: 'https://seller-site.com',
  },
});
```
