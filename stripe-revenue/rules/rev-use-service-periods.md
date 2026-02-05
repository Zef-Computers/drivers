---
title: Set Service Periods on Invoice Items for Over-Time Recognition
impact: HIGH
impactDescription: Items without service periods are recognized immediately, even if they represent ongoing services
tags: revenue-recognition, service-period, invoices, deferred-revenue
---

## Set Service Periods on Invoice Items for Over-Time Recognition

One-time invoice items without a `period` are recognized at invoice finalization by default. If the item represents an ongoing service (annual support contract, implementation over months, training program), you must set `period.start` and `period.end` so Revenue Recognition amortizes the amount over the correct timeframe. Subscriptions handle this automatically.

**Incorrect:**
```typescript
// No period set -- $12,000 annual support recognized immediately at finalization
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 1200000, // $12,000
  currency: 'usd',
  description: 'Annual support contract',
});
```

**Correct:**
```typescript
// Period set -- $12,000 recognized evenly over 12 months
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 1200000,
  currency: 'usd',
  description: 'Annual support contract',
  period: {
    start: Math.floor(new Date('2026-01-01').getTime() / 1000),
    end: Math.floor(new Date('2027-01-01').getTime() / 1000),
  },
});
```

Reference: [Revenue schedules](https://docs.stripe.com/revenue-recognition/methodology#revenue-schedules)
