---
title: "Verify charges_enabled Before Processing Payments"
impact: "high"
impactDescription: "Attempting charges on accounts that haven't completed onboarding causes API errors and failed payments."
tags: ["stripe-connect", "onboarding", "capabilities", "verification"]
---

Always check `charges_enabled` and `payouts_enabled` on the account object before creating charges or payouts. Never assume onboarding is complete just because the user returned from the Account Link. Users can click "Save for later" and return without completing onboarding.

## Incorrect

```typescript
// Assuming the account is ready because the user returned from onboarding
app.get('/onboarding/complete', async (req, res) => {
  const { accountId } = req.query;
  // Immediately start creating charges -- WRONG
  await startAcceptingPayments(accountId);
  res.redirect('/dashboard');
});
```

## Correct

```typescript
// Always verify account status after onboarding return
app.get('/onboarding/complete', async (req, res) => {
  const { accountId } = req.query;
  const account = await stripe.accounts.retrieve(accountId as string);

  if (account.charges_enabled && account.payouts_enabled) {
    await markAccountAsReady(accountId as string);
    res.redirect('/dashboard?onboarding=complete');
  } else if (account.requirements?.currently_due?.length === 0) {
    res.redirect('/dashboard?onboarding=pending');
  } else {
    res.redirect(`/onboarding?accountId=${accountId}&status=incomplete`);
  }
});
```
