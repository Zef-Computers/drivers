---
title: Process Webhook Events Idempotently
impact: HIGH
impactDescription: Without idempotency, retried webhooks create duplicate records and incorrect financial totals
tags: pipeline, webhooks, idempotency, data-sync
---

## Process Webhook Events Idempotently

Stripe retries failed webhook deliveries with exponential backoff for up to 72 hours. Your webhook handler must be idempotent -- processing the same event twice should produce the same result. Store processed event IDs and check before processing. Use database transactions and upserts (`ON CONFLICT DO UPDATE`) instead of plain inserts.

**Incorrect:**
```typescript
// No idempotency check -- duplicate events create duplicate records
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, req.headers['stripe-signature']!, webhookSecret,
  );

  if (event.type === 'charge.succeeded') {
    const charge = event.data.object;
    // Plain INSERT -- duplicate event = duplicate row
    await db.query(
      'INSERT INTO charges (id, amount, status) VALUES ($1, $2, $3)',
      [charge.id, charge.amount, charge.status],
    );
  }
  res.json({ received: true });
});
```

**Correct:**
```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, req.headers['stripe-signature']!, webhookSecret,
  );

  // Check if already processed
  const exists = await db.query(
    'SELECT 1 FROM processed_events WHERE event_id = $1',
    [event.id],
  );
  if (exists.rows.length > 0) {
    return res.json({ received: true }); // Already handled
  }

  await db.query('BEGIN');
  try {
    await db.query(
      'INSERT INTO processed_events (event_id, type) VALUES ($1, $2)',
      [event.id, event.type],
    );

    if (event.type === 'charge.succeeded') {
      const charge = event.data.object;
      await db.query(`
        INSERT INTO charges (id, amount, status, created_at)
        VALUES ($1, $2, $3, $4)
        ON CONFLICT (id) DO UPDATE SET
          status = EXCLUDED.status, updated_at = NOW()
      `, [charge.id, charge.amount, charge.status, new Date(charge.created * 1000)]);
    }

    await db.query('COMMIT');
  } catch (error) {
    await db.query('ROLLBACK');
    throw error;
  }
  res.json({ received: true });
});
```

Reference: [Webhook best practices](https://docs.stripe.com/webhooks/best-practices)
