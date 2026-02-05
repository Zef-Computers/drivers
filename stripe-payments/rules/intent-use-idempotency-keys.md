---
title: Always Use Idempotency Keys
impact: HIGH
impactDescription: Without idempotency keys, network retries can create duplicate charges
tags: idempotency, reliability, payment-intents
---

## Always Use Idempotency Keys

Include idempotency keys on all mutating operations (create, capture, refund). Derive keys from business identifiers rather than random values so retries are safe.

**Incorrect (no idempotency key):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
```

**Correct (business-derived idempotency key):**
```typescript
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2000,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: orderId },
  },
  {
    idempotencyKey: `create-payment-${orderId}`,
  }
);
```

Reference: [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
