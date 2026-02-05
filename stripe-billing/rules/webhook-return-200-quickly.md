---
title: Return 200 Before Long-Running Work
impact: HIGH
impactDescription: If your webhook handler takes too long, Stripe marks the delivery as failed and retries, causing duplicate processing and eventual endpoint disabling
tags: webhook, performance, reliability, timeout
---

## Return 200 Before Long-Running Work

Return a 200 response to Stripe immediately after receiving and verifying the webhook event. Perform any long-running processing (database updates, email sending, external API calls) asynchronously. Stripe expects a response within 20 seconds and retries on timeout.

**Incorrect (blocking on long operations):**
```typescript
app.post('/webhooks', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  // These operations may take 10+ seconds
  await updateDatabase(event);          // 2-3 seconds
  await syncToExternalCRM(event);       // 5-10 seconds
  await sendCustomerEmail(event);       // 2-3 seconds
  await regenerateEntitlementCache(event); // 3-5 seconds

  res.json({ received: true }); // May timeout before reaching here
});
```

**Correct (acknowledge immediately, process async):**
```typescript
app.post('/webhooks', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  // Queue for async processing
  await eventQueue.add('stripe-webhook', {
    eventId: event.id,
    type: event.type,
    data: event.data,
  });

  // Return immediately
  res.json({ received: true });
});

// Process asynchronously in a worker
eventQueue.process('stripe-webhook', async (job) => {
  const { eventId, type, data } = job.data;
  // All the slow work happens here, outside the HTTP request
  await updateDatabase(type, data);
  await syncToExternalCRM(type, data);
  await sendCustomerEmail(type, data);
});
```

Reference: [Webhook best practices](https://docs.stripe.com/webhooks#best-practices)
