---
title: Choose the Right Integration Path
impact: HIGH
impactDescription: Wrong integration choice leads to unnecessary complexity or missing features
tags: architecture, setup, decision
---

## Choose the Right Integration Path

Select your integration based on the level of UI control needed. Stripe recommends Checkout Sessions for most integrations.

**Incorrect (always using raw PaymentIntents):**
```typescript
// Using PaymentIntents directly when Checkout would suffice
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
// Then building custom UI for line items, tax, shipping, discounts...
```

**Correct (choose based on needs):**
```typescript
// No code needed? -> Payment Links
// Hosted or embedded page with built-in features? -> Checkout Sessions
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  automatic_tax: { enabled: true },
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});

// Full custom UI? -> Payment Element + PaymentIntents
// Advanced flows (split payments, manual capture)? -> PaymentIntents directly
```

Reference: [Accept a payment](https://docs.stripe.com/payments/accept-a-payment)
