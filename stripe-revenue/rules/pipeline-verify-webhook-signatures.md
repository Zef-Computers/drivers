---
title: Always Verify Webhook Signatures
impact: HIGH
impactDescription: Unverified webhooks let attackers send fake events to your endpoint
tags: pipeline, webhooks, security, signatures
---

## Always Verify Webhook Signatures

Always verify the `stripe-signature` header using `stripe.webhooks.constructEvent()` before processing any webhook event. Without verification, an attacker can send fake events to your endpoint, triggering false fulfillment, data corruption, or unauthorized actions. Never skip verification, even in development or staging environments.

**Incorrect:**
```typescript
// No signature verification -- anyone can POST fake events
app.post('/webhooks/stripe', express.json(), async (req, res) => {
  const event = req.body; // Trusting the payload blindly
  if (event.type === 'charge.succeeded') {
    await fulfillOrder(event.data.object);
  }
  res.json({ received: true });
});
```

**Correct:**
```typescript
// Raw body required for signature verification
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        req.headers['stripe-signature']!,
        process.env.STRIPE_WEBHOOK_SECRET!,
      );
    } catch (err) {
      console.error('Webhook signature verification failed:', err);
      return res.status(400).send('Invalid signature');
    }

    if (event.type === 'charge.succeeded') {
      await fulfillOrder(event.data.object);
    }
    res.json({ received: true });
  },
);
```

Reference: [Check webhook signatures](https://docs.stripe.com/webhooks/signatures)
