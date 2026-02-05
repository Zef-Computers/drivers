---
title: Use Manual Payouts for Precise Cash Flow Control
impact: HIGH
impactDescription: Automatic payouts drain your available balance on Stripe's schedule, leaving insufficient funds for refunds and disputes
tags: payouts, cash-flow, manual, schedule
---

## Use Manual Payouts for Precise Cash Flow Control

Set your payout schedule to manual when you need to control timing and amounts. Automatic daily payouts can deplete your balance, causing refund failures (non-card refunds fail immediately on insufficient balance) and leaving no buffer for dispute debits.

**Incorrect (relying on automatic payouts with no control):**
```typescript
// Default automatic daily payouts drain your entire available balance
// No control over timing, no buffer for refunds/disputes
const payout = await stripe.payouts.create({
  amount: 250000,
  currency: 'usd',
});
// May fail if automatic payout already swept the balance
```

**Correct (manual schedule with explicit payout creation):**
```typescript
// Set manual payout schedule for full control
await stripe.accounts.update('acct_123', {
  settings: {
    payouts: {
      schedule: { interval: 'manual' },
    },
  },
});

// Create payouts on your own schedule, keeping a buffer
const balance = await stripe.balance.retrieve();
const available = balance.available.find((b) => b.currency === 'usd')?.amount ?? 0;
const buffer = 100000; // Keep $1,000 buffer for refunds/disputes

if (available > buffer) {
  const payout = await stripe.payouts.create({
    amount: available - buffer,
    currency: 'usd',
    description: 'Weekly payout - Week 5',
    metadata: { batch_id: 'batch_2026_w5' },
  });
}
```

Reference: [Manual payouts](https://docs.stripe.com/payouts#manual-payouts)
