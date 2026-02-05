---
title: "Check payouts_enabled Before Attempting Payouts"
impact: "high"
impactDescription: "Manual payouts fail if the connected account has not completed onboarding or has a disabled payout capability."
tags: ["stripe-connect", "payouts", "verification"]
---

Always check `payouts_enabled` on the account and verify the available balance before creating manual payouts. Payouts fail when the account is not fully onboarded, the external account is disabled, or the balance is insufficient.

## Incorrect

```typescript
// Creating payout without checking account status or balance
const payout = await stripe.payouts.create(
  { amount: 5000, currency: 'usd' },
  { stripeAccount: 'acct_xxx' },
);
```

## Correct

```typescript
// Verify account status and balance before manual payout
const account = await stripe.accounts.retrieve('acct_xxx');
if (!account.payouts_enabled) {
  throw new Error('Payouts not enabled for this account');
}

const balance = await stripe.balance.retrieve({ stripeAccount: 'acct_xxx' });
const available = balance.available[0]?.amount || 0;

if (available <= 0) {
  throw new Error('No available balance for payout');
}

const payout = await stripe.payouts.create(
  { amount: Math.min(5000, available), currency: 'usd' },
  { stripeAccount: 'acct_xxx' },
);
```
