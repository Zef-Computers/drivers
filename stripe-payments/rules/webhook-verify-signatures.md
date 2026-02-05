---
title: Always Verify Webhook Signatures with Raw Body
impact: HIGH
impactDescription: Without signature verification, attackers can forge webhook events and trigger unauthorized fulfillment
tags: webhooks, security, signature-verification
---

## Always Verify Webhook Signatures with Raw Body

Use `express.raw()` middleware for your webhook endpoint. JSON-parsed bodies will fail signature verification because the signature is computed over the raw bytes.

**Incorrect (using JSON-parsed body):**
```typescript
// Global JSON middleware breaks webhook verification!
app.use(express.json());

app.post('/webhook', (req, res) => {
  // req.body is already parsed JSON - signature verification will FAIL
  const event = stripe.webhooks.constructEvent(
    req.body, // Parsed object, not raw bytes!
    req.headers['stripe-signature'],
    webhookSecret
  );
});
```

**Correct (raw body for webhook route):**
```typescript
// Use raw body parser specifically for webhook route
app.post(
  '/webhook',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    let event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body, // Raw Buffer
        req.headers['stripe-signature'] as string,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err: any) {
      console.error('Webhook signature verification failed:', err.message);
      return res.status(400).send(`Webhook Error: ${err.message}`);
    }

    // Process event...
    res.json({ received: true });
  }
);

// JSON middleware for all other routes
app.use(express.json());
```

Reference: [Verify webhook signatures](https://docs.stripe.com/webhooks#verify-events)
