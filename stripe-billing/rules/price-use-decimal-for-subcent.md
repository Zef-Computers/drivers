---
title: Use unit_amount_decimal for Sub-Cent Pricing
impact: HIGH
impactDescription: unit_amount only supports integers, so sub-cent prices like $0.005/unit silently round to $0.00 or $0.01, causing incorrect billing
tags: pricing, usage-based, decimal, amounts
---

## Use unit_amount_decimal for Sub-Cent Pricing

For prices below one cent (common in usage-based billing), use `unit_amount_decimal` (string) instead of `unit_amount` (integer). The integer field cannot represent fractional cents and will round incorrectly.

**Incorrect (integer truncation):**
```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 0.5, // Rounds to 0 or 1 - completely wrong
  currency: 'usd',
  recurring: { interval: 'month', usage_type: 'metered' },
});
```

**Correct (decimal string):**
```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount_decimal: '0.5', // $0.005 per unit - string value
  currency: 'usd',
  recurring: { interval: 'month', usage_type: 'metered' },
});

// Also works in tiered pricing:
// tiers: [{ up_to: 'inf', unit_amount_decimal: '0.5' }]
```

Reference: [Prices API - unit_amount_decimal](https://docs.stripe.com/api/prices/create#create_price-unit_amount_decimal)
