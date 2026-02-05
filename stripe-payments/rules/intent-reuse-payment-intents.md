---
title: Reuse PaymentIntents on Cart Changes
impact: HIGH
impactDescription: Creating new PaymentIntents on every cart change leads to orphaned intents and potential double charges
tags: payment-intents, lifecycle, best-practice
---

## Reuse PaymentIntents on Cart Changes

When the cart amount or details change, update the existing PaymentIntent instead of creating a new one. Store the PaymentIntent ID in your session or data model.

**Incorrect (creating new intent on every change):**
```typescript
// Called every time the cart updates - creates orphaned intents!
app.post('/update-cart', async (req, res) => {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: req.body.newTotal,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  });
  res.json({ clientSecret: paymentIntent.client_secret });
});
```

**Correct (update existing intent):**
```typescript
app.post('/update-cart', async (req, res) => {
  const { paymentIntentId, newTotal } = req.body;
  const updatedIntent = await stripe.paymentIntents.update(paymentIntentId, {
    amount: newTotal,
  });
  res.json({ clientSecret: updatedIntent.client_secret });
});
```

Reference: [Update a PaymentIntent](https://docs.stripe.com/api/payment_intents/update)
