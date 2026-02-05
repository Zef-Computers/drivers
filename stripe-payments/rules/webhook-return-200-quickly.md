---
title: Return 200 Quickly from Webhook Handlers
impact: MEDIUM
impactDescription: Slow webhook responses trigger Stripe retries and can lead to duplicate processing
tags: webhooks, performance, reliability
---

## Return 200 Quickly from Webhook Handlers

Return a 200 response immediately after receiving the event. Process long-running tasks (email, shipping, database writes) asynchronously. Stripe times out after 20 seconds and retries.

**Incorrect (synchronous heavy processing):**
```typescript
app.post('/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  // These can take 10+ seconds - Stripe may timeout and retry!
  await createOrder(event.data.object);
  await generateInvoicePDF(event.data.object);
  await sendEmail(event.data.object);
  await updateInventory(event.data.object);

  res.json({ received: true });
});
```

**Correct (acknowledge quickly, process async):**
```typescript
app.post('/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  // Acknowledge immediately
  res.json({ received: true });

  // Process asynchronously (queue, background job, etc.)
  await jobQueue.add('process-webhook', {
    eventId: event.id,
    eventType: event.type,
    data: event.data.object,
  });
});
```

Reference: [Best practices for webhooks](https://docs.stripe.com/webhooks#best-practices)
