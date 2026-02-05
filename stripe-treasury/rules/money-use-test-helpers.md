---
title: Use Treasury Test Helpers in Test Mode for Simulating Flows
impact: MEDIUM
impactDescription: Test mode transfers do not auto-advance through states, leaving tests stuck in processing
tags: money-movement, testing, test-helpers
---

## Use Treasury Test Helpers in Test Mode for Simulating Flows

Unlike live mode, test mode transfers do not automatically progress through lifecycle states. Use the `stripe.testHelpers.treasury` endpoints to advance transfers through their lifecycle for testing.

**Incorrect (wait for automatic state transitions in test mode):**
```typescript
const transfer = await stripe.treasury.inboundTransfers.create(
  { financial_account: 'fa_xxx', amount: 100000, currency: 'usd', origin_payment_method: 'pm_xxx' },
  { stripeAccount: 'acct_xxx' }
);

// This will wait forever in test mode -- transfers don't auto-advance
await waitForStatus(transfer.id, 'succeeded');
```

**Correct (use test helpers to advance state):**
```typescript
const transfer = await stripe.treasury.inboundTransfers.create(
  { financial_account: 'fa_xxx', amount: 100000, currency: 'usd', origin_payment_method: 'pm_xxx' },
  { stripeAccount: 'acct_xxx' }
);

// Explicitly advance the transfer in test mode
await stripe.testHelpers.treasury.inboundTransfers.succeed(
  transfer.id, {}, { stripeAccount: 'acct_xxx' }
);

// Simulate a received credit
await stripe.testHelpers.treasury.receivedCredits.create(
  { financial_account: 'fa_xxx', network: 'ach', amount: 100000, currency: 'usd' },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Treasury testing](https://docs.stripe.com/treasury/money-movement/financial-accounts/test-mode)
