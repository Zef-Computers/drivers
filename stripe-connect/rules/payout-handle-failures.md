---
title: "Handle Payout Failures with Recovery Flow"
impact: "high"
impactDescription: "Payout failures silently disable the external account. Without handling, all future payouts fail indefinitely."
tags: ["stripe-connect", "payouts", "failures", "webhooks"]
---

Always listen for `payout.failed` webhooks and implement a recovery flow. When a payout fails, Stripe automatically disables the external account. Notify the connected account, provide a way to update their bank information (via Account Link), and retry the payout after the account is updated.

## Incorrect

```typescript
// No payout failure handling -- failures go unnoticed
app.post('/webhooks/connect', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);
  // Only handling payment events, not payout failures
  if (event.type === 'payment_intent.succeeded') {
    await fulfillOrder(event.data.object);
  }
  res.json({ received: true });
});
```

## Correct

```typescript
// Handle payout failures with notification and recovery
app.post('/webhooks/connect', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  if (event.type === 'payout.failed') {
    const payout = event.data.object as Stripe.Payout;
    const accountId = event.account!;

    // Generate link for the user to update bank info
    const accountLink = await stripe.accountLinks.create({
      account: accountId,
      refresh_url: `https://example.com/update-bank/refresh?account=${accountId}`,
      return_url: `https://example.com/update-bank/complete?account=${accountId}`,
      type: 'account_update',
    });

    await notifyUser(accountId, {
      type: 'payout_failure',
      failureCode: payout.failure_code,
      updateUrl: accountLink.url,
    });
  }

  res.json({ received: true });
});
```
