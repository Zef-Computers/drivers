---
title: Cancel at Period End, Not Immediately
impact: HIGH
impactDescription: Immediate cancellation revokes access mid-cycle, causing customer frustration and potential refund requests
tags: subscription, cancellation, lifecycle, ux
---

## Cancel at Period End, Not Immediately

When a customer requests cancellation, set `cancel_at_period_end: true` instead of calling `subscriptions.cancel()`. This lets the customer retain access until their current billing period ends, providing a better experience and a window to win them back.

**Incorrect (immediate cancellation):**
```typescript
// Customer loses access immediately, even though they paid for the full period
await stripe.subscriptions.cancel('sub_xxx');
```

**Correct (cancel at period end):**
```typescript
await stripe.subscriptions.update('sub_xxx', {
  cancel_at_period_end: true,
});
// Customer retains access until current_period_end
// Status stays 'active' with cancel_at_period_end: true
// Can be reversed: cancel_at_period_end: false
```

Reference: [Cancel subscriptions](https://docs.stripe.com/billing/subscriptions/cancel)
