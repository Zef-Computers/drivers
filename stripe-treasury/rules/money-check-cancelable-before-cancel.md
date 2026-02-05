---
title: Check cancelable Flag Before Attempting Cancellation
impact: MEDIUM
impactDescription: Cancellation attempts after network submission fail with an error, confusing error handling logic
tags: money-movement, cancellation, outbound-payment
---

## Check cancelable Flag Before Attempting Cancellation

The cancellation window for outbound payments and transfers is very short. Once submitted to the ACH or wire network, `cancelable` becomes `false`. Always check this flag before attempting cancellation.

**Incorrect (cancel without checking):**
```typescript
// This will throw if the payment has already been submitted to the network
await stripe.treasury.outboundPayments.cancel(
  'obp_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (check cancelable first):**
```typescript
const payment = await stripe.treasury.outboundPayments.retrieve(
  'obp_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

if (payment.cancelable) {
  await stripe.treasury.outboundPayments.cancel(
    'obp_xxx',
    {},
    { stripeAccount: 'acct_xxx' }
  );
} else {
  console.log('Payment already submitted to network, cannot cancel');
  // Consider waiting for posted status and then handling manually
}
```

Reference: [Cancel an OutboundPayment](https://docs.stripe.com/api/treasury/outbound_payments/cancel)
