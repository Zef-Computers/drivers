---
title: Never Expose Raw Stripe Errors to Users
impact: HIGH
impactDescription: Showing internal error details reveals API structure and sensitive decline reasons to customers
tags: error-handling, user-experience, security
---

## Never Expose Raw Stripe Errors to Users

Only card errors have user-appropriate messages. All other error types (invalid request, authentication, API) are developer-facing. Never reveal sensitive decline codes like `fraudulent`, `lost_card`, or `stolen_card`.

**Incorrect (exposing raw error):**
```typescript
try {
  await stripe.paymentIntents.create(params);
} catch (err) {
  res.status(400).json({ error: err.message }); // Leaks internal details!
}
```

**Correct (map to user-friendly messages):**
```typescript
try {
  await stripe.paymentIntents.create(params);
} catch (err) {
  if (err.type === 'StripeCardError') {
    const safeMessage = getUserMessage(err.decline_code || err.code);
    res.status(400).json({ error: safeMessage });
  } else {
    console.error('[Stripe]', err.type, err.message); // Log for developers
    res.status(500).json({
      error: 'An error occurred processing your payment. Please try again.',
    });
  }
}

function getUserMessage(code: string): string {
  const messages: Record<string, string> = {
    insufficient_funds: 'Your card has insufficient funds. Please use a different card.',
    expired_card: 'Your card has expired. Please update your card details.',
    incorrect_cvc: 'Your security code is incorrect. Please try again.',
    fraudulent: 'Your card was declined. Please try a different payment method.',
    lost_card: 'Your card was declined. Please try a different payment method.',
    stolen_card: 'Your card was declined. Please try a different payment method.',
  };
  return messages[code] ?? 'Your payment could not be processed. Please try a different method.';
}
```

Reference: [Error handling](https://docs.stripe.com/error-handling)
