---
title: Expand Features and Financial Addresses Explicitly
impact: MEDIUM
impactDescription: Features and addresses return null without explicit expand, causing confusing empty responses
tags: financial-account, api, expand
---

## Expand Features and Financial Addresses Explicitly

The `features` and `financial_addresses` fields are not included in financial account responses by default. You must use the `expand` parameter when retrieving accounts if you need to inspect feature statuses or address details.

**Incorrect (no expand):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

// fa.features is null
// fa.financial_addresses is null
console.log(fa.features?.card_issuing?.status); // undefined
```

**Correct (explicit expand):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  { expand: ['features', 'financial_addresses'] },
  { stripeAccount: 'acct_xxx' }
);

console.log(fa.features?.card_issuing?.status); // 'active'
console.log(fa.financial_addresses?.[0]?.aba?.routing_number); // '110000000'
```

Reference: [Expanding responses](https://docs.stripe.com/api/expanding_objects)
