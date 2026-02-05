---
title: "Never Combine application_fee_amount and transfer_data.amount"
impact: "high"
impactDescription: "Using both fee methods on the same charge leads to unexpected fund flows and double-deduction from the connected account."
tags: ["stripe-connect", "fees", "destination"]
---

Use either `application_fee_amount` or `transfer_data.amount` on a destination charge, never both. With `application_fee_amount`, the platform specifies its fee and the connected account gets the rest. With `transfer_data.amount`, the platform specifies the transfer and keeps the rest. Combining them creates unpredictable fund splitting.

## Incorrect

```typescript
// Using both -- unpredictable fund flow
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 1500,
  transfer_data: {
    amount: 8500, // Conflicts with application_fee_amount
    destination: 'acct_seller',
  },
});
```

## Correct

```typescript
// Method A: application_fee_amount (recommended)
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 1500,
  transfer_data: {
    destination: 'acct_seller',
  },
});

// Method B: transfer_data.amount
const paymentIntent2 = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_data: {
    amount: 8500,
    destination: 'acct_seller',
  },
});
```
