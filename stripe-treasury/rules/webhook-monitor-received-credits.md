---
title: Always Handle treasury.received_credit.created
impact: HIGH
impactDescription: Missed incoming fund notifications leave your application balance display out of sync with actual funds
tags: webhook, received-credit, money-movement
---

## Always Handle treasury.received_credit.created

ReceivedCredits are push-based -- external parties send funds at any time without prior notification. You have no control over when they arrive. Always handle the `treasury.received_credit.created` webhook to update your application state in real time.

**Incorrect (poll for balance changes):**
```typescript
// Polling is unreliable -- you miss real-time updates
setInterval(async () => {
  const fa = await stripe.treasury.financialAccounts.retrieve(
    'fa_xxx', {}, { stripeAccount: 'acct_xxx' }
  );
  await updateDisplayBalance(fa.balance.cash.usd);
}, 60000); // Check every minute -- stale for up to 60 seconds
```

**Correct (webhook-driven updates):**
```typescript
app.post('/webhooks/treasury', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, req.headers['stripe-signature']!, process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.received_credit.created') {
    const credit = event.data.object as Stripe.Treasury.ReceivedCredit;

    if (credit.status === 'succeeded') {
      await updateUserBalance(credit.financial_account, credit.amount);
      await notifyUser(credit.financial_account, {
        type: 'funds_received',
        amount: credit.amount,
        network: credit.network,
        from: credit.received_payment_method_details?.us_bank_account?.bank_name,
      });
    }
  }

  res.json({ received: true });
});
```

Reference: [ReceivedCredit webhooks](https://docs.stripe.com/treasury/money-movement/financial-accounts/into/received-credits)
