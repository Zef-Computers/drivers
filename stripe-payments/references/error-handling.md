# Stripe Error Handling

> Complete reference for Stripe error types, decline codes, idempotency errors, retry strategies, and user-facing error messages.

---

## Table of Contents

1. [Overview](#overview)
2. [Error Types](#error-types)
3. [Error Object Structure](#error-object-structure)
4. [Comprehensive Error Handling](#comprehensive-error-handling)
5. [Card Decline Codes](#card-decline-codes)
6. [Local Payment Method Decline Codes](#local-payment-method-decline-codes)
7. [Idempotency Error Handling](#idempotency-error-handling)
8. [Retry Strategies](#retry-strategies)
9. [Webhook Error Handling](#webhook-error-handling)
10. [User-Facing Error Messages](#user-facing-error-messages)
11. [Fraud and Radar Blocks](#fraud-and-radar-blocks)
12. [Stored Error Information](#stored-error-information)
13. [Testing Error Scenarios](#testing-error-scenarios)
14. [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe returns structured errors with consistent types and codes across all API endpoints. Proper error handling is essential for providing good user experiences and preventing data loss.

### Error Categories

| Category | When It Happens | Retryable | User-Facing |
|----------|----------------|-----------|-------------|
| Card errors | Payment declined or failed | Sometimes | Yes |
| Invalid request errors | Bad parameters or state | No (fix code) | No |
| API errors | Stripe server issues | Yes | No |
| Connection errors | Network failure | Yes | No |
| Authentication errors | Bad API key | No (fix config) | No |
| Rate limit errors | Too many requests | Yes (with backoff) | No |
| Idempotency errors | Key parameter mismatch | No (fix request) | No |
| Signature verification errors | Webhook tampering | No (fix secret) | No |
| Permission errors | Missing API key scopes | No (fix config) | No |

---

## Error Types

### StripeCardError (CardError)

Payment-specific failures: card declines, fraud blocks, processing errors.

```typescript
try {
  await stripe.paymentIntents.create({
    amount: 1099,
    currency: 'usd',
    payment_method: 'pm_card_declined',
    confirm: true,
  });
} catch (err: any) {
  if (err.type === 'StripeCardError') {
    console.log('Status:', err.statusCode);       // 402
    console.log('Code:', err.code);                // 'card_declined'
    console.log('Decline code:', err.decline_code); // 'generic_decline'
    console.log('Message:', err.message);           // 'Your card was declined.'
    console.log('Param:', err.param);               // 'payment_method'

    // Three subcategories:
    // 1. Issuer decline (most common)
    // 2. Stripe fraud block (Radar)
    // 3. Other processing errors
  }
}
```

### StripeInvalidRequestError (InvalidRequestError)

Malformed API calls, missing parameters, or incompatible state.

```typescript
try {
  await stripe.paymentIntents.create({
    amount: -100,  // Invalid: negative amount
    currency: 'usd',
  });
} catch (err: any) {
  if (err.type === 'StripeInvalidRequestError') {
    console.log('Status:', err.statusCode);  // 400
    console.log('Code:', err.code);           // 'parameter_invalid_integer'
    console.log('Param:', err.param);          // 'amount'
    console.log('Message:', err.message);
    console.log('Doc URL:', err.doc_url);      // Link to docs
  }
}
```

### StripeAPIError

Rare server-side failures within Stripe. Always retryable.

```typescript
try {
  await stripe.paymentIntents.create({...});
} catch (err: any) {
  if (err.type === 'StripeAPIError') {
    console.log('Status:', err.statusCode);  // 500
    console.log('Message:', err.message);
    // Retry with exponential backoff
  }
}
```

### StripeConnectionError (APIConnectionError)

Network issues between your server and Stripe.

```typescript
try {
  await stripe.paymentIntents.create({...});
} catch (err: any) {
  if (err.type === 'StripeConnectionError') {
    console.log('Message:', err.message);
    // Retry with exponential backoff
    // Use idempotency keys to prevent duplicates
  }
}
```

### StripeAuthenticationError

Invalid API key or expired credentials.

```typescript
try {
  await stripe.paymentIntents.create({...});
} catch (err: any) {
  if (err.type === 'StripeAuthenticationError') {
    console.log('Status:', err.statusCode);  // 401
    console.log('Message:', err.message);
    // Check and update API key
    // NEVER expose this error to users
  }
}
```

### StripeRateLimitError

Too many requests to the Stripe API.

```typescript
try {
  await stripe.paymentIntents.create({...});
} catch (err: any) {
  if (err.type === 'StripeRateLimitError') {
    console.log('Status:', err.statusCode);  // 429
    console.log('Message:', err.message);
    // Wait and retry with exponential backoff
  }
}
```

### StripePermissionError

API key lacks necessary scopes for the requested operation.

```typescript
try {
  await stripe.paymentIntents.create({...});
} catch (err: any) {
  if (err.type === 'StripePermissionError') {
    console.log('Status:', err.statusCode);  // 403
    console.log('Message:', err.message);
    // Use an API key with appropriate permissions
  }
}
```

### StripeIdempotencyError

Reusing an idempotency key with different parameters.

```typescript
try {
  await stripe.paymentIntents.create(
    { amount: 2000, currency: 'usd' }, // Different amount than original
    { idempotencyKey: 'previously-used-key' }
  );
} catch (err: any) {
  if (err.type === 'StripeIdempotencyError') {
    console.log('Message:', err.message);
    // Generate a new idempotency key with different params
    // OR use the same params as the original request
  }
}
```

### StripeSignatureVerificationError

Webhook signature verification failed.

```typescript
try {
  const event = stripe.webhooks.constructEvent(body, sig, secret);
} catch (err: any) {
  if (err.type === 'StripeSignatureVerificationError') {
    console.log('Message:', err.message);
    // Check webhook secret
    // Ensure raw body is used (not parsed JSON)
    return res.status(400).send('Webhook signature verification failed');
  }
}
```

---

## Error Object Structure

```typescript
interface StripeError {
  type: string;              // Error category (e.g., 'StripeCardError')
  code?: string;             // Specific error code (e.g., 'card_declined')
  decline_code?: string;     // Card decline reason (e.g., 'insufficient_funds')
  message: string;           // Human-readable description
  param?: string;            // Parameter that caused the error
  statusCode: number;        // HTTP status code
  doc_url?: string;          // Link to error documentation
  request_log_url?: string;  // Link to Dashboard request log
  charge?: string;           // Related charge ID (for card errors)
  payment_intent?: {         // Partial PaymentIntent (for card errors)
    id: string;
    status: string;
    // ...
  };
  payment_method?: {         // Related payment method
    id: string;
    // ...
  };
  raw: {                     // Raw API response
    type: string;
    code: string;
    message: string;
    payment_intent?: object;
    // ...
  };
}
```

---

## Comprehensive Error Handling

### Full Error Handler

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

async function handlePayment(
  amount: number,
  currency: string,
  paymentMethodId: string
): Promise<{
  success: boolean;
  paymentIntent?: Stripe.PaymentIntent;
  error?: { type: string; message: string; retryable: boolean };
}> {
  try {
    const paymentIntent = await stripe.paymentIntents.create(
      {
        amount,
        currency,
        payment_method: paymentMethodId,
        confirm: true,
        automatic_payment_methods: {
          enabled: true,
          allow_redirects: 'never',
        },
      },
      {
        idempotencyKey: `payment-${Date.now()}`,
      }
    );

    return { success: true, paymentIntent };
  } catch (err: any) {
    switch (err.type) {
      case 'StripeCardError':
        // Card was declined or payment failed
        return {
          success: false,
          error: {
            type: 'payment_error',
            message: getCustomerMessage(err.decline_code || err.code),
            retryable: isRetryableDecline(err.decline_code),
          },
        };

      case 'StripeInvalidRequestError':
        // Developer error - log and fix
        console.error('[Stripe] Invalid request:', {
          message: err.message,
          param: err.param,
          code: err.code,
        });
        return {
          success: false,
          error: {
            type: 'internal_error',
            message: 'An error occurred processing your payment. Please try again.',
            retryable: false,
          },
        };

      case 'StripeAPIError':
        // Stripe server error - retryable
        console.error('[Stripe] API error:', err.message);
        return {
          success: false,
          error: {
            type: 'temporary_error',
            message: 'Payment processing is temporarily unavailable. Please try again in a few moments.',
            retryable: true,
          },
        };

      case 'StripeConnectionError':
        // Network error - retryable
        console.error('[Stripe] Connection error:', err.message);
        return {
          success: false,
          error: {
            type: 'temporary_error',
            message: 'Unable to connect to payment processor. Please check your connection and try again.',
            retryable: true,
          },
        };

      case 'StripeAuthenticationError':
        // API key issue - critical
        console.error('[Stripe] CRITICAL - Authentication error:', err.message);
        // Alert operations team
        return {
          success: false,
          error: {
            type: 'internal_error',
            message: 'Payment system configuration error. Please contact support.',
            retryable: false,
          },
        };

      case 'StripeRateLimitError':
        // Too many requests - retryable with backoff
        console.warn('[Stripe] Rate limit hit');
        return {
          success: false,
          error: {
            type: 'temporary_error',
            message: 'Too many payment requests. Please wait a moment and try again.',
            retryable: true,
          },
        };

      case 'StripeIdempotencyError':
        console.error('[Stripe] Idempotency error:', err.message);
        return {
          success: false,
          error: {
            type: 'internal_error',
            message: 'A duplicate request was detected. Please try again.',
            retryable: true,
          },
        };

      default:
        console.error('[Stripe] Unknown error:', err);
        return {
          success: false,
          error: {
            type: 'unknown_error',
            message: 'An unexpected error occurred. Please try again.',
            retryable: false,
          },
        };
    }
  }
}
```

### Client-Side Error Handling

```typescript
// After calling stripe.confirmPayment()
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/status',
  },
});

if (error) {
  switch (error.type) {
    case 'card_error':
      // Card was declined
      showError(error.message); // Stripe provides user-friendly message
      break;

    case 'validation_error':
      // Form validation error (missing fields, invalid format)
      showError(error.message);
      break;

    case 'invalid_request_error':
      // Something wrong with the request
      showError('An error occurred. Please try again.');
      console.error(error.message);
      break;

    case 'api_error':
      // Stripe server error
      showError('Payment service temporarily unavailable. Please try again.');
      break;

    default:
      showError('An unexpected error occurred.');
      console.error(error);
  }
}
```

---

## Card Decline Codes

### Common Decline Codes

| Code | Meaning | Customer Message | Retryable |
|------|---------|-----------------|-----------|
| `generic_decline` | Generic decline | Your card was declined. Please try a different payment method. | Sometimes |
| `insufficient_funds` | Not enough funds | Your card has insufficient funds. Please use a different card. | No (different card) |
| `lost_card` | Card reported lost | Your card was declined. Please use a different card. | No |
| `stolen_card` | Card reported stolen | Your card was declined. Please use a different card. | No |
| `expired_card` | Card expired | Your card has expired. Please update your card details. | No (update card) |
| `incorrect_cvc` | Wrong CVC | Your card's security code is incorrect. Please try again. | Yes |
| `incorrect_zip` | ZIP mismatch | Your card's postal code is incorrect. Please try again. | Yes |
| `incorrect_number` | Wrong card number | Your card number is incorrect. Please try again. | Yes |
| `incorrect_pin` | Wrong PIN | The PIN entered is incorrect. Please try again. | Yes |
| `card_velocity_exceeded` | Too many attempts | Your card has been used too many times. Please wait and try again. | Yes (later) |
| `do_not_honor` | Issuer declined | Your card was declined. Please contact your bank or try a different card. | Sometimes |
| `fraudulent` | Suspected fraud | Your card was declined. Please try a different payment method. | No |
| `processing_error` | Processing error | An error occurred processing your card. Please try again. | Yes |

### Additional Decline Codes

| Code | Meaning | Recommended Action |
|------|---------|-------------------|
| `authentication_required` | 3DS needed | Run authentication flow |
| `approve_with_id` | Cannot authorize | Retry; contact issuer if persistent |
| `call_issuer` | Unknown decline | Contact bank |
| `card_not_supported` | Card type unsupported | Use different card type |
| `currency_not_supported` | Currency unsupported | Use different currency |
| `duplicate_transaction` | Duplicate detected | Check for recent payment |
| `invalid_account` | Invalid card/account | Contact issuer |
| `invalid_amount` | Amount invalid | Check amount |
| `issuer_not_available` | Issuer unreachable | Retry later |
| `new_account_information_available` | Card/account invalid | Contact issuer |
| `not_permitted` | Payment not allowed | Contact issuer |
| `restricted_card` | Card restricted | Use different card |
| `revocation_of_authorization` | Authorization revoked | Contact issuer |
| `try_again_later` | Temporary decline | Retry after delay |
| `withdrawal_count_limit_exceeded` | Limit exceeded | Use different method |

### Helper Functions for Decline Codes

```typescript
function isRetryableDecline(declineCode?: string): boolean {
  const retryableCodes = new Set([
    'incorrect_cvc',
    'incorrect_zip',
    'incorrect_number',
    'incorrect_pin',
    'processing_error',
    'try_again_later',
    'approve_with_id',
    'issuer_not_available',
    'reenter_transaction',
  ]);
  return retryableCodes.has(declineCode || '');
}

function requiresDifferentCard(declineCode?: string): boolean {
  const differentCardCodes = new Set([
    'insufficient_funds',
    'lost_card',
    'stolen_card',
    'expired_card',
    'card_not_supported',
    'restricted_card',
    'fraudulent',
    'do_not_honor',
    'withdrawal_count_limit_exceeded',
  ]);
  return differentCardCodes.has(declineCode || '');
}

function getCustomerMessage(declineCode?: string): string {
  const messages: Record<string, string> = {
    generic_decline: 'Your card was declined. Please try a different payment method.',
    insufficient_funds: 'Your card has insufficient funds. Please use a different card.',
    lost_card: 'Your card was declined. Please use a different card.',
    stolen_card: 'Your card was declined. Please use a different card.',
    expired_card: 'Your card has expired. Please update your card details.',
    incorrect_cvc: 'Your card\'s security code is incorrect. Please try again.',
    incorrect_zip: 'Your card\'s postal code failed validation. Please check and try again.',
    incorrect_number: 'Your card number is incorrect. Please check and try again.',
    card_velocity_exceeded: 'Too many attempts. Please wait a few minutes and try again.',
    do_not_honor: 'Your card was declined. Please contact your bank or try a different card.',
    processing_error: 'An error occurred processing your card. Please try again.',
    authentication_required: 'Your card requires additional authentication. Please try again.',
    try_again_later: 'Your card was temporarily declined. Please try again in a few minutes.',
  };

  return messages[declineCode || '']
    || 'Your payment could not be processed. Please try a different payment method.';
}
```

---

## Local Payment Method Decline Codes

| Code | Meaning | Customer Message |
|------|---------|-----------------|
| `partner_generic_decline` | Provider declined | The payment provider has declined this payment. |
| `invalid_customer_account` | Account issue | We cannot process this payment. Please resolve account issues. |
| `payment_limit_exceeded` | Exceeds limit | Your order exceeds your account limits. |
| `invalid_billing_agreement` | Bad agreement | Your billing agreement is invalid. |
| `processing_error` | Provider error | The payment provider encountered an error. Please try again. |
| `insufficient_funds` | Low balance | Insufficient funds available. |
| `currency_not_supported` | Currency unsupported | This currency is not supported. |
| `invalid_amount` | Bad amount | The payment amount is not allowed. |
| `partner_high_risk_customer` | Risk flagged | Your account has been flagged by the payment provider. |
| `compliance_violation` | Terms violation | Payment violates applicable terms. |
| `payment_disputed` | Dispute exists | A dispute has been filed for this payment. |
| `expired_payment_information` | Expired info | Your payment information has expired. |
| `duplicate_transaction` | Duplicate | A duplicate transaction was recently submitted. |

---

## Idempotency Error Handling

### When Idempotency Errors Occur

```typescript
// First request
await stripe.paymentIntents.create(
  { amount: 1099, currency: 'usd' },
  { idempotencyKey: 'order-123' }
);

// Second request with SAME key but DIFFERENT params -> Error
try {
  await stripe.paymentIntents.create(
    { amount: 2099, currency: 'usd' }, // Different amount!
    { idempotencyKey: 'order-123' }
  );
} catch (err: any) {
  if (err.type === 'StripeIdempotencyError') {
    // Key was already used with different params
    // Either use the same params or generate a new key
  }
}
```

### Idempotency Key Best Practices

```typescript
// Derive keys from business identifiers
const idempotencyKey = `create-payment-${orderId}`;
const refundKey = `refund-${orderId}-${itemId}`;
const captureKey = `capture-${orderId}`;

// For retries: same key, same params = safe
async function createPaymentWithRetry(orderId: string, amount: number) {
  const key = `payment-${orderId}`;

  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      return await stripe.paymentIntents.create(
        { amount, currency: 'usd', metadata: { order_id: orderId } },
        { idempotencyKey: key }
      );
    } catch (err: any) {
      if (err.type === 'StripeConnectionError' || err.type === 'StripeAPIError') {
        // Safe to retry with same idempotency key
        await sleep(Math.pow(2, attempt) * 1000);
        continue;
      }
      throw err; // Don't retry other errors
    }
  }
  throw new Error('Payment creation failed after 3 attempts');
}
```

### Idempotency Behavior Reference

| Scenario | Result |
|----------|--------|
| First request | Executes normally, caches result with key |
| Same key + same params | Returns cached result (no re-execution) |
| Same key + different params | Returns `StripeIdempotencyError` |
| After 24 hours | Key expires, fresh execution |
| Failed validation (400) | Key NOT consumed, safe to retry |
| Stripe error (500) | Cached, returns same 500 for same key |
| Card decline (402) | Cached, returns same decline for same key |

---

## Retry Strategies

### Exponential Backoff with Jitter

```typescript
async function retryableStripeCall<T>(
  fn: () => Promise<T>,
  options: {
    maxRetries?: number;
    baseDelay?: number;
    maxDelay?: number;
  } = {}
): Promise<T> {
  const { maxRetries = 3, baseDelay = 1000, maxDelay = 30000 } = options;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err: any) {
      // Only retry on specific error types
      const isRetryable =
        err.type === 'StripeConnectionError' ||
        err.type === 'StripeAPIError' ||
        err.type === 'StripeRateLimitError';

      if (!isRetryable || attempt === maxRetries) {
        throw err;
      }

      // Exponential backoff with jitter
      const exponentialDelay = baseDelay * Math.pow(2, attempt);
      const jitter = Math.random() * baseDelay;
      const delay = Math.min(exponentialDelay + jitter, maxDelay);

      console.warn(
        `[Stripe] Retrying in ${Math.round(delay)}ms ` +
        `(attempt ${attempt + 1}/${maxRetries}, error: ${err.type})`
      );

      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw new Error('Unreachable');
}

// Usage
const paymentIntent = await retryableStripeCall(
  () => stripe.paymentIntents.create({
    amount: 1099,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  }, {
    idempotencyKey: `payment-${orderId}`,
  }),
  { maxRetries: 3, baseDelay: 1000 }
);
```

### What to Retry vs What Not to Retry

| Error Type | Retry? | Reason |
|-----------|--------|--------|
| `StripeConnectionError` | Yes | Network issue, likely transient |
| `StripeAPIError` | Yes | Stripe server issue, likely transient |
| `StripeRateLimitError` | Yes | With longer backoff |
| `StripeCardError` | No* | Customer action needed |
| `StripeInvalidRequestError` | No | Code bug, must fix |
| `StripeAuthenticationError` | No | Config issue, must fix |
| `StripeIdempotencyError` | No | Parameter mismatch, must fix |

*Exception: `processing_error` and `try_again_later` decline codes may benefit from a retry.

---

## Webhook Error Handling

### Signature Verification

```typescript
app.post(
  '/webhook',
  // CRITICAL: Use raw body parser, not JSON
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const sig = req.headers['stripe-signature'] as string;

    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err: any) {
      console.error(`Webhook verification failed: ${err.message}`);
      return res.status(400).json({ error: 'Invalid signature' });
    }

    // Process event...
    res.json({ received: true });
  }
);
```

### Handling Failed Payment Webhooks

```typescript
if (event.type === 'payment_intent.payment_failed') {
  const paymentIntent = event.data.object as Stripe.PaymentIntent;
  const error = paymentIntent.last_payment_error;

  if (error) {
    switch (error.type) {
      case 'card_error':
        console.log(`Card error: ${error.code} - ${error.message}`);
        if (error.decline_code) {
          console.log(`Decline code: ${error.decline_code}`);
        }
        // Notify customer based on decline code
        await notifyCustomer(paymentIntent, error);
        break;

      case 'invalid_request_error':
        console.error(`Invalid request in webhook: ${error.message}`);
        // Alert developer team
        break;

      default:
        console.error(`Payment error: ${error.type} - ${error.message}`);
    }
  }
}
```

### Webhook Processing Errors

```typescript
app.post('/webhook', express.raw({ type: 'application/json' }), async (req, res) => {
  // ... signature verification ...

  try {
    await processEvent(event);
  } catch (processingError) {
    // Log the error but still return 200
    // Returning non-200 causes Stripe to retry, which may not help
    // if the error is in your business logic
    console.error(`Error processing ${event.type}:`, processingError);

    // For transient errors, you may want to return 500 to trigger retry
    if (isTransientError(processingError)) {
      return res.status(500).json({ error: 'Temporary processing error' });
    }
  }

  // Return 200 quickly to prevent timeout
  res.json({ received: true });
});
```

---

## User-Facing Error Messages

### Guidelines

1. **Never expose raw Stripe errors to users** (except card errors with user-friendly messages)
2. **Never reveal sensitive decline reasons** (fraudulent, lost_card, stolen_card)
3. **Be specific when helpful** (incorrect CVC, expired card)
4. **Suggest next steps** (try another card, contact bank)
5. **Never expose API internals** (param names, request IDs, raw error objects)

### Error Message Map

```typescript
const USER_ERROR_MESSAGES: Record<string, string> = {
  // Card declines
  generic_decline: 'Your card was declined. Please try a different payment method.',
  insufficient_funds: 'Your card has insufficient funds. Please use a different payment method.',
  lost_card: 'Your card was declined. Please contact your card issuer.',
  stolen_card: 'Your card was declined. Please contact your card issuer.',
  expired_card: 'Your card has expired. Please update your payment details.',
  incorrect_cvc: 'The security code you entered is incorrect. Please check and try again.',
  incorrect_zip: 'The postal code you entered does not match your card. Please check and try again.',
  incorrect_number: 'The card number you entered is incorrect. Please check and try again.',
  card_velocity_exceeded: 'Too many payment attempts. Please wait a few minutes before trying again.',
  do_not_honor: 'Your card was declined by your bank. Please contact them or try a different card.',
  processing_error: 'A temporary error occurred. Please try again.',
  authentication_required: 'Additional verification is needed. Please complete the authentication step.',
  try_again_later: 'Your card was temporarily declined. Please try again shortly.',

  // System errors (never show details to user)
  api_error: 'We are experiencing technical difficulties. Please try again in a few minutes.',
  connection_error: 'Unable to process your payment. Please check your connection and try again.',
  rate_limit: 'We are processing too many requests. Please try again in a moment.',
  authentication_error: 'Payment system error. Please contact support.',

  // Default
  default: 'We were unable to process your payment. Please try a different payment method or contact support.',
};

function getUserMessage(error: any): string {
  if (error.type === 'StripeCardError') {
    return USER_ERROR_MESSAGES[error.decline_code || error.code]
      || USER_ERROR_MESSAGES.default;
  }

  if (error.type === 'StripeConnectionError') {
    return USER_ERROR_MESSAGES.connection_error;
  }

  if (error.type === 'StripeRateLimitError') {
    return USER_ERROR_MESSAGES.rate_limit;
  }

  if (error.type === 'StripeAPIError') {
    return USER_ERROR_MESSAGES.api_error;
  }

  return USER_ERROR_MESSAGES.default;
}
```

---

## Fraud and Radar Blocks

### Detecting Radar Blocks

```typescript
try {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 1099,
    currency: 'usd',
    payment_method: 'pm_xxx',
    confirm: true,
  });
} catch (err: any) {
  if (err.type === 'StripeCardError') {
    // Check if blocked by Radar
    const charge = err.raw?.charge;
    if (charge) {
      const fullCharge = await stripe.charges.retrieve(charge);
      if (fullCharge.outcome?.type === 'blocked') {
        console.log('Blocked by Stripe Radar');
        console.log('Risk level:', fullCharge.outcome.risk_level);
        console.log('Risk score:', fullCharge.outcome.risk_score);
        console.log('Rule:', fullCharge.outcome.rule);
      }
    }
  }
}
```

### Charge Outcome Types

| Outcome Type | Meaning |
|-------------|---------|
| `authorized` | Payment was authorized |
| `manual_review` | Flagged for manual review by Radar |
| `issuer_declined` | Declined by card issuer |
| `blocked` | Blocked by Stripe Radar |
| `invalid` | Invalid request |

---

## Stored Error Information

Access error details from previously failed operations:

```typescript
// PaymentIntent: last_payment_error
const pi = await stripe.paymentIntents.retrieve('pi_xxx');
if (pi.last_payment_error) {
  console.log('Type:', pi.last_payment_error.type);
  console.log('Code:', pi.last_payment_error.code);
  console.log('Message:', pi.last_payment_error.message);
  console.log('Decline code:', pi.last_payment_error.decline_code);
  console.log('Payment method:', pi.last_payment_error.payment_method?.id);
}

// SetupIntent: last_setup_error
const si = await stripe.setupIntents.retrieve('seti_xxx');
if (si.last_setup_error) {
  console.log('Type:', si.last_setup_error.type);
  console.log('Code:', si.last_setup_error.code);
  console.log('Message:', si.last_setup_error.message);
}

// Payout: failure_code and failure_message
const payout = await stripe.payouts.retrieve('po_xxx');
if (payout.failure_code) {
  console.log('Failure code:', payout.failure_code);
  console.log('Failure message:', payout.failure_message);
}

// Refund: failure_reason
const refund = await stripe.refunds.retrieve('re_xxx');
if (refund.failure_reason) {
  console.log('Failure reason:', refund.failure_reason);
}
```

---

## Testing Error Scenarios

### Test Card Numbers for Error Scenarios

| Card / Token | Scenario |
|-------------|----------|
| `pm_card_visa` | Always succeeds |
| `pm_card_chargeDeclined` | Generic decline |
| `pm_card_chargeDeclinedInsufficientFunds` | Insufficient funds |
| `pm_card_chargeDeclinedFraudulent` | Fraudulent decline |
| `pm_card_chargeDeclinedExpiredCard` | Expired card |
| `pm_card_chargeDeclinedIncorrectCvc` | Incorrect CVC |
| `pm_card_chargeDeclinedProcessingError` | Processing error |
| `pm_card_radarBlock` | Blocked by Radar |
| `4000 0000 0000 9995` | Declined: insufficient funds |
| `4000 0000 0000 0002` | Declined: generic |
| `4000 0000 0000 0069` | Declined: expired card |
| `4000 0000 0000 0127` | Declined: incorrect CVC |
| `4000 0000 0000 0119` | Declined: processing error |
| `4000 0025 0000 3155` | Requires 3DS authentication |
| `4000 0000 0000 3063` | 3DS authentication fails |

### Testing Webhook Error Handling

```bash
# Trigger specific error events
stripe trigger payment_intent.payment_failed
stripe trigger charge.failed
stripe trigger invoice.payment_action_required

# Listen for events locally
stripe listen --forward-to localhost:4242/webhook

# Filter specific events
stripe listen --events payment_intent.payment_failed --forward-to localhost:4242/webhook
```

---

## Common Pitfalls

1. **Exposing raw Stripe errors to users**: Never show `StripeInvalidRequestError` or `StripeAuthenticationError` messages to customers. These are developer-facing.

2. **Not using idempotency keys**: Network retries without idempotency keys can create duplicate charges.

3. **Retrying non-retryable errors**: Card declines, invalid requests, and auth errors should not be retried automatically.

4. **Parsing webhook body as JSON before verification**: The signature verification requires the raw body. If you parse it as JSON first, verification fails. Use `express.raw()` middleware.

5. **Returning non-200 for webhook processing errors**: For business logic errors, return 200 to prevent unnecessary retries. Only return 500 for transient infrastructure errors.

6. **Revealing sensitive decline codes**: Never tell users their card was flagged as `fraudulent`, `lost_card`, or `stolen_card`. Show a generic decline message.

7. **Ignoring the `last_payment_error` field**: After a failed payment, always check `last_payment_error` on the PaymentIntent for details about what went wrong.

8. **Not implementing exponential backoff**: Hammering the API after rate limit errors makes things worse. Always use exponential backoff with jitter.

9. **Missing error logging**: Log all non-card errors with full context (error type, code, param, request ID) for debugging. Never log sensitive data like card numbers.

10. **Not testing error paths**: Test every error scenario including 3DS failures, card declines, network errors, and webhook verification failures before going live.
