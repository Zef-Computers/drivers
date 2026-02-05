---
title: Include Session ID in Success URL
impact: MEDIUM
impactDescription: Without the session ID, you cannot verify payment status on the confirmation page
tags: checkout, success-url, verification
---

## Include Session ID in Success URL

Always include the `{CHECKOUT_SESSION_ID}` template variable in your success URL so you can verify payment status on the confirmation page.

**Incorrect (no session ID):**
```typescript
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  success_url: 'https://example.com/success', // Cannot verify payment!
  cancel_url: 'https://example.com/cancel',
});
```

**Correct (session ID included):**
```typescript
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

Reference: [Success URL](https://docs.stripe.com/payments/checkout/custom-success-page)
