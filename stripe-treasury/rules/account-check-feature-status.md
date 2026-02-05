---
title: Verify Features Are Active Before Using Them
impact: HIGH
impactDescription: Calling APIs on pending or restricted features causes silent failures or errors
tags: financial-account, features, activation
---

## Verify Features Are Active Before Using Them

Features transition through pending -> active -> restricted states. Always check that a feature is `active` before using the capability it provides. Features require explicit expand to be included in the response.

**Incorrect (assume features are active):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

// Immediately try to create an outbound payment -- may fail if feature is still pending
await stripe.treasury.outboundPayments.create(
  { financial_account: fa.id, amount: 50000, currency: 'usd', destination_payment_method: 'pm_xxx' },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (check feature status first):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  { expand: ['features'] },
  { stripeAccount: 'acct_xxx' }
);

if (fa.features?.outbound_payments?.ach?.status === 'active') {
  await stripe.treasury.outboundPayments.create(
    { financial_account: fa.id, amount: 50000, currency: 'usd', destination_payment_method: 'pm_xxx' },
    { stripeAccount: 'acct_xxx' }
  );
} else {
  console.log('Outbound payments not yet active:', fa.features?.outbound_payments?.ach?.status_details);
}
```

Reference: [Feature activation lifecycle](https://docs.stripe.com/treasury/financial-accounts/features#feature-status)
