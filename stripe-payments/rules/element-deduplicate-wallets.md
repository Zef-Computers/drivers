---
title: Deduplicate Wallet Buttons with Express Checkout
impact: MEDIUM
impactDescription: Using Express Checkout Element alongside Payment Element shows duplicate Apple Pay and Google Pay buttons
tags: payment-element, express-checkout, wallets, apple-pay, google-pay
---

## Deduplicate Wallet Buttons with Express Checkout

When using the Express Checkout Element alongside the Payment Element, disable wallets on the Payment Element to prevent showing duplicate Apple Pay and Google Pay buttons.

**Incorrect (duplicate wallet buttons):**
```typescript
const expressCheckout = elements.create('expressCheckout');
expressCheckout.mount('#express-checkout');

const paymentElement = elements.create('payment');
// Both show Apple Pay and Google Pay!
paymentElement.mount('#payment-element');
```

**Correct (wallets disabled on Payment Element):**
```typescript
const expressCheckout = elements.create('expressCheckout');
expressCheckout.mount('#express-checkout');

const paymentElement = elements.create('payment', {
  wallets: {
    applePay: 'never',
    googlePay: 'never',
  },
});
paymentElement.mount('#payment-element');
```

Reference: [Express Checkout Element](https://docs.stripe.com/elements/express-checkout-element)
