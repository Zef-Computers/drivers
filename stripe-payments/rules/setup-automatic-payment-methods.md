---
title: Use Automatic Payment Methods
impact: HIGH
impactDescription: Enables all supported payment methods without code changes, maximizing conversion
tags: payment-methods, configuration, best-practice
---

## Use Automatic Payment Methods

Enable automatic payment methods to let Stripe dynamically show the most relevant methods based on customer location, currency, and transaction amount. Manage available methods via the Dashboard without deploying code.

**Incorrect (hardcoded payment methods):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  payment_method_types: ['card'],
});
```

**Correct (automatic methods):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
```

Reference: [Automatic payment methods](https://docs.stripe.com/payments/payment-methods#automatic-payment-methods)
