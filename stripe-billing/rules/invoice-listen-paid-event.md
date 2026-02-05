---
title: Use invoice.paid Webhook for Payment Confirmation
impact: HIGH
impactDescription: Using payment_intent.succeeded misses subscription invoice context and does not account for $0 invoices, credits, or out-of-band payments
tags: invoice, webhook, fulfillment, payment
---

## Use invoice.paid Webhook for Payment Confirmation

For subscription billing, listen to `invoice.paid` instead of `payment_intent.succeeded`. The invoice event includes subscription context, handles $0 invoices (credits, trials), and fires for out-of-band payments. It is the authoritative signal that a billing period is paid.

**Incorrect (payment_intent.succeeded for subscriptions):**
```typescript
case 'payment_intent.succeeded':
  // Misses $0 invoices, credit-only payments, and out-of-band payments
  // No subscription context - must look up separately
  const pi = event.data.object;
  await grantAccess(pi.customer); // Which subscription? Which period?
  break;
```

**Correct (invoice.paid with subscription context):**
```typescript
case 'invoice.paid':
  const invoice = event.data.object;
  await recordPayment({
    customerId: invoice.customer as string,
    subscriptionId: invoice.subscription as string,
    amount: invoice.amount_paid,
    periodEnd: invoice.period_end,
    invoiceId: invoice.id,
  });
  // Extend access through the paid period
  await extendAccess(invoice.customer, invoice.period_end);
  break;
```

Reference: [Subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks)
