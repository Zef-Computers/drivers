---
title: Handle Async Payment Methods in Checkout
impact: HIGH
impactDescription: Bank transfers and vouchers complete asynchronously; ignoring this leaves orders stuck as unfulfilled
tags: checkout, async, bank-transfers, webhooks
---

## Handle Async Payment Methods in Checkout

When `checkout.session.completed` fires, check `payment_status`. For async methods (bank transfers, vouchers), the status will be `unpaid`. Listen for `checkout.session.async_payment_succeeded` to fulfill those orders.

**Incorrect (assuming all payments are immediate):**
```typescript
case 'checkout.session.completed':
  await fulfillOrder(session); // Breaks for bank transfers!
  break;
```

**Correct (check payment_status and handle async):**
```typescript
case 'checkout.session.completed': {
  const session = event.data.object;
  if (session.payment_status === 'paid') {
    await fulfillOrder(session);
  } else {
    await markOrderPending(session); // Async method - wait
  }
  break;
}
case 'checkout.session.async_payment_succeeded':
  await fulfillOrder(event.data.object);
  break;
case 'checkout.session.async_payment_failed':
  await notifyPaymentFailed(event.data.object);
  break;
```

Reference: [Async payment methods](https://docs.stripe.com/payments/checkout/fulfill-orders#async-payment-methods)
