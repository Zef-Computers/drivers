---
title: "Always Request card_payments and transfers Together"
impact: "high"
impactDescription: "Requesting one without the other causes both to be disabled when either becomes inactive."
tags: ["stripe-connect", "accounts", "capabilities"]
---

Always request both `card_payments` and `transfers` capabilities together. If either capability becomes inactive, both are disabled. Only request additional capabilities (e.g., `us_bank_account_ach_payments`) when actually needed to reduce onboarding friction.

## Incorrect

```typescript
// Only requesting transfers
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  capabilities: {
    transfers: { requested: true },
    // Missing card_payments -- both will break if transfers goes inactive
  },
});
```

## Correct

```typescript
// Always request both together
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});
```
