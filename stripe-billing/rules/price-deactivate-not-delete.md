---
title: Deactivate Old Prices Instead of Deleting
impact: MEDIUM
impactDescription: Deleting prices removes them from historical invoices and breaks references in existing subscriptions
tags: pricing, migration, lifecycle, best-practice
---

## Deactivate Old Prices Instead of Deleting

When retiring a price, set `active: false` instead of deleting it. Deactivated prices remain visible on historical invoices and can still be referenced by existing subscriptions. Deleted prices cannot be recovered.

**Incorrect (deleting the price):**
```typescript
// Historical invoices lose their price reference
// Any subscription still on this price breaks
await stripe.prices.del('price_old_xxx');
```

**Correct (deactivate):**
```typescript
// Price remains on historical invoices but cannot be used for new subscriptions
await stripe.prices.update('price_old_xxx', {
  active: false,
});

// Create new price with transferred lookup key
const newPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 3900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly',
  transfer_lookup_key: true,
});
```

Reference: [Archive prices](https://docs.stripe.com/products-prices/manage-prices#archive)
