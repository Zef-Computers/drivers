# Usage-Based Billing

Complete guide to metered billing, usage records, meters, aggregation, and billing thresholds.

## Table of Contents

- [Overview](#overview)
- [Metered Billing Setup](#metered-billing-setup)
- [Billing Meters (Recommended)](#billing-meters-recommended)
  - [Create a Meter](#create-a-meter)
  - [Report Meter Events](#report-meter-events)
  - [Meter Event Summaries](#meter-event-summaries)
- [Legacy Usage Records](#legacy-usage-records)
  - [Creating Usage Records](#creating-usage-records)
  - [Set vs Increment](#set-vs-increment)
- [Aggregation Methods](#aggregation-methods)
- [Billing Thresholds](#billing-thresholds)
- [Tiered Usage Pricing](#tiered-usage-pricing)
- [Real-Time Usage Tracking](#real-time-usage-tracking)
- [Invoicing for Usage](#invoicing-for-usage)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Usage-based billing charges customers based on consumption during a billing period. Stripe supports two approaches:

1. **Billing Meters** (recommended) - Event-driven usage reporting with server-side aggregation
2. **Legacy Usage Records** - Direct usage reporting on subscription items

Key concepts:
- Usage is reported during the billing period
- Stripe aggregates usage and adds it to the invoice at period end
- Usage-based items are not subject to prorations
- Multiple pricing tiers can be combined with usage

---

## Metered Billing Setup

### Step 1: Create a Metered Price

```typescript
// Create product for the usage-based feature
const product = await stripe.products.create({
  name: 'API Calls',
});

// Create a metered price
const price = await stripe.prices.create({
  product: product.id,
  currency: 'usd',
  unit_amount: 1, // $0.01 per unit
  recurring: {
    interval: 'month',
    usage_type: 'metered', // key: marks this as usage-based
  },
});
```

### Step 2: Add to Subscription

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: price.id }, // no quantity needed for metered prices
  ],
});
```

---

## Billing Meters (Recommended)

Billing Meters are Stripe's modern approach to usage-based billing. You create a meter, send events to it, and Stripe aggregates them automatically.

### Create a Meter

```typescript
const meter = await stripe.billing.meters.create({
  display_name: 'API Requests',
  event_name: 'api_request', // unique event name
  default_aggregation: {
    formula: 'sum', // 'sum' | 'count'
  },
  customer_mapping: {
    event_payload_key: 'stripe_customer_id',
    type: 'by_id',
  },
  value_settings: {
    event_payload_key: 'request_count', // field in payload to aggregate
  },
});
```

### Create Price Linked to Meter

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  recurring: {
    interval: 'month',
    usage_type: 'metered',
    meter: meter.id, // link to billing meter
  },
  unit_amount: 1, // $0.01 per unit
  // or use tiered pricing:
  // billing_scheme: 'tiered',
  // tiers_mode: 'graduated',
  // tiers: [...]
});
```

### Report Meter Events

```typescript
// Report a single event
await stripe.billing.meterEvents.create({
  event_name: 'api_request',
  payload: {
    stripe_customer_id: 'cus_xxx',
    request_count: '25', // string value
  },
  timestamp: Math.floor(Date.now() / 1000), // optional, defaults to now
});
```

### Batch Meter Events

For high-volume reporting, batch events to reduce API calls:

```typescript
// Report usage in batches from your application
async function reportUsageBatch(
  events: Array<{ customerId: string; count: number; timestamp: number }>
) {
  const promises = events.map((event) =>
    stripe.billing.meterEvents.create({
      event_name: 'api_request',
      payload: {
        stripe_customer_id: event.customerId,
        request_count: String(event.count),
      },
      timestamp: event.timestamp,
    })
  );

  await Promise.allSettled(promises);
}

// Buffer and flush periodically
const usageBuffer: Map<string, number> = new Map();

function recordUsage(customerId: string, count: number = 1) {
  const current = usageBuffer.get(customerId) || 0;
  usageBuffer.set(customerId, current + count);
}

async function flushUsage() {
  const events = Array.from(usageBuffer.entries()).map(([customerId, count]) => ({
    customerId,
    count,
    timestamp: Math.floor(Date.now() / 1000),
  }));

  usageBuffer.clear();
  await reportUsageBatch(events);
}

// Flush every 60 seconds
setInterval(flushUsage, 60_000);
```

### Meter Event Summaries

View aggregated usage for a customer within a billing period:

```typescript
const summaries = await stripe.billing.meters.listEventSummaries(
  meter.id,
  {
    customer: 'cus_xxx',
    start_time: Math.floor(Date.now() / 1000) - 30 * 86400,
    end_time: Math.floor(Date.now() / 1000),
  }
);

for (const summary of summaries.data) {
  console.log(`Period: ${summary.start_time} - ${summary.end_time}`);
  console.log(`Aggregated value: ${summary.aggregated_value}`);
}
```

---

## Legacy Usage Records

For prices with `usage_type: 'metered'` without a billing meter, report usage directly on subscription items.

### Creating Usage Records

```typescript
// Get the subscription item ID for the metered price
const subscription = await stripe.subscriptions.retrieve('sub_xxx');
const meteredItem = subscription.items.data.find(
  (item) => item.price.recurring?.usage_type === 'metered'
);

// Report usage
await stripe.subscriptionItems.createUsageRecord(
  meteredItem.id,
  {
    quantity: 100,
    timestamp: Math.floor(Date.now() / 1000),
    action: 'increment', // 'increment' | 'set'
  }
);
```

### Set vs Increment

| Action | Behavior | Use Case |
|--------|----------|----------|
| `increment` | Adds to existing usage for the period | API calls, messages sent, events processed |
| `set` | Replaces total usage for the timestamp | Storage used, active seats, peak connections |

```typescript
// Increment: Add 50 API calls to the running total
await stripe.subscriptionItems.createUsageRecord('si_xxx', {
  quantity: 50,
  action: 'increment',
  timestamp: Math.floor(Date.now() / 1000),
});

// Set: Customer is currently using 250GB of storage
await stripe.subscriptionItems.createUsageRecord('si_xxx', {
  quantity: 250,
  action: 'set',
  timestamp: Math.floor(Date.now() / 1000),
});
```

### Idempotency for Usage Records

```typescript
// Use idempotency keys to prevent duplicate reporting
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
```

---

## Aggregation Methods

Aggregation determines how usage records are combined for invoicing.

### Sum (Default)

All reported quantities are summed for the billing period.

```typescript
// Price with sum aggregation (default for metered)
const price = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  unit_amount: 1,
  recurring: {
    interval: 'month',
    usage_type: 'metered',
    // aggregate_usage defaults to 'sum'
  },
});

// Report: 100, then 50, then 75
// Invoice total: 225 units * $0.01 = $2.25
```

### Max

The highest reported value in the period is used.

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  unit_amount: 500, // $5 per unit at peak
  recurring: {
    interval: 'month',
    usage_type: 'metered',
    aggregate_usage: 'max',
  },
});

// Report: 10, then 25, then 15
// Invoice total: 25 units (max) * $5 = $125
```

### Last During Period

The last reported value before period end is used.

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  unit_amount: 200, // $2 per unit
  recurring: {
    interval: 'month',
    usage_type: 'metered',
    aggregate_usage: 'last_during_period',
  },
});

// Report: 10 on day 1, 20 on day 15, 30 on day 28
// Invoice total: 30 units (last) * $2 = $60
// Good for: active subscriptions, storage snapshots
```

### Last Ever

The most recent value across all periods (never resets).

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  unit_amount: 100,
  recurring: {
    interval: 'month',
    usage_type: 'metered',
    aggregate_usage: 'last_ever',
  },
});

// Period 1: Report 50 -> Invoice: 50 units
// Period 2: Report nothing -> Invoice: 50 units (last ever value persists)
// Period 2: Report 75 -> Invoice: 75 units
// Good for: cumulative metrics, total data stored
```

### Aggregation Summary

| Method | Formula | Resets Each Period? | Best For |
|--------|---------|--------------------|----|
| `sum` | Total of all records | Yes | API calls, events, messages |
| `max` | Highest single record | Yes | Peak concurrent users, max bandwidth |
| `last_during_period` | Last record before period end | Yes | Active seats, storage snapshot |
| `last_ever` | Last record ever reported | No | Cumulative storage, total records |

---

## Billing Thresholds

Trigger mid-cycle invoicing when usage reaches a monetary threshold.

### On Subscription

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_metered_xxx' }],
  billing_thresholds: {
    amount_gte: 5000, // invoice when charges reach $50
    reset_billing_cycle_anchor: false, // don't reset the billing date
  },
});
```

### On Subscription Item

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    {
      price: 'price_metered_xxx',
      billing_thresholds: {
        usage_gte: 10000, // invoice when 10,000 units used
      },
    },
  ],
  billing_thresholds: {
    amount_gte: 10000, // or when total charges reach $100
  },
});
```

---

## Tiered Usage Pricing

Combine usage-based billing with tiered pricing for volume discounts.

### Graduated Tiers on Usage

```typescript
const tieredUsage = await stripe.prices.create({
  product: 'prod_api',
  currency: 'usd',
  recurring: {
    interval: 'month',
    usage_type: 'metered',
  },
  billing_scheme: 'tiered',
  tiers_mode: 'graduated',
  tiers: [
    { up_to: 1000, unit_amount: 0 },        // first 1,000 free
    { up_to: 10000, unit_amount: 2 },        // $0.02 per call (1,001-10,000)
    { up_to: 100000, unit_amount: 1 },       // $0.01 per call (10,001-100,000)
    { up_to: 'inf', unit_amount_decimal: '0.5' }, // $0.005 per call (100,001+)
  ],
});
```

### Volume Tiers on Usage

```typescript
const volumeUsage = await stripe.prices.create({
  product: 'prod_api',
  currency: 'usd',
  recurring: {
    interval: 'month',
    usage_type: 'metered',
  },
  billing_scheme: 'tiered',
  tiers_mode: 'volume',
  tiers: [
    { up_to: 1000, unit_amount: 5 },     // $0.05/call if <= 1,000
    { up_to: 10000, unit_amount: 3 },     // $0.03/call if <= 10,000
    { up_to: 'inf', unit_amount: 1 },     // $0.01/call if > 10,000
  ],
});
```

---

## Real-Time Usage Tracking

Build a usage tracking system that buffers locally and reports to Stripe periodically.

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

interface UsageTracker {
  customerId: string;
  subscriptionItemId: string;
  buffer: number;
  lastReported: number;
}

class UsageReporter {
  private trackers = new Map<string, UsageTracker>();
  private flushInterval: NodeJS.Timeout;

  constructor(private flushIntervalMs = 60_000) {
    // Flush usage every minute
    this.flushInterval = setInterval(() => this.flush(), this.flushIntervalMs);
  }

  track(customerId: string, subscriptionItemId: string, quantity: number = 1) {
    const key = `${customerId}:${subscriptionItemId}`;
    const tracker = this.trackers.get(key) || {
      customerId,
      subscriptionItemId,
      buffer: 0,
      lastReported: Date.now(),
    };

    tracker.buffer += quantity;
    this.trackers.set(key, tracker);
  }

  async flush() {
    const entries = Array.from(this.trackers.entries());

    for (const [key, tracker] of entries) {
      if (tracker.buffer === 0) continue;

      try {
        await stripe.subscriptionItems.createUsageRecord(
          tracker.subscriptionItemId,
          {
            quantity: tracker.buffer,
            action: 'increment',
            timestamp: Math.floor(Date.now() / 1000),
          },
          {
            idempotencyKey: `usage-${key}-${Date.now()}`,
          }
        );

        tracker.buffer = 0;
        tracker.lastReported = Date.now();
      } catch (error) {
        console.error(`Failed to report usage for ${key}:`, error);
        // Buffer preserved for retry on next flush
      }
    }
  }

  async shutdown() {
    clearInterval(this.flushInterval);
    await this.flush(); // Final flush
  }
}

// Usage
const reporter = new UsageReporter();

// In your API middleware
function apiMiddleware(req: Request, res: Response, next: Function) {
  const customerId = req.headers['x-customer-id'] as string;
  const subscriptionItemId = getSubscriptionItemId(customerId);

  reporter.track(customerId, subscriptionItemId);
  next();
}

// Graceful shutdown
process.on('SIGTERM', async () => {
  await reporter.shutdown();
  process.exit(0);
});
```

---

## Invoicing for Usage

### Preview Upcoming Invoice

```typescript
const upcoming = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
});

console.log(`Next invoice amount: ${upcoming.amount_due}`);

for (const line of upcoming.lines.data) {
  if (line.price?.recurring?.usage_type === 'metered') {
    console.log(`Usage item: ${line.description}`);
    console.log(`  Quantity: ${line.quantity}`);
    console.log(`  Amount: ${line.amount}`);
  }
}
```

### Retrieve Usage Summary for Subscription Item

```typescript
const usageSummary = await stripe.subscriptionItems.listUsageRecordSummaries(
  'si_xxx',
  { limit: 10 }
);

for (const summary of usageSummary.data) {
  console.log(`Period: ${summary.period.start} - ${summary.period.end}`);
  console.log(`Total usage: ${summary.total_usage}`);
}
```

---

## Common Pitfalls

1. **Meter events are processed asynchronously.** Aggregated usage in meter event summaries and upcoming invoices may not immediately reflect recently sent meter events. Allow a short delay (seconds to minutes) before querying.

2. **Usage records cannot be deleted.** Once reported, usage records are permanent. To correct, report a negative `increment` or use `set` to override. For meters, events also cannot be deleted.

3. **Usage must be reported before period end.** If you report usage after the billing period closes, it will not appear on the current invoice. It may appear on the next period or be lost. Implement reliable flush-on-period-end logic.

4. **`set` action replaces at the timestamp level.** When using `action: 'set'`, each record with the same timestamp overwrites the previous. Different timestamps create separate data points, and `last_during_period` aggregation picks the latest one.

5. **Metered items ignore `quantity` at subscription creation.** When adding a metered price to a subscription, any `quantity` parameter is ignored. Quantity is determined entirely by reported usage.

6. **Billing thresholds may cause multiple invoices per period.** If usage grows rapidly and hits the threshold multiple times, Stripe generates an invoice each time. Set thresholds high enough to avoid excessive invoicing.

7. **Zero usage still generates an invoice line.** Even if no usage is reported, the metered item appears on the invoice with quantity 0 and amount $0. This is normal behavior.

8. **Graceful shutdown is critical.** If your application crashes without flushing buffered usage, that usage is lost. Implement process signal handlers to flush before exit, and consider persistent queues for high-value usage data.
