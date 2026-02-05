---
title: Run Nightly Batch Reconciliation Alongside Webhooks
impact: HIGH
impactDescription: Webhooks alone can miss events during downtime, creating gaps in your financial data
tags: pipeline, reconciliation, webhooks, batch, reliability
---

## Run Nightly Batch Reconciliation Alongside Webhooks

Never rely solely on webhooks for financial data sync. Network issues, endpoint downtime, and dropped events after 72 hours of retries can create gaps in your data. Run a nightly batch job that fetches data directly from the Stripe API and fills in anything the webhooks missed. This hybrid approach ensures data completeness.

**Incorrect:**
```typescript
// Webhook-only sync -- gaps when endpoint is down
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(/* ... */);
  await processEvent(event);
  res.json({ received: true });
});
// If the endpoint is down for 3 days, those events are lost forever
```

**Correct:**
```typescript
// Webhooks for real-time sync
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(/* ... */);
  await processEvent(event);
  res.json({ received: true });
});

// Nightly batch for gap detection and fill
async function nightlyReconciliation(): Promise<void> {
  const yesterday = new Date();
  yesterday.setDate(yesterday.getDate() - 1);
  yesterday.setHours(0, 0, 0, 0);

  const today = new Date();
  today.setHours(0, 0, 0, 0);

  for await (const charge of stripe.charges.list({
    created: {
      gte: Math.floor(yesterday.getTime() / 1000),
      lt: Math.floor(today.getTime() / 1000),
    },
    limit: 100,
  })) {
    const exists = await db.query(
      'SELECT 1 FROM charges WHERE id = $1', [charge.id],
    );
    if (exists.rows.length === 0) {
      console.warn(`Missing charge from webhooks: ${charge.id}`);
      await upsertCharge(charge);
    }
  }
}
```

Reference: [Webhook best practices](https://docs.stripe.com/webhooks/best-practices)
