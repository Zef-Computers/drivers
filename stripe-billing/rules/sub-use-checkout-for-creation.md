---
title: Create Subscriptions via Checkout
impact: HIGH
impactDescription: Building custom subscription flows from scratch increases PCI scope and misses built-in payment method collection, SCA handling, and tax support
tags: subscription, checkout, creation, best-practice
---

## Create Subscriptions via Checkout

Use Stripe Checkout Sessions for subscription creation instead of manually wiring up the Subscriptions API with payment collection. Checkout handles payment method collection, 3D Secure authentication, tax calculation, and SCA compliance out of the box.

**Incorrect (raw API without payment collection):**
```typescript
// Requires separate payment method collection, 3DS handling, error states
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  // No payment method - will fail or create incomplete subscription
});
```

**Correct (Checkout Session):**
```typescript
const session = await stripe.checkout.sessions.create({
  customer: 'cus_xxx',
  mode: 'subscription',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
  subscription_data: {
    trial_period_days: 14, // optional
    metadata: { source: 'web' },
  },
});
// Redirect to session.url
```

Reference: [Create subscriptions with Checkout](https://docs.stripe.com/billing/subscriptions/build-subscriptions?ui=checkout)
