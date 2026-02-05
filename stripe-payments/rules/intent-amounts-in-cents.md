---
title: Specify Amounts in Smallest Currency Unit
impact: HIGH
impactDescription: Passing dollar amounts instead of cents results in charges 100x smaller or larger than intended
tags: payment-intents, currency, amounts
---

## Specify Amounts in Smallest Currency Unit

Stripe expects amounts in the smallest currency unit (e.g., cents for USD, pence for GBP). A $20.00 charge requires `amount: 2000`, not `amount: 20`.

**Incorrect (dollar amount):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 20, // This charges $0.20, not $20.00!
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
```

**Correct (cents):**
```typescript
const amountInDollars = 20.00;
const paymentIntent = await stripe.paymentIntents.create({
  amount: Math.round(amountInDollars * 100), // 2000 cents = $20.00
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
```

Reference: [Amount parameter](https://docs.stripe.com/currencies#amounts)
