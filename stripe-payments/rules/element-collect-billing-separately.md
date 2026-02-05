---
title: Provide Billing Details When Collecting Separately
impact: MEDIUM
impactDescription: Hiding billing fields without supplying them during confirmation causes payment failures for methods that require billing data
tags: payment-element, billing-details, form-fields
---

## Provide Billing Details When Collecting Separately

If you hide billing detail fields on the Payment Element (to collect them in your own form), you must supply those details in `confirmParams.payment_method_data.billing_details`.

**Incorrect (hidden but not provided):**
```typescript
const paymentElement = elements.create('payment', {
  fields: { billingDetails: 'never' }, // Hidden!
});

// Confirmation without billing details - fails for many payment methods
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: { return_url: 'https://example.com/status' },
});
```

**Correct (hidden and provided during confirmation):**
```typescript
const paymentElement = elements.create('payment', {
  fields: { billingDetails: 'never' },
});

const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/status',
    payment_method_data: {
      billing_details: {
        name: customerName,
        email: customerEmail,
        address: { postal_code: customerZip, country: 'US' },
      },
    },
  },
});
```

Reference: [Collect billing details](https://docs.stripe.com/payments/payment-element#billing-details)
