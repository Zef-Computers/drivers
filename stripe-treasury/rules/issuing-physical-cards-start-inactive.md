---
title: Activate Physical Cards After Delivery
impact: MEDIUM
impactDescription: Physical cards start as inactive and will decline all transactions until explicitly activated
tags: issuing, physical-card, lifecycle
---

## Activate Physical Cards After Delivery

Physical cards are created with `inactive` status and must be explicitly activated after the cardholder receives them. Attempting to use an inactive card results in declined transactions. Virtual cards can be created as `active` immediately.

**Incorrect (create physical card as active):**
```typescript
// Physical cards should not start active -- they need delivery first
const card = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'physical',
    status: 'active', // Risky: card is active before delivery
    shipping: { name: 'Jenny Rosen', address: { /* ... */ } },
  },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (create inactive, activate after delivery):**
```typescript
const card = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'physical',
    status: 'inactive', // Safe: activate after cardholder confirms receipt
    shipping: { name: 'Jenny Rosen', address: { /* ... */ }, service: 'standard' },
  },
  { stripeAccount: 'acct_xxx' }
);

// After cardholder confirms receipt
await stripe.issuing.cards.update(
  card.id,
  { status: 'active' },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Physical card lifecycle](https://docs.stripe.com/issuing/cards/physical)
