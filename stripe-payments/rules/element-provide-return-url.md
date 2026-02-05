---
title: Always Provide a return_url with Payment Element
impact: HIGH
impactDescription: Some payment methods require redirect-based authentication; missing return_url causes those methods to fail
tags: payment-element, return-url, redirect
---

## Always Provide a return_url with Payment Element

Many payment methods (bank redirects, 3DS, wallets) require redirecting the customer. Without a `return_url`, these methods will fail silently or show errors.

**Incorrect (no return_url):**
```typescript
const { error } = await stripe.confirmPayment({
  elements,
  // Missing return_url - redirect-based methods will fail!
});
```

**Correct (return_url provided):**
```typescript
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: `${window.location.origin}/payment/status`,
  },
});
```

Reference: [Confirm payment](https://docs.stripe.com/js/payment_intents/confirm_payment)
