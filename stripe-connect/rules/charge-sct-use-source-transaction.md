---
title: "Use source_transaction for SCT Transfers"
impact: "high"
impactDescription: "Transfers without source_transaction can fail if platform balance is insufficient, or create negative balance issues."
tags: ["stripe-connect", "charges", "sct", "transfers"]
---

When using Separate Charges and Transfers (SCT), always link transfers to a specific charge using `source_transaction`. This ensures transfers only process after the charge's funds are available, preventing negative balance issues and transfer failures.

## Incorrect

```typescript
// Transfer without source_transaction -- may fail if balance is insufficient
await stripe.transfers.create({
  amount: 7000,
  currency: 'usd',
  destination: 'acct_connected',
  transfer_group: `ORDER_${orderId}`,
});
```

## Correct

```typescript
// Transfer linked to specific charge -- waits for funds to be available
await stripe.transfers.create({
  amount: 7000,
  currency: 'usd',
  destination: 'acct_connected',
  transfer_group: `ORDER_${orderId}`,
  source_transaction: 'ch_xxx', // Specific charge ID
});
```
