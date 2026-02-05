---
title: "Verify Instant Payout Eligibility Before Attempting"
impact: "medium"
impactDescription: "Instant payouts fail if the external account does not support them, wasting API calls and confusing users."
tags: ["stripe-connect", "payouts", "instant"]
---

Before offering or creating instant payouts, check that the external account's `available_payout_methods` includes `'instant'`. Also verify `instant_available` balance, not just `available` balance. Instant payouts have per-transaction limits ($0.50 min, $9,999 max for USD).

## Incorrect

```typescript
// Attempting instant payout without checking eligibility
const payout = await stripe.payouts.create(
  { amount: 5000, currency: 'usd', method: 'instant' },
  { stripeAccount: 'acct_xxx' },
); // May fail if account doesn't support instant
```

## Correct

```typescript
// Check eligibility before attempting instant payout
const externalAccounts = await stripe.accounts.listExternalAccounts(
  'acct_xxx',
  { object: 'bank_account' },
);

const supportsInstant = externalAccounts.data.some(
  (ea) => (ea as Stripe.BankAccount).available_payout_methods?.includes('instant'),
);

if (!supportsInstant) {
  throw new Error('This account does not support instant payouts');
}

const balance = await stripe.balance.retrieve(
  { expand: ['instant_available.net_available'] },
  { stripeAccount: 'acct_xxx' },
);
const instantAvailable = balance.instant_available?.[0]?.amount || 0;

if (instantAvailable > 0) {
  await stripe.payouts.create(
    { amount: instantAvailable, currency: 'usd', method: 'instant' },
    { stripeAccount: 'acct_xxx' },
  );
}
```
