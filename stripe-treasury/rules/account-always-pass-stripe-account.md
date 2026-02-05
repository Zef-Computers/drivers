---
title: Always Pass stripeAccount Header for Connected Account Operations
impact: HIGH
impactDescription: Omitting stripeAccount creates resources on the platform account instead of the connected account
tags: financial-account, connected-account, setup
---

## Always Pass stripeAccount Header for Connected Account Operations

Financial accounts belong to connected accounts. Every Treasury API call must include `{ stripeAccount: 'acct_xxx' }`. Forgetting this creates the financial account on the platform itself, which is almost never the intended behavior.

**Incorrect (missing stripeAccount):**
```typescript
// This creates the financial account on the PLATFORM, not the connected account
const fa = await stripe.treasury.financialAccounts.create({
  supported_currencies: ['usd'],
  features: { card_issuing: { requested: true } },
});
```

**Correct (pass stripeAccount):**
```typescript
const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: { card_issuing: { requested: true } },
  },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Making API calls for connected accounts](https://docs.stripe.com/connect/authentication)
