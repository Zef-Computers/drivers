---
title: Always Set Spending Limits and Category Restrictions
impact: HIGH
impactDescription: Without explicit controls, Stripe only enforces a $500/day default, allowing unexpected large charges
tags: issuing, spending-controls, card-creation
---

## Always Set Spending Limits and Category Restrictions

Stripe enforces a $500/day per-card default and a $10,000 per-authorization maximum if you do not configure explicit spending controls. Always set appropriate limits for your use case. Spending controls are evaluated before real-time authorization webhooks.

**Incorrect (no spending controls):**
```typescript
const card = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'virtual',
    status: 'active',
    // No spending_controls -- defaults to $500/day limit
  },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (explicit spending controls):**
```typescript
const card = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'virtual',
    status: 'active',
    spending_controls: {
      spending_limits: [
        { amount: 100000, interval: 'per_authorization' }, // $1,000 per txn
        { amount: 500000, interval: 'monthly' },           // $5,000 per month
      ],
      blocked_categories: [
        'gambling',
        'adult_entertainment',
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Spending controls](https://docs.stripe.com/issuing/controls/spending-controls)
