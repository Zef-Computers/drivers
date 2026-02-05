---
title: Use lookup_key for Price References
impact: HIGH
impactDescription: Hardcoded price IDs require code deployments for price changes and break across test/live environments
tags: pricing, lookup-key, configuration, migration
---

## Use lookup_key for Price References

Reference prices by `lookup_key` instead of hardcoding `price_xxx` IDs. Lookup keys are stable identifiers you control, enabling price changes via `transfer_lookup_key` without code deployments. They also work consistently across test and live environments.

**Incorrect (hardcoded price IDs):**
```typescript
// Breaks when you create a new price, different in test vs live
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_1N2x3Y4Z5a6B7c8D', quantity: 1 }],
  mode: 'subscription',
  // ...
});
```

**Correct (lookup keys):**
```typescript
// Fetch prices by lookup key - works across environments
const prices = await stripe.prices.list({
  lookup_keys: ['pro_monthly'],
});

const session = await stripe.checkout.sessions.create({
  line_items: [{ price: prices.data[0].id, quantity: 1 }],
  mode: 'subscription',
  // ...
});

// When changing price, transfer the key to the new price:
const newPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 3900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly',
  transfer_lookup_key: true, // moves key from old price
});
```

Reference: [Manage pricing with lookup keys](https://docs.stripe.com/products-prices/pricing-models#lookup-keys)
