---
title: "Reverse Transfers When Refunding"
impact: "high"
impactDescription: "Platform absorbs the full refund cost without recovering from connected accounts."
tags: ["stripe-connect", "charges", "refunds", "transfers"]
---

When refunding destination charges, always set `reverse_transfer: true` to recover funds from the connected account. For SCT, manually reverse each transfer. Without reversal, the platform absorbs the entire refund cost while the connected account keeps the funds.

## Incorrect

```typescript
// Destination charge refund without transfer reversal
// Platform loses the full refund amount
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
});
```

## Correct

```typescript
// Destination charge: reverse transfer and refund fee
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  reverse_transfer: true,
  refund_application_fee: true,
});

// SCT: refund charge, then reverse each transfer separately
await stripe.refunds.create({ payment_intent: 'pi_xxx' });
await stripe.transfers.createReversal('tr_restaurant', { amount: 3500 });
await stripe.transfers.createReversal('tr_driver', { amount: 800 });
```
