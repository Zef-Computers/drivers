---
title: Use Webhooks for Fulfillment, Not Success URLs
impact: HIGH
impactDescription: Relying on success URL redirects for fulfillment causes lost orders when customers close their browser
tags: checkout, webhooks, fulfillment, reliability
---

## Use Webhooks for Fulfillment, Not Success URLs

Never rely on the success URL redirect to trigger order fulfillment. Customers may close their browser before the redirect completes. Always use webhooks as the primary fulfillment trigger.

**Incorrect (fulfilling on success page load):**
```typescript
// Client-side success page
const sessionId = new URLSearchParams(window.location.search).get('session_id');
await fetch(`/api/fulfill-order?session_id=${sessionId}`); // Customer may never reach this!
```

**Correct (webhook-driven fulfillment):**
```typescript
app.post('/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'],
    process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object;
    if (session.payment_status === 'paid') {
      await fulfillOrder(session);
    }
  }

  res.json({ received: true });
});
```

Reference: [Fulfill your orders](https://docs.stripe.com/payments/checkout/fulfill-orders)
