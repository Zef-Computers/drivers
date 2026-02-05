---
title: "Use Webhooks, Not Return URL, to Confirm Onboarding"
impact: "high"
impactDescription: "Relying on return URL alone misses cases where the user clicks 'Save for later' or the redirect fails, leaving incomplete accounts marked as active."
tags: ["stripe-connect", "onboarding", "webhooks", "verification"]
---

Never rely solely on the `return_url` redirect to confirm onboarding completion. Always use the `account.updated` webhook as the source of truth. The return URL fires when the user finishes OR clicks "Save for later" -- it does not distinguish between the two. The webhook provides the actual `charges_enabled` and `payouts_enabled` status.

## Incorrect

```typescript
// Marking account as complete on return -- user might not be done
app.get('/onboarding/return', async (req, res) => {
  const { accountId } = req.query;
  await db.connectedAccounts.updateStatus(accountId as string, 'active'); // WRONG
  res.redirect('/dashboard');
});
```

## Correct

```typescript
// Return URL: check status but don't trust it blindly
app.get('/onboarding/return', async (req, res) => {
  const { accountId } = req.query;
  const account = await stripe.accounts.retrieve(accountId as string);

  if (account.charges_enabled && account.payouts_enabled) {
    res.redirect('/dashboard?status=complete');
  } else {
    res.redirect(`/onboarding/pending?accountId=${accountId}`);
  }
});

// Webhook: authoritative source for onboarding status
// (in your Connect webhook handler)
case 'account.updated': {
  const account = event.data.object as Stripe.Account;
  if (account.charges_enabled && account.payouts_enabled) {
    await db.connectedAccounts.updateStatus(event.account!, 'active');
  }
  break;
}
```
