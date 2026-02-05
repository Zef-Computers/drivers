---
title: Handle All PaymentIntent Statuses
impact: HIGH
impactDescription: Ignoring statuses like processing or requires_action causes payments to stall or orders to go unfulfilled
tags: payment-intents, lifecycle, status
---

## Handle All PaymentIntent Statuses

Always handle every possible PaymentIntent status. Async payment methods (bank debits, vouchers) stay in `processing`. 3DS-required payments enter `requires_action`.

**Incorrect (only checking succeeded):**
```typescript
if (paymentIntent.status === 'succeeded') {
  fulfillOrder();
}
// What about processing? requires_action? requires_payment_method?
```

**Correct (handle all statuses):**
```typescript
switch (paymentIntent.status) {
  case 'succeeded':
    await fulfillOrder(paymentIntent.metadata.order_id);
    break;
  case 'processing':
    // Async method (bank debit) - wait for webhook
    await markOrderPending(paymentIntent.metadata.order_id);
    break;
  case 'requires_action':
    // 3DS or redirect needed - client must handle
    break;
  case 'requires_payment_method':
    // Payment failed - notify customer
    await notifyPaymentFailed(paymentIntent.metadata.order_id);
    break;
  case 'requires_capture':
    // Manual capture flow - capture when ready
    break;
  case 'canceled':
    // No action needed
    break;
}
```

Reference: [PaymentIntent statuses](https://docs.stripe.com/payments/paymentintents/lifecycle)
