---
title: Always Enable automatic_tax on Checkout and Subscriptions
impact: HIGH
impactDescription: Without automatic_tax enabled, no tax is calculated even if registrations exist
tags: tax, checkout, subscriptions, setup
---

## Always Enable automatic_tax on Checkout and Subscriptions

Stripe Tax does not calculate tax unless you explicitly enable it on each Checkout Session, Subscription, or Invoice. Having tax registrations configured in your Dashboard is not enough -- you must pass `automatic_tax: { enabled: true }` on every taxable transaction.

**Incorrect:**
```typescript
// Tax registrations exist but automatic_tax is not set -- no tax collected
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'subscription',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

**Correct:**
```typescript
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'subscription',
  automatic_tax: { enabled: true },
  customer_update: { address: 'auto' },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

Reference: [Stripe Tax with Checkout](https://docs.stripe.com/tax/checkout)
