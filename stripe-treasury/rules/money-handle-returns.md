---
title: Handle Outbound Payment Returns Even After Posting
impact: HIGH
impactDescription: ACH returns can happen up to 60 days after posting, causing unexpected balance changes
tags: money-movement, returns, ach, webhook
---

## Handle Outbound Payment Returns Even After Posting

An OutboundPayment in `posted` status can transition to `returned` days after posting. ACH returns have a 60-day window. Always handle the `returned` webhook and update your application state accordingly, even for transfers that appeared successful.

**Incorrect (treat posted as final):**
```typescript
if (event.type === 'treasury.outbound_payment.posted') {
  const payment = event.data.object;
  await markPaymentComplete(payment.id); // Dangerous: may be returned later
}
```

**Correct (handle returns as separate state):**
```typescript
if (event.type === 'treasury.outbound_payment.posted') {
  const payment = event.data.object;
  await markPaymentPosted(payment.id); // Mark as posted, not final
}

if (event.type === 'treasury.outbound_payment.returned') {
  const payment = event.data.object;
  const returnCode = payment.returned_details?.code;
  await markPaymentReturned(payment.id, returnCode);
  await notifyUserOfReturn(payment.id, returnCode);
  // Funds have been restored to the financial account
}
```

Reference: [OutboundPayment lifecycle](https://docs.stripe.com/treasury/money-movement/financial-accounts/out-of/outbound-payments#outbound-payment-lifecycle)
