---
title: Request All Needed Features at Creation Time
impact: HIGH
impactDescription: Features requested later require re-activation and delay account readiness by days
tags: financial-account, features, setup
---

## Request All Needed Features at Creation Time

Request every feature you will need when creating the financial account. Features go through an activation lifecycle (pending -> active) tied to connected account onboarding. Adding features later restarts this process, delaying when the account becomes fully operational.

**Incorrect (minimal creation, add features later):**
```typescript
const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {},
  },
  { stripeAccount: account.id }
);

// Days later, realize you need outbound payments...
await stripe.treasury.financialAccounts.updateFeatures(
  fa.id,
  { outbound_payments: { ach: { requested: true } } },
  { stripeAccount: account.id }
);
```

**Correct (request all features upfront):**
```typescript
const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      card_issuing: { requested: true },
      deposit_insurance: { requested: true },
      financial_addresses: { aba: { requested: true } },
      inbound_transfers: { ach: { requested: true } },
      intra_stripe_flows: { requested: true },
      outbound_payments: {
        ach: { requested: true },
        us_domestic_wire: { requested: true },
      },
      outbound_transfers: {
        ach: { requested: true },
        us_domestic_wire: { requested: true },
      },
    },
  },
  { stripeAccount: account.id }
);
```

Reference: [Financial account features](https://docs.stripe.com/treasury/financial-accounts/features)
