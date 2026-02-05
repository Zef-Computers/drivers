---
title: Retry Only Retryable Errors with Exponential Backoff
impact: HIGH
impactDescription: Retrying non-retryable errors wastes resources; retrying without backoff triggers rate limits
tags: error-handling, retry, reliability
---

## Retry Only Retryable Errors with Exponential Backoff

Only retry connection errors, API errors, and rate limit errors. Never retry card declines, invalid requests, or auth errors. Always use exponential backoff with jitter and idempotency keys.

**Incorrect (retry everything or no backoff):**
```typescript
// Retrying all errors in a tight loop
for (let i = 0; i < 5; i++) {
  try {
    return await stripe.paymentIntents.create(params);
  } catch (err) {
    continue; // Retries card declines, auth errors, etc.!
  }
}
```

**Correct (selective retry with backoff):**
```typescript
async function retryableStripeCall<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err: any) {
      const isRetryable =
        err.type === 'StripeConnectionError' ||
        err.type === 'StripeAPIError' ||
        err.type === 'StripeRateLimitError';

      if (!isRetryable || attempt === maxRetries) throw err;

      const delay = Math.min(1000 * Math.pow(2, attempt) + Math.random() * 1000, 30000);
      await new Promise((r) => setTimeout(r, delay));
    }
  }
  throw new Error('Unreachable');
}

// Always pair with idempotency keys
const pi = await retryableStripeCall(() =>
  stripe.paymentIntents.create(params, { idempotencyKey: `pay-${orderId}` })
);
```

Reference: [Handling errors](https://docs.stripe.com/error-handling#retries)
