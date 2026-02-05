---
title: "Use on_behalf_of for Correct Statement Descriptors"
impact: "high"
impactDescription: "Without on_behalf_of, destination and SCT charges show the platform's statement descriptor instead of the connected account's, confusing customers."
tags: ["stripe-connect", "charges", "on-behalf-of", "statement-descriptor"]
---

Use `on_behalf_of` on destination charges and SCT when you want the connected account's statement descriptor to appear on the customer's bank statement. This also settles charges in the connected account's country/currency and applies their fee structure. For cross-region transfers, `on_behalf_of` is required.

## Incorrect

```typescript
// Customer sees the PLATFORM name on their bank statement
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  application_fee_amount: 200,
  transfer_data: {
    destination: 'acct_connected_id',
  },
});
```

## Correct

```typescript
// Customer sees the CONNECTED ACCOUNT name on their bank statement
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  application_fee_amount: 200,
  on_behalf_of: 'acct_connected_id',
  transfer_data: {
    destination: 'acct_connected_id',
  },
});
```
