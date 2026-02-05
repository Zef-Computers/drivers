---
title: Always Include Idempotency Keys with Usage Records
impact: HIGH
impactDescription: Without idempotency keys, network retries or duplicate requests double-count usage, leading to overcharging customers
tags: usage-based, idempotency, metered, reliability
---

## Always Include Idempotency Keys with Usage Records

When reporting usage records via the legacy API, always include an `idempotencyKey` to prevent duplicate usage from network retries, application restarts, or queue redelivery. For billing meters, events are deduplicated by `event_name + timestamp + customer`, but explicit idempotency is still recommended.

**Incorrect (no idempotency - duplicates on retry):**
```typescript
await stripe.subscriptionItems.createUsageRecord('si_xxx', {
  quantity: 100,
  action: 'increment',
  timestamp: Math.floor(Date.now() / 1000),
});
// If this call times out and retries, usage is counted twice
```

**Correct (idempotent usage reporting):**
```typescript
await stripe.subscriptionItems.createUsageRecord(
  'si_xxx',
  {
    quantity: 100,
    action: 'increment',
    timestamp: Math.floor(Date.now() / 1000),
  },
  {
    idempotencyKey: `usage-${customerId}-${batchId}`,
  }
);
// Safe to retry - duplicate requests are ignored
```

Reference: [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
