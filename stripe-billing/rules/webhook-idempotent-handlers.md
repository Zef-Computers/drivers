---
title: Make Webhook Handlers Idempotent
impact: HIGH
impactDescription: Stripe may deliver the same event multiple times; non-idempotent handlers can double-provision access, send duplicate emails, or corrupt state
tags: webhook, idempotency, reliability, production
---

## Make Webhook Handlers Idempotent

Design webhook handlers to produce the same result when processing the same event multiple times. Stripe guarantees at-least-once delivery, meaning events can be delivered more than once. Use the event ID for deduplication and design state transitions to be safe on re-execution.

**Incorrect (not idempotent - duplicates on redelivery):**
```typescript
case 'invoice.paid':
  // Adds credit every time the event is received
  await addCredits(invoice.customer, 100);
  // Sends email on every redelivery
  await sendPaymentConfirmation(invoice.customer);
  break;
```

**Correct (idempotent with deduplication):**
```typescript
case 'invoice.paid':
  // Check if we already processed this event
  const processed = await db.processedEvents.findOne({ eventId: event.id });
  if (processed) {
    return res.json({ received: true }); // Already handled
  }

  // Use upsert/set operations instead of increment
  await db.subscriptions.upsert({
    where: { customerId: invoice.customer },
    update: { status: 'active', paidThrough: invoice.period_end },
    create: { customerId: invoice.customer, status: 'active', paidThrough: invoice.period_end },
  });

  // Record that we processed this event
  await db.processedEvents.create({ eventId: event.id, processedAt: new Date() });

  await sendPaymentConfirmation(invoice.customer);
  break;
```

Reference: [Handle duplicate events](https://docs.stripe.com/webhooks#handle-duplicate-events)
