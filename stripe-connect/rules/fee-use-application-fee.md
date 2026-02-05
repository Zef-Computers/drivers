---
title: "Prefer application_fee_amount Over transfer_data.amount"
impact: "medium"
impactDescription: "Using transfer_data.amount does not create an Application Fee object, making fee tracking and refunds harder."
tags: ["stripe-connect", "fees", "application-fee", "destination"]
---

For destination charges, prefer `application_fee_amount` over `transfer_data.amount`. The application fee creates a trackable `Application Fee` object (`fee_xxx`) that appears in fee reports, supports partial refunds, and can be monitored via webhooks. The transfer amount method does not create this object.

## Incorrect

```typescript
// Using transfer_data.amount -- no Application Fee object created
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_data: {
    amount: 8500, // $85 to seller, platform keeps $15 minus Stripe fees
    destination: 'acct_seller',
  },
});
// No fee_xxx object for tracking or refunds
```

## Correct

```typescript
// Using application_fee_amount -- creates trackable Application Fee
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 1500, // $15 platform fee
  transfer_data: {
    destination: 'acct_seller', // Seller gets $85
  },
});
// Creates fee_xxx object: trackable, refundable, appears in reports
```
