---
title: "Prefer Destination Charges for Most Marketplaces"
impact: "high"
impactDescription: "Using SCT when destination charges suffice adds unnecessary complexity for single-recipient scenarios."
tags: ["stripe-connect", "charges", "destination"]
---

Default to destination charges for simple marketplace flows where each payment goes to a single connected account. Only use Separate Charges and Transfers (SCT) when you need multi-party splits, deferred transfers, or the destination is not known at charge time. Direct charges are best for Standard accounts where the connected account is the merchant of record.

## Incorrect

```typescript
// Using SCT for a simple single-recipient marketplace
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_group: `ORDER_${orderId}`,
});

// Later, manually transfer to a single seller
await stripe.transfers.create({
  amount: 8500,
  currency: 'usd',
  destination: 'acct_seller',
  transfer_group: `ORDER_${orderId}`,
});
```

## Correct

```typescript
// Destination charge for single-recipient marketplace
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 1500,
  transfer_data: {
    destination: 'acct_seller',
  },
});
```
