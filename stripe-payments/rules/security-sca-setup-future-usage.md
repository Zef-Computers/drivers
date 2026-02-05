---
title: Use setup_future_usage for SCA Optimization
impact: HIGH
impactDescription: Without upfront SCA, off-session charges are frequently declined requiring customer intervention
tags: security, sca, 3ds, off-session, setup-future-usage
---

## Use setup_future_usage for SCA Optimization

When saving a card for future off-session charges, set `setup_future_usage: 'off_session'` to trigger SCA authentication upfront. This way, future merchant-initiated charges are less likely to require 3DS.

**Incorrect (saving without SCA optimization):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  customer: 'cus_xxx',
  automatic_payment_methods: { enabled: true },
  // No setup_future_usage - future off-session charges will be declined!
});
```

**Correct (SCA upfront for future use):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  customer: 'cus_xxx',
  setup_future_usage: 'off_session', // Triggers SCA now
  automatic_payment_methods: { enabled: true },
});
```

Reference: [Save payment details during payment](https://docs.stripe.com/payments/save-during-payment)
