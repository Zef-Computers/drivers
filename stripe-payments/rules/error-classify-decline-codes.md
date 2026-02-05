---
title: Classify Decline Codes for Appropriate Action
impact: MEDIUM
impactDescription: Treating all declines the same leads to poor UX; some declines are fixable, others require a different card
tags: error-handling, decline-codes, user-experience
---

## Classify Decline Codes for Appropriate Action

Different decline codes require different responses. Some are retryable (incorrect CVC), some need a different card (insufficient funds), and some need customer action (authentication required).

**Incorrect (generic handling for all declines):**
```typescript
if (err.type === 'StripeCardError') {
  showError('Payment failed. Please try again.'); // Same message for everything
}
```

**Correct (classify and respond appropriately):**
```typescript
if (err.type === 'StripeCardError') {
  const code = err.decline_code || err.code;

  if (isRetryable(code)) {
    showError('Please check your details and try again.');
  } else if (requiresDifferentCard(code)) {
    showError('This card cannot be used. Please try a different payment method.');
  } else if (code === 'authentication_required') {
    // Re-attempt with 3DS
    showError('Additional verification is needed. Please try again.');
  } else {
    showError('Your payment could not be processed. Please try a different method.');
  }
}

function isRetryable(code: string): boolean {
  return ['incorrect_cvc', 'incorrect_zip', 'incorrect_number', 'processing_error'].includes(code);
}

function requiresDifferentCard(code: string): boolean {
  return ['insufficient_funds', 'expired_card', 'lost_card', 'stolen_card', 'restricted_card'].includes(code);
}
```

Reference: [Decline codes](https://docs.stripe.com/declines/codes)
