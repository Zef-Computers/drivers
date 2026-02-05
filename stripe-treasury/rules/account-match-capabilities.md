---
title: Match Connected Account Capabilities to Financial Account Features
impact: HIGH
impactDescription: Mismatched capabilities cause features to remain stuck in pending status indefinitely
tags: financial-account, connected-account, capabilities
---

## Match Connected Account Capabilities to Financial Account Features

If you request `card_issuing` on the financial account, the connected account must also have `card_issuing` capability requested. Mismatches cause the feature to remain in `pending` with `capability_not_requested` status detail.

**Incorrect (missing capability on connected account):**
```typescript
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  capabilities: {
    treasury: { requested: true },
    // Missing: card_issuing capability
  },
});

const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      card_issuing: { requested: true }, // Will stay pending forever
    },
  },
  { stripeAccount: account.id }
);
```

**Correct (capabilities match features):**
```typescript
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  capabilities: {
    treasury: { requested: true },
    card_issuing: { requested: true },
  },
});

const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      card_issuing: { requested: true },
    },
  },
  { stripeAccount: account.id }
);
```

Reference: [Treasury prerequisites](https://docs.stripe.com/treasury/financial-accounts#prerequisites)
