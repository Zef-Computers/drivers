---
title: Preview Upcoming Invoice Before Subscription Changes
impact: MEDIUM
impactDescription: Applying subscription changes without preview leads to unexpected charges and customer complaints about surprise proration amounts
tags: invoice, preview, proration, ux
---

## Preview Upcoming Invoice Before Subscription Changes

Before applying plan changes, seat adjustments, or add-on modifications, use `invoices.retrieveUpcoming` with the proposed changes to show the customer exactly what they will be charged. Pass the same `proration_date` to the preview and the update for consistent amounts.

**Incorrect (change without preview):**
```typescript
// Customer has no idea what they'll be charged
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_enterprise' }],
  proration_behavior: 'always_invoice',
});
```

**Correct (preview first, then apply):**
```typescript
const prorationDate = Math.floor(Date.now() / 1000);

// Step 1: Preview the change
const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
  subscription_items: [{ id: 'si_xxx', price: 'price_enterprise' }],
  subscription_proration_behavior: 'always_invoice',
  subscription_proration_date: prorationDate,
});

// Step 2: Show customer the amount, then apply with same date
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_enterprise' }],
  proration_behavior: 'always_invoice',
  proration_date: prorationDate, // Same date for consistent amount
});
```

Reference: [Preview proration](https://docs.stripe.com/billing/subscriptions/prorations#preview)
