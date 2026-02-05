---
title: "Set Up a Dedicated Connect Webhook Endpoint"
impact: "high"
impactDescription: "Using only a standard webhook endpoint misses all events from connected accounts."
tags: ["stripe-connect", "webhooks", "setup"]
---

Set up a separate Connect webhook endpoint in the Stripe Dashboard with "Events on Connected accounts" enabled. Standard webhook endpoints only receive events for your platform account. Connect webhooks receive events from all connected accounts, including `account.updated`, `payout.failed`, `payment_intent.succeeded` on connected accounts, and `account.application.deauthorized`.

## Incorrect

```typescript
// Only a standard webhook endpoint -- misses connected account events
app.post('/webhooks', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, sig,
    process.env.WEBHOOK_SECRET!, // Standard webhook secret
  );
  // Will never receive account.updated or payout events for connected accounts
});
```

## Correct

```typescript
// Dedicated Connect webhook endpoint
app.post('/webhooks/connect', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, sig,
    process.env.CONNECT_WEBHOOK_SECRET!, // Separate Connect webhook secret
  );

  // event.account contains the connected account ID
  const connectedAccountId = event.account;

  switch (event.type) {
    case 'account.updated':
    case 'account.application.deauthorized':
    case 'payout.paid':
    case 'payout.failed':
    case 'application_fee.created':
      // Handle connected account events
      break;
  }

  res.json({ received: true });
});
// Dashboard: Create webhook with "Events on Connected accounts" selected
```
