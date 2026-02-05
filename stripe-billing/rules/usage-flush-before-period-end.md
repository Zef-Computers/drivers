---
title: Flush Usage Before Billing Period End
impact: HIGH
impactDescription: Usage reported after the billing period closes is lost or appears on the wrong invoice, causing revenue leakage
tags: usage-based, metered, billing-period, reliability
---

## Flush Usage Before Billing Period End

Usage records must be reported before the billing period closes. Usage reported after period end will not appear on the current invoice. Implement reliable flush logic with graceful shutdown handlers to prevent data loss.

**Incorrect (no flush guarantee):**
```typescript
// Buffer usage in memory with periodic flush
const buffer = new Map<string, number>();
setInterval(() => flushUsage(buffer), 60_000);
// If the process crashes or period ends between flushes, usage is lost
```

**Correct (graceful shutdown + period-aware flushing):**
```typescript
const buffer = new Map<string, number>();
const flushInterval = setInterval(() => flushUsage(buffer), 60_000);

// Flush on process shutdown
process.on('SIGTERM', async () => {
  clearInterval(flushInterval);
  await flushUsage(buffer); // Final flush before exit
  process.exit(0);
});

process.on('SIGINT', async () => {
  clearInterval(flushInterval);
  await flushUsage(buffer);
  process.exit(0);
});

// For critical usage data, consider a persistent queue (Redis, SQS)
// instead of in-memory buffers
```

Reference: [Report usage](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage)
