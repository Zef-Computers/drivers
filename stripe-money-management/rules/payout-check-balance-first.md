---
title: Check Available Balance Before Creating Payout
impact: HIGH
impactDescription: Creating payouts without checking available balance causes API errors and failed bank deposits
tags: payouts, balance, validation, available
---

## Check Available Balance Before Creating Payout

Always retrieve and verify the available balance before creating a manual payout. The `available` balance (not `pending`) is what can be paid out. Attempting to pay out more than available results in an API error. For instant payouts, check `instant_available` separately since it may be less than `available`.

**Incorrect (creating payout without balance check):**
```typescript
// Blindly creating a payout - may fail if insufficient balance
const payout = await stripe.payouts.create({
  amount: 500000,
  currency: 'usd',
});
```

**Correct (verify available balance first):**
```typescript
const balance = await stripe.balance.retrieve();
const availableUsd = balance.available.find((b) => b.currency === 'usd');
const requestedAmount = 500000;

if (!availableUsd || availableUsd.amount < requestedAmount) {
  console.error(
    `Insufficient balance: available $${(availableUsd?.amount ?? 0) / 100}, ` +
    `requested $${requestedAmount / 100}`
  );
  return;
}

const payout = await stripe.payouts.create({
  amount: requestedAmount,
  currency: 'usd',
  description: 'Manual payout',
});

// For instant payouts, check instant_available instead
const instantUsd = balance.instant_available?.find((b) => b.currency === 'usd');
if (instantUsd && instantUsd.amount >= requestedAmount) {
  const instantPayout = await stripe.payouts.create({
    amount: requestedAmount,
    currency: 'usd',
    method: 'instant',
  });
}
```

Reference: [Retrieve balance](https://docs.stripe.com/api/balance/balance_retrieve)
