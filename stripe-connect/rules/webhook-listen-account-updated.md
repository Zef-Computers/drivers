---
title: "Always Monitor account.updated Events"
impact: "high"
impactDescription: "Missing account.updated events means you won't know when onboarding completes, requirements change, or accounts become disabled."
tags: ["stripe-connect", "webhooks", "account-updated"]
---

The `account.updated` webhook is the most critical Connect event. Listen for it to detect onboarding completion (`charges_enabled` / `payouts_enabled` changes), new requirements, verification errors, and approaching deadlines. Set up a dedicated Connect webhook endpoint with "Events on Connected accounts" enabled.

## Incorrect

```typescript
// Only checking account status via polling or on user return
app.get('/check-status/:accountId', async (req, res) => {
  const account = await stripe.accounts.retrieve(req.params.accountId);
  res.json({ ready: account.charges_enabled });
});
// Misses real-time status changes, new requirements, errors
```

## Correct

```typescript
// Webhook handler for account.updated
app.post('/webhooks/connect', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);

  if (event.type === 'account.updated') {
    const account = event.data.object as Stripe.Account;
    const accountId = event.account!;

    // Onboarding completed
    if (account.charges_enabled && account.payouts_enabled) {
      await markAccountAsReady(accountId);
    }

    // New requirements appeared
    if (account.requirements?.currently_due?.length) {
      await notifyNewRequirements(accountId, account.requirements.currently_due);
    }

    // Verification errors
    if (account.requirements?.errors?.length) {
      await handleVerificationErrors(accountId, account.requirements.errors);
    }

    // Approaching deadline
    if (account.requirements?.current_deadline) {
      const deadline = new Date(account.requirements.current_deadline * 1000);
      await scheduleReminder(accountId, deadline);
    }
  }

  res.json({ received: true });
});
```
