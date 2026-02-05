---
title: Make Webhook Handlers Idempotent
impact: HIGH
impactDescription: Stripe retries webhooks on failure; non-idempotent handlers can double-fulfill orders or send duplicate emails
tags: webhooks, idempotency, fulfillment, reliability
---

## Make Webhook Handlers Idempotent

Stripe may deliver the same webhook event multiple times (retries, network issues). Always check if you have already processed an event before taking action.

**Incorrect (no idempotency check):**
```typescript
case 'checkout.session.completed': {
  const session = event.data.object;
  await createOrder(session);     // Duplicate orders on retry!
  await sendConfirmation(session); // Duplicate emails on retry!
  break;
}
```

**Correct (idempotency check before processing):**
```typescript
case 'checkout.session.completed': {
  const session = event.data.object;

  // Check if already processed
  const existingOrder = await db.orders.findBySessionId(session.id);
  if (existingOrder?.fulfilled) {
    console.log(`Already fulfilled session ${session.id}, skipping`);
    break;
  }

  await createOrder(session);
  await db.orders.markFulfilled(session.id);
  await sendConfirmation(session);
  break;
}
```

Reference: [Handle duplicate events](https://docs.stripe.com/webhooks#handle-duplicate-events)
