---
title: Include Shipping Address for Better Fraud ML Scoring
impact: HIGH
impactDescription: Omitting shipping and billing data reduces Radar ML scoring accuracy, increasing both fraud losses and false declines
tags: radar, fraud, shipping, ml-scoring
---

## Include Shipping Address for Better Fraud ML Scoring

Always provide `shipping` data on PaymentIntents when available. Radar's ML models use address data to compare shipping address vs billing address vs IP geolocation. Mismatches are strong fraud signals. Omitting this data removes a key dimension from fraud scoring, leading to both more fraud and more false positives on legitimate transactions.

**Incorrect (PaymentIntent without address data):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  payment_method: 'pm_xxx',
  confirm: true,
  // No shipping, no metadata - Radar has minimal signals to work with
});
```

**Correct (rich data for Radar ML models):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  customer: 'cus_123',
  receipt_email: 'jenny@example.com',

  // Shipping data feeds Radar address matching
  shipping: {
    name: 'Jenny Rosen',
    phone: '+15555555555',
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
  },

  // Metadata enables custom Radar rules
  metadata: {
    order_id: 'order_789',
    product_category: 'electronics',
    customer_risk_tier: 'established',
    order_count: '15',
  },

  statement_descriptor: 'MYSTORE ORDER',
  payment_method: 'pm_xxx',
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
});
```

Reference: [Radar integration](https://docs.stripe.com/radar/integration)
