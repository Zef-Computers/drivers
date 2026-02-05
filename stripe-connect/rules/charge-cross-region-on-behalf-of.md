---
title: "Require on_behalf_of for Cross-Region Charges"
impact: "high"
impactDescription: "Cross-region destination charges and SCT fail without on_behalf_of when platform and connected account are in different regions."
tags: ["stripe-connect", "charges", "cross-border", "on-behalf-of"]
---

When the platform and connected account are in different regions (e.g., US platform, EU seller), you must use `on_behalf_of` for destination charges and SCT. This settles charges in the connected account's country, applies local fee structure, and minimizes currency conversions. Cross-border transfers are supported between US, Canada, UK, EEA, and Switzerland.

## Incorrect

```typescript
// Cross-region destination charge without on_behalf_of -- will fail
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  transfer_data: {
    destination: 'acct_eu_seller', // EU-based connected account
  },
});
```

## Correct

```typescript
// Cross-region destination charge with on_behalf_of
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  on_behalf_of: 'acct_eu_seller',
  application_fee_amount: 200,
  transfer_data: {
    destination: 'acct_eu_seller',
  },
});
```
