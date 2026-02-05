---
title: Register Tax Jurisdictions Before Enabling Collection
impact: HIGH
impactDescription: Without registrations, Stripe Tax calculates zero tax even with automatic_tax enabled
tags: tax, registrations, jurisdictions, compliance
---

## Register Tax Jurisdictions Before Enabling Collection

Stripe will not collect tax in any jurisdiction until you add a tax registration for it. Even with `automatic_tax: { enabled: true }` on every transaction, Stripe returns zero tax if you have no active registrations. Add registrations for every jurisdiction where you have tax obligations before going live.

**Incorrect:**
```typescript
// automatic_tax is enabled but no registrations exist -- zero tax collected
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_pro_monthly' }],
  automatic_tax: { enabled: true },
});
// Result: $0.00 tax on every invoice
```

**Correct:**
```typescript
// First, register in your obligated jurisdictions
await stripe.tax.registrations.create({
  country: 'US',
  country_options: {
    us: { state: 'CA', type: 'state_sales_tax' },
  },
  active_from: 'now',
});

await stripe.tax.registrations.create({
  country: 'DE',
  country_options: {
    de: { type: 'standard' },
  },
  active_from: 'now',
});

// Then create taxed subscriptions
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_pro_monthly' }],
  automatic_tax: { enabled: true },
});
```

Reference: [Tax registrations](https://docs.stripe.com/tax/registrations)
