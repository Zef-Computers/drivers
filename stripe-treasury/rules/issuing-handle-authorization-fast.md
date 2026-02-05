---
title: Respond to Authorization Webhooks Within 2 Seconds
impact: HIGH
impactDescription: Stripe auto-declines transactions if your webhook does not respond within the 2-second timeout
tags: issuing, authorization, webhook, performance
---

## Respond to Authorization Webhooks Within 2 Seconds

The `issuing_authorization.request` webhook is synchronous. Stripe waits exactly 2 seconds for your response. If you exceed this, Stripe applies the default timeout behavior (typically decline). Keep your handler fast -- avoid expensive database queries or external API calls in the critical path.

**Incorrect (slow handler with external calls):**
```typescript
app.post('/webhooks/issuing', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, req.headers['stripe-signature']!, secret);

  if (event.type === 'issuing_authorization.request') {
    const auth = event.data.object;

    // Slow: external API call in the critical path
    const fraudScore = await externalFraudService.check(auth.merchant_data);
    const userPrefs = await database.query('SELECT * FROM user_preferences WHERE ...'); // Slow query
    const budget = await accountingService.getRemainingBudget(auth.card.id);

    res.json({ approved: fraudScore < 0.8 && budget > auth.pending_request.amount });
  }
});
```

**Correct (fast handler with pre-cached data):**
```typescript
app.post('/webhooks/issuing', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, req.headers['stripe-signature']!, secret);

  if (event.type === 'issuing_authorization.request') {
    const auth = event.data.object;
    const amount = auth.pending_request?.amount ?? 0;

    // Fast: use in-memory cache or pre-computed values
    const cardLimits = await redis.get(`card-limits:${auth.card.id}`);
    const isBlocked = await redis.sismember('blocked-merchants', auth.merchant_data.network_id);

    const approved = !isBlocked && cardLimits && amount <= cardLimits.remaining;

    res.status(200).json({ approved });
    return;
  }

  res.json({ received: true });
});
```

Reference: [Real-time authorizations](https://docs.stripe.com/issuing/controls/real-time-authorizations)
