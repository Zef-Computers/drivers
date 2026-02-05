---
title: Always Verify Webhook Signatures
impact: HIGH
impactDescription: Without signature verification, attackers can send forged webhook events to grant free access, cancel subscriptions, or manipulate billing state
tags: webhook, security, verification, production
---

## Always Verify Webhook Signatures

Always use `stripe.webhooks.constructEvent()` with the raw request body and webhook signing secret to verify event authenticity. Never parse webhook payloads without signature verification.

**Incorrect (no signature verification):**
```typescript
app.post('/webhooks', express.json(), async (req, res) => {
  // INSECURE - anyone can POST fake events to this endpoint
  const event = req.body;
  if (event.type === 'invoice.paid') {
    await grantAccess(event.data.object.customer); // Attacker can forge this
  }
  res.json({ received: true });
});
```

**Correct (verified signature):**
```typescript
// Use raw body - express.json() breaks signature verification
app.post('/webhooks', express.raw({ type: 'application/json' }), async (req, res) => {
  let event;
  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      req.headers['stripe-signature']!,
      process.env.STRIPE_WEBHOOK_SECRET!,
    );
  } catch (err) {
    console.error('Webhook signature verification failed:', err.message);
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  // Event is verified - safe to process
  if (event.type === 'invoice.paid') {
    await grantAccess(event.data.object.customer);
  }
  res.json({ received: true });
});
```

Reference: [Verify webhook signatures](https://docs.stripe.com/webhooks#verify-official-libraries)
