---
title: "Validate Fee Amount Is Less Than Charge Amount"
impact: "high"
impactDescription: "Setting application_fee_amount >= charge amount causes an API error and the payment fails."
tags: ["stripe-connect", "fees", "validation"]
---

Always validate that `application_fee_amount` is a positive integer strictly less than the charge amount. The fee must be in the smallest currency unit (cents for USD). Implement a validation function to prevent edge cases.

## Incorrect

```typescript
// No validation -- fee could exceed charge amount
const fee = calculateFee(orderAmount);
const paymentIntent = await stripe.paymentIntents.create({
  amount: orderAmount,
  currency: 'usd',
  application_fee_amount: fee, // Could be >= orderAmount
  transfer_data: { destination: 'acct_seller' },
});
```

## Correct

```typescript
// Validate fee before creating payment
function safeApplicationFee(chargeAmount: number, feePercentage: number): number {
  const calculated = Math.round(chargeAmount * feePercentage);
  return Math.min(calculated, chargeAmount - 1); // Always less than charge
}

const fee = safeApplicationFee(orderAmount, 0.10);
const paymentIntent = await stripe.paymentIntents.create({
  amount: orderAmount,
  currency: 'usd',
  application_fee_amount: fee,
  transfer_data: { destination: 'acct_seller' },
});
```
