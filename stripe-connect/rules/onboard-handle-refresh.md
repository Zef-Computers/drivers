---
title: "Implement refresh_url for Expired Account Links"
impact: "high"
impactDescription: "Without a refresh handler, users see an error page with no way to continue onboarding when links expire."
tags: ["stripe-connect", "onboarding", "account-links"]
---

Account Link URLs are single-use and expire within minutes. Always implement a `refresh_url` handler that creates a new Account Link with identical parameters and redirects. Never store Account Link URLs for later use. Generate them on-demand just before redirecting.

## Incorrect

```typescript
// Storing the account link URL for later -- it will expire
const accountLink = await stripe.accountLinks.create({
  account: accountId,
  refresh_url: 'https://example.com/error', // Generic error page
  return_url: 'https://example.com/return',
  type: 'account_onboarding',
});
await db.saveOnboardingUrl(accountId, accountLink.url); // WRONG
```

## Correct

```typescript
// Refresh handler creates a new Account Link and redirects
app.get('/onboarding/refresh', async (req, res) => {
  const accountId = req.query.accountId as string;

  const accountLink = await stripe.accountLinks.create({
    account: accountId,
    refresh_url: `https://example.com/onboarding/refresh?accountId=${accountId}`,
    return_url: `https://example.com/onboarding/complete?accountId=${accountId}`,
    type: 'account_onboarding',
    collection_options: { fields: 'eventually_due' },
  });

  res.redirect(303, accountLink.url);
});
```
