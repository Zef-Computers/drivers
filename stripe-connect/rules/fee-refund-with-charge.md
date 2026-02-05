---
title: "Refund Application Fee on Full Charge Refunds"
impact: "medium"
impactDescription: "Platform keeps revenue from a fully refunded transaction, creating accounting inconsistencies and potential disputes."
tags: ["stripe-connect", "fees", "refunds"]
---

When fully refunding a charge, set `refund_application_fee: true` to also refund the platform's application fee. Keeping the fee on a fully refunded transaction creates accounting issues and may violate marketplace policies.

## Incorrect

```typescript
// Refunding charge but keeping the application fee
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  // application fee NOT refunded -- platform keeps revenue from a reversed sale
});
```

## Correct

```typescript
// Full refund: also refund the application fee
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  refund_application_fee: true,
  reverse_transfer: true,
});

// Partial refund: proportional fee refund happens automatically
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: 5000,
  refund_application_fee: true,
});
```
