---
title: Use default_incomplete for SCA-Compliant Subscriptions
impact: HIGH
impactDescription: Without default_incomplete, subscriptions may activate before 3D Secure authentication completes, leading to unpaid active subscriptions
tags: subscription, sca, payment-behavior, 3d-secure
---

## Use default_incomplete for SCA-Compliant Subscriptions

When creating subscriptions with the API (not Checkout), set `payment_behavior: 'default_incomplete'` to ensure the subscription waits for client-side payment confirmation. This is required for SCA/3D Secure compliance when the customer is present.

**Incorrect (allow incomplete without client confirmation):**
```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  // Defaults to allow_incomplete - subscription may go active without payment
});
```

**Correct (default_incomplete with client secret):**
```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  payment_behavior: 'default_incomplete',
  payment_settings: {
    save_default_payment_method: 'on_subscription',
  },
  expand: ['latest_invoice.payment_intent'],
});
// Return client_secret to frontend for confirmation
const clientSecret =
  subscription.latest_invoice.payment_intent.client_secret;
```

Reference: [Create subscriptions with Payment Element](https://docs.stripe.com/billing/subscriptions/build-subscriptions?ui=elements)
