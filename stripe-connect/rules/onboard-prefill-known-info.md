---
title: "Prefill Known Information at Account Creation"
impact: "medium"
impactDescription: "Not prefilling causes users to re-enter information your platform already has, increasing onboarding drop-off."
tags: ["stripe-connect", "onboarding", "prefill", "conversion"]
---

Reduce onboarding friction by prefilling known information when creating the connected account. Pass email, business type, business profile, and any personal information you already have. For Standard accounts using OAuth, use `stripe_user[]` URL parameters.

## Incorrect

```typescript
// Creating account with no prefill -- user must re-enter everything
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
});
```

## Correct

```typescript
// Prefill with information already known from your platform
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: user.email,
  business_type: 'individual',
  individual: {
    first_name: user.firstName,
    last_name: user.lastName,
    email: user.email,
  },
  business_profile: {
    url: user.websiteUrl,
    product_description: user.businessDescription,
  },
});
```
