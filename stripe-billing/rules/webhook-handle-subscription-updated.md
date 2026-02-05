---
title: Sync Subscription State on Every Update Event
impact: HIGH
impactDescription: Relying only on created/deleted events misses plan changes, cancellation scheduling, quantity updates, and status transitions that affect entitlements
tags: webhook, subscription, state-sync, entitlements
---

## Sync Subscription State on Every Update Event

Handle `customer.subscription.updated` to keep your database synchronized with all subscription changes. This single event covers plan changes, quantity updates, cancellation scheduling, trial changes, and status transitions. Check `previous_attributes` to determine what changed.

**Incorrect (only handling created/deleted):**
```typescript
// Misses upgrades, downgrades, cancellation scheduling, pauses
case 'customer.subscription.created':
  await provisionAccess(subscription);
  break;
case 'customer.subscription.deleted':
  await revokeAccess(subscription);
  break;
```

**Correct (comprehensive update handling):**
```typescript
case 'customer.subscription.updated':
  const subscription = event.data.object;
  const previous = event.data.previous_attributes;

  // Plan/price changed - update entitlements
  if (previous.items) {
    await updateEntitlements(subscription.customer, subscription.items.data);
  }

  // Cancellation scheduled - show UI indicator
  if (subscription.cancel_at_period_end && !previous.cancel_at_period_end) {
    await markPendingCancellation(subscription.customer, subscription.current_period_end);
  }

  // Cancellation reversed - remove indicator
  if (!subscription.cancel_at_period_end && previous.cancel_at_period_end) {
    await clearPendingCancellation(subscription.customer);
  }

  // Status changed - update access
  if (previous.status && previous.status !== subscription.status) {
    await syncSubscriptionStatus(subscription);
  }
  break;
```

Reference: [Subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks)
