---
title: Never Store Sensitive Data in Metadata
impact: HIGH
impactDescription: Metadata is not encrypted at rest and is visible in the Dashboard; storing secrets there creates a security vulnerability
tags: security, metadata, pii
---

## Never Store Sensitive Data in Metadata

Stripe metadata is not encrypted at rest. It is visible in the Dashboard, reports, and API responses. Never store PII, card numbers, passwords, API keys, or other secrets.

**Incorrect (sensitive data in metadata):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
  metadata: {
    customer_ssn: '123-45-6789',    // PII!
    api_key: 'sk_live_xxx',         // Secret!
    customer_password: 'hunter2',    // Credential!
  },
});
```

**Correct (only non-sensitive business identifiers):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
  metadata: {
    order_id: 'order_abc123',
    product_type: 'premium_plan',
    campaign: 'summer_sale_2026',
  },
});
```

Reference: [Metadata](https://docs.stripe.com/api/metadata)
