---
title: Restrict Portal to Specific Products and Prices
impact: HIGH
impactDescription: Without explicit product configuration, the portal shows no upgrade/downgrade options or may expose internal/legacy prices to customers
tags: portal, configuration, products, security
---

## Restrict Portal to Specific Products and Prices

Always explicitly list allowed products and prices in the portal configuration. The portal only shows plan switching options for products you explicitly configure. Without this, customers cannot change plans, or worse, you may accidentally expose internal pricing.

**Incorrect (no products configured):**
```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      // No products listed - customers cannot switch plans
    },
    subscription_cancel: { enabled: true },
  },
});
```

**Correct (explicit product and price list):**
```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      default_allowed_updates: ['price', 'quantity', 'promotion_code'],
      proration_behavior: 'create_prorations',
      products: [
        {
          product: 'prod_basic',
          prices: ['price_basic_monthly', 'price_basic_annual'],
        },
        {
          product: 'prod_pro',
          prices: ['price_pro_monthly', 'price_pro_annual'],
        },
      ],
    },
    subscription_cancel: {
      enabled: true,
      mode: 'at_period_end',
      cancellation_reason: { enabled: true, options: ['too_expensive', 'missing_features', 'unused', 'other'] },
    },
    payment_method_update: { enabled: true },
    invoice_history: { enabled: true },
  },
});
```

Reference: [Portal configuration](https://docs.stripe.com/customer-management/portal-configuration)
