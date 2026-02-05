---
title: Pause Subscriptions Instead of Canceling for Temporary Stops
impact: MEDIUM
impactDescription: Canceling a subscription is terminal and requires creating a new one, while pausing preserves the subscription relationship for easy resumption
tags: subscription, pause, lifecycle, retention
---

## Pause Subscriptions Instead of Canceling for Temporary Stops

When customers need a temporary break, pause payment collection instead of canceling. Canceled subscriptions are terminal and cannot be reactivated. Paused subscriptions preserve the relationship and can be resumed with a single API call.

**Incorrect (cancel for temporary stop):**
```typescript
// Terminal - cannot be reactivated, must create new subscription
await stripe.subscriptions.cancel('sub_xxx');
```

**Correct (pause collection):**
```typescript
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: {
    behavior: 'void', // void invoices during pause
    resumes_at: Math.floor(Date.now() / 1000) + 30 * 86400, // auto-resume in 30 days
  },
});

// Later: resume immediately
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: '', // empty string removes pause
});
```

Reference: [Pause payment collection](https://docs.stripe.com/billing/subscriptions/pause-payment)
