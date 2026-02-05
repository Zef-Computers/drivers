---
title: Collect Payment Method During Trial for Higher Conversion
impact: HIGH
impactDescription: Trials without payment method on file have significantly lower conversion rates because customers must take action at trial end
tags: trial, payment-method, conversion, onboarding
---

## Collect Payment Method During Trial for Higher Conversion

Always collect a payment method during trial signup, even though no charge occurs until the trial ends. Trials with a payment method on file convert at significantly higher rates because no customer action is needed at trial end.

**Incorrect (trial without payment method):**
```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  // No payment method - customer must add one before trial ends
  trial_settings: {
    end_behavior: { missing_payment_method: 'cancel' },
  },
});
```

**Correct (trial with payment method via Checkout):**
```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  customer: 'cus_xxx',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  subscription_data: {
    trial_period_days: 14,
  },
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
// Checkout validates the card ($0 auth) without charging
// Automatic conversion at trial end
```

Reference: [Subscription trials](https://docs.stripe.com/billing/subscriptions/trials)
