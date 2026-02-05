---
title: Listen for Feature Status Updates Instead of Polling
impact: MEDIUM
impactDescription: Polling for feature activation wastes API calls and delays detection of status changes by minutes
tags: webhook, features, financial-account
---

## Listen for Feature Status Updates Instead of Polling

Feature activation depends on connected account onboarding completion. Use the `treasury.financial_account.features_status_updated` webhook to detect when features become active or restricted, rather than polling the API.

**Incorrect (polling for feature activation):**
```typescript
async function waitForFeature(faId: string, stripeAccount: string) {
  for (let i = 0; i < 60; i++) {
    const fa = await stripe.treasury.financialAccounts.retrieve(
      faId, { expand: ['features'] }, { stripeAccount }
    );
    if (fa.features?.financial_addresses?.aba?.status === 'active') {
      return fa;
    }
    await new Promise(r => setTimeout(r, 5000)); // 5 seconds between polls
  }
  throw new Error('Feature activation timed out');
}
```

**Correct (webhook-driven detection):**
```typescript
app.post('/webhooks/treasury', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, req.headers['stripe-signature']!, process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.financial_account.features_status_updated') {
    const fa = event.data.object as Stripe.Treasury.FinancialAccount;

    if (fa.features?.financial_addresses?.aba?.status === 'active') {
      const fullFa = await stripe.treasury.financialAccounts.retrieve(
        fa.id, { expand: ['financial_addresses'] }, { stripeAccount: 'acct_xxx' }
      );
      await storeFinancialAddress(fullFa.financial_addresses);
    }

    if (fa.features?.card_issuing?.status === 'active') {
      await enableCardIssuingInUI(fa.id);
    }
  }

  res.json({ received: true });
});
```

Reference: [Feature status webhooks](https://docs.stripe.com/treasury/financial-accounts/features#webhooks)
