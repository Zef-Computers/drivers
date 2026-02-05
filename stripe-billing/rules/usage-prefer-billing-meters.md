---
title: Prefer Billing Meters Over Legacy Usage Records
impact: MEDIUM
impactDescription: Legacy usage records require tracking subscription item IDs and manual aggregation, while billing meters provide event-driven reporting with automatic aggregation
tags: usage-based, meters, metered, modern-api
---

## Prefer Billing Meters Over Legacy Usage Records

Use Stripe Billing Meters for new usage-based integrations instead of the legacy `createUsageRecord` API. Meters accept events with customer ID and value, handle aggregation server-side, and do not require you to track subscription item IDs.

**Incorrect (legacy usage records - requires subscription item ID):**
```typescript
// Must look up the subscription item ID first
const subscription = await stripe.subscriptions.retrieve('sub_xxx');
const meteredItem = subscription.items.data.find(
  (item) => item.price.recurring?.usage_type === 'metered'
);

await stripe.subscriptionItems.createUsageRecord(meteredItem.id, {
  quantity: 100,
  action: 'increment',
  timestamp: Math.floor(Date.now() / 1000),
});
```

**Correct (billing meters - event-driven):**
```typescript
// Just send events - no need to track subscription items
await stripe.billing.meterEvents.create({
  event_name: 'api_request',
  payload: {
    stripe_customer_id: 'cus_xxx',
    request_count: '100', // string value
  },
  timestamp: Math.floor(Date.now() / 1000),
});
```

Reference: [Billing Meters](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage#billing-meter)
