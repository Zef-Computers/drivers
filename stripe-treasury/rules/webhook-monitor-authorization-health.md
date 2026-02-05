---
title: Monitor Authorization Webhook Health via Created Events
impact: HIGH
impactDescription: Silent webhook failures cause all card transactions to be auto-declined without any visibility
tags: webhook, issuing, authorization, monitoring
---

## Monitor Authorization Webhook Health via Created Events

The `issuing_authorization.request` webhook can fail silently (timeout, error). Monitor `issuing_authorization.created` events to detect webhook failures by checking the `request_history` for `webhook_error` or `webhook_timeout` reasons.

**Incorrect (only handle the request webhook):**
```typescript
// Only handling the synchronous webhook -- no visibility into failures
app.post('/webhooks/issuing', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  if (event.type === 'issuing_authorization.request') {
    res.json({ approved: true });
  }
});
```

**Correct (also monitor created events for health):**
```typescript
app.post('/webhooks/issuing', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  if (event.type === 'issuing_authorization.request') {
    const auth = event.data.object;
    const approved = await shouldApprove(auth);
    res.status(200).json({ approved });
    return;
  }

  if (event.type === 'issuing_authorization.created') {
    const auth = event.data.object as Stripe.Issuing.Authorization;

    for (const history of auth.request_history ?? []) {
      if (history.reason === 'webhook_error') {
        await alertEngineering('Issuing webhook error', {
          authId: auth.id,
          message: history.reason_message,
        });
      }
      if (history.reason === 'webhook_timeout') {
        await alertEngineering('Issuing webhook timeout', {
          authId: auth.id,
        });
      }
    }
  }

  res.json({ received: true });
});
```

Reference: [Authorization request history](https://docs.stripe.com/issuing/controls/real-time-authorizations#monitoring)
