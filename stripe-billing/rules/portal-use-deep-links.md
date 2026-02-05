---
title: Use Portal Deep Links for Targeted Actions
impact: MEDIUM
impactDescription: Sending customers to the full portal when they need a specific action (update payment, cancel) adds unnecessary friction and confusion
tags: portal, deep-links, flows, ux
---

## Use Portal Deep Links for Targeted Actions

Use `flow_data` when creating portal sessions to send customers directly to a specific action (payment method update, cancellation, plan change) instead of the full portal homepage.

**Incorrect (generic portal session):**
```typescript
// Customer clicks "Update Payment Method" but lands on full portal
// Must navigate to find the payment method section
const session = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
});
```

**Correct (deep link to specific flow):**
```typescript
// Customer goes directly to payment method update
const session = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
  flow_data: {
    type: 'payment_method_update',
    after_completion: {
      type: 'redirect',
      redirect: {
        return_url: 'https://example.com/payment-updated',
      },
    },
  },
});
// Redirect to session.url - customer lands directly on payment update
```

Reference: [Portal deep links](https://docs.stripe.com/customer-management/portal-deep-links)
