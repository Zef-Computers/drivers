# PaymentIntent API Deep Dive

> Complete reference for the PaymentIntent API: creation, confirmation, capture, cancellation, lifecycle states, idempotency, metadata, and advanced patterns.

---

## Table of Contents

1. [Overview](#overview)
2. [Lifecycle States](#lifecycle-states)
3. [Creating a PaymentIntent](#creating-a-paymentintent)
4. [Client Secret Handling](#client-secret-handling)
5. [Confirming a PaymentIntent](#confirming-a-paymentintent)
6. [Server-Side vs Client-Side Confirmation](#server-side-vs-client-side-confirmation)
7. [Manual vs Automatic Capture](#manual-vs-automatic-capture)
8. [Updating a PaymentIntent](#updating-a-paymentintent)
9. [Canceling a PaymentIntent](#canceling-a-paymentintent)
10. [Handling requires_action](#handling-requires_action)
11. [Verifying Payment Status](#verifying-payment-status)
12. [Idempotency](#idempotency)
13. [Metadata](#metadata)
14. [Expanding Objects](#expanding-objects)
15. [Statement Descriptors](#statement-descriptors)
16. [Off-Session Payments](#off-session-payments)
17. [Common Pitfalls](#common-pitfalls)

---

## Overview

The `PaymentIntent` object tracks a payment from creation through completion. It represents a single attempt to collect payment from a customer and encapsulates all transaction details: amount, currency, payment methods, and status.

**When to use PaymentIntents directly:**
- You need manual computation of final amounts
- You need granular control over the payment step
- You are building advanced flows (split payments, manual capture, etc.)

**When to use Checkout Sessions instead:**
- Most standard payment flows
- You want built-in support for line items, tax, shipping, discounts
- Stripe recommends Checkout Sessions + Payment Element for most integrations

---

## Lifecycle States

| Status | Meaning | Next Actions |
|--------|---------|--------------|
| `requires_payment_method` | No payment method attached, or previous attempt failed | Collect a payment method |
| `requires_confirmation` | Payment method attached, awaiting confirmation | Confirm the PaymentIntent |
| `requires_action` | Additional authentication required (e.g., 3D Secure) | Handle the required action client-side |
| `processing` | Payment submitted, awaiting async confirmation | Wait for webhook |
| `requires_capture` | Authorized but not captured (manual capture) | Capture the payment |
| `succeeded` | Payment complete | Fulfill the order |
| `canceled` | PaymentIntent was canceled | No further action needed |

### State Transition Diagram

```
                    +---------------------------+
                    | requires_payment_method   |
                    +---------------------------+
                               |
                    (attach payment method)
                               |
                               v
                    +---------------------------+
                    | requires_confirmation     |
                    +---------------------------+
                               |
                         (confirm)
                               |
                  +------------+------------+
                  |                         |
                  v                         v
    +---------------------+    +---------------------+
    | requires_action     |    | processing          |
    | (3DS, redirects)    |    | (async methods)     |
    +---------------------+    +---------------------+
              |                         |
    (customer completes)      (payment settles)
              |                         |
              v                         v
    +---------------------+    +---------------------+
    | succeeded           |    | succeeded           |
    +---------------------+    +---------------------+

    (manual capture flow)
              |
              v
    +---------------------+
    | requires_capture    |-->(capture)--> succeeded
    +---------------------+
```

Any state can transition to `canceled` via explicit cancellation. Failed payments return to `requires_payment_method`.

---

## Creating a PaymentIntent

Create a PaymentIntent as soon as you know the amount (e.g., when the customer begins checkout). Store the ID in your data model to retrieve and reuse for interrupted checkouts.

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Basic creation
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,           // Amount in smallest currency unit (cents for USD)
  currency: 'usd',
  // Let Stripe determine which payment methods to show
  automatic_payment_methods: {
    enabled: true,
  },
});

// Return client_secret to the frontend
const clientSecret = paymentIntent.client_secret;
```

### Full Creation with All Common Options

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  // Required
  amount: 2499,                    // $24.99 in cents
  currency: 'usd',

  // Payment method configuration
  automatic_payment_methods: {
    enabled: true,
  },
  // OR explicitly specify types (not recommended for most cases):
  // payment_method_types: ['card', 'us_bank_account'],

  // Customer association
  customer: 'cus_xxx',            // Attach to existing customer
  receipt_email: 'user@example.com',

  // Statement descriptor (max 22 chars)
  statement_descriptor: 'MYSTORE',
  statement_descriptor_suffix: 'ORDER 123',

  // Business metadata
  metadata: {
    order_id: 'order_abc123',
    product_type: 'subscription_upgrade',
  },

  // Capture behavior
  capture_method: 'automatic',     // or 'manual' for auth-then-capture

  // Future usage (saves payment method for later)
  setup_future_usage: 'off_session',

  // Confirmation behavior
  confirmation_method: 'automatic', // or 'manual' for server-side confirm

  // Description (visible in Dashboard)
  description: 'Order #abc123 - Premium Plan',

  // Shipping information
  shipping: {
    name: 'Jenny Rosen',
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
  },

  // Transfer data (for Connect platforms)
  // transfer_data: {
  //   destination: 'acct_xxx',
  //   amount: 2000,
  // },
}, {
  // Always include an idempotency key for creation
  idempotencyKey: `payment-order-abc123`,
});
```

### Key Parameters Reference

| Parameter | Type | Description |
|-----------|------|-------------|
| `amount` | integer | Amount in smallest currency unit (required) |
| `currency` | string | Three-letter ISO currency code (required) |
| `automatic_payment_methods` | object | Enable dynamic payment method selection |
| `payment_method_types` | string[] | Explicit list of payment method types |
| `customer` | string | Customer ID to associate |
| `description` | string | Visible in Dashboard |
| `metadata` | object | Up to 50 key-value pairs (key max 40 chars, value max 500 chars) |
| `receipt_email` | string | Email for Stripe receipts |
| `statement_descriptor` | string | Custom bank statement text (max 22 chars) |
| `statement_descriptor_suffix` | string | Appended to account descriptor |
| `capture_method` | string | `'automatic'` or `'manual'` |
| `confirmation_method` | string | `'automatic'` or `'manual'` |
| `setup_future_usage` | string | `'on_session'` or `'off_session'` |
| `off_session` | boolean | Indicates off-session payment |
| `shipping` | object | Shipping details |
| `transfer_data` | object | Connect platform transfer info |

---

## Client Secret Handling

The `client_secret` is returned from a PaymentIntent and allows the client to access non-sensitive fields (status, amount, currency) while hiding sensitive ones (metadata, customer).

### Security Requirements

- **Never** log the client secret
- **Never** embed it in URLs
- **Never** expose it to anyone other than the customer
- **Always** ensure TLS on pages that include the client secret

### Delivery to Frontend

**Single-Page Applications** (recommended):

```typescript
// Server endpoint
app.post('/create-payment-intent', async (req, res) => {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: req.body.amount,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  });
  res.json({ clientSecret: paymentIntent.client_secret });
});

// Client-side fetch
const response = await fetch('/create-payment-intent', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ amount: 1099 }),
});
const { clientSecret } = await response.json();
```

**Server-Side Rendering**: Embed directly in the HTML template via a template variable. Never place it in a URL parameter.

---

## Confirming a PaymentIntent

### Client-Side Confirmation (Most Common)

```typescript
// Using Stripe.js with Payment Element
const { error, paymentIntent } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/payment/status',
  },
});

if (error) {
  // Show error to customer
  // error.type will be 'card_error' or 'validation_error'
  showError(error.message);
} else if (paymentIntent?.status === 'succeeded') {
  // Payment succeeded (only if redirect: 'if_required' is used)
  showSuccess();
}
```

### With Redirect Control

```typescript
// Prevent automatic redirect (useful for SPAs)
const { error, paymentIntent } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/payment/status',
  },
  redirect: 'if_required', // Only redirect if the payment method requires it
});

// If no redirect happened, check status directly
if (!error && paymentIntent) {
  switch (paymentIntent.status) {
    case 'succeeded':
      showSuccess();
      break;
    case 'processing':
      showProcessing();
      break;
    case 'requires_payment_method':
      showError('Payment failed. Please try another method.');
      break;
  }
}
```

---

## Server-Side vs Client-Side Confirmation

### Client-Side Confirmation (Default)

The customer's browser confirms the payment using `stripe.confirmPayment()`. This is the standard approach for web integrations.

```typescript
// Client confirms
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: { return_url: 'https://example.com/status' },
});
```

### Server-Side Confirmation

Used for mobile apps, custom integrations, or when you need to run business logic before confirming.

```typescript
// 1. Create with manual confirmation
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  payment_method: 'pm_xxx',       // Attach method during creation
  confirmation_method: 'manual',
  confirm: false,                  // Don't confirm yet
});

// 2. Run business logic (validate inventory, check fraud, etc.)
const inventoryAvailable = await checkInventory(orderId);

if (inventoryAvailable) {
  // 3. Confirm server-side
  const confirmed = await stripe.paymentIntents.confirm(paymentIntent.id, {
    return_url: 'https://example.com/status',
  });

  if (confirmed.status === 'requires_action') {
    // Send client_secret to frontend for 3DS handling
    res.json({
      requiresAction: true,
      clientSecret: confirmed.client_secret,
    });
  } else if (confirmed.status === 'succeeded') {
    res.json({ success: true });
  }
} else {
  await stripe.paymentIntents.cancel(paymentIntent.id);
  res.json({ error: 'Out of stock' });
}
```

### Confirm-on-Create Shortcut

```typescript
// Create and confirm in one call
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  payment_method: 'pm_xxx',
  customer: 'cus_xxx',
  confirm: true,                   // Confirm immediately
  off_session: true,               // No customer present
  automatic_payment_methods: {
    enabled: true,
    allow_redirects: 'never',      // Off-session cannot redirect
  },
});
```

---

## Manual vs Automatic Capture

### Automatic Capture (Default)

Funds are captured immediately upon successful confirmation:

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  capture_method: 'automatic',     // This is the default
  automatic_payment_methods: { enabled: true },
});
// After customer confirms -> status becomes 'succeeded'
// Funds are captured immediately
```

### Manual Capture (Authorize Then Capture)

Separate authorization from capture. Useful for:
- Verifying inventory before charging
- Calculating final amounts (tips, shipping adjustments)
- Hotel/rental pre-authorizations
- Marketplace order confirmation

```typescript
// 1. Create with manual capture
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  capture_method: 'manual',
  automatic_payment_methods: { enabled: true },
}, {
  idempotencyKey: `auth-order-${orderId}`,
});

// 2. Customer confirms on frontend...
// Status becomes 'requires_capture'

// 3. Capture the full amount
const captured = await stripe.paymentIntents.capture(paymentIntent.id);

// OR capture a partial amount
const partialCapture = await stripe.paymentIntents.capture(paymentIntent.id, {
  amount_to_capture: 3000, // Capture $30 of $50 authorized
});
// Remaining $20 is automatically released
```

### Manual Capture Constraints

| Constraint | Details |
|-----------|---------|
| Capture window | 7 days for card payments (authorization expires) |
| Partial capture | Allowed; remaining amount is released automatically |
| Multiple captures | Not supported; you can only capture once |
| Over-capture | Not allowed; capture amount must be <= authorized amount |
| Authorization holds | Customer sees a pending charge on their statement |

---

## Updating a PaymentIntent

If cart contents or amounts change, update the existing PaymentIntent instead of creating a new one:

```typescript
const updatedIntent = await stripe.paymentIntents.update('pi_xxx', {
  amount: 2499,         // New amount
  metadata: {
    order_id: 'order_456',
    updated_at: new Date().toISOString(),
  },
});
```

### What You Can Update

| Field | Updatable? | Notes |
|-------|-----------|-------|
| `amount` | Yes | Before confirmation |
| `currency` | Yes | Before confirmation |
| `metadata` | Yes | Any time before succeeding |
| `description` | Yes | Any time |
| `receipt_email` | Yes | Any time |
| `shipping` | Yes | Any time |
| `payment_method` | Yes | Before confirmation |
| `statement_descriptor_suffix` | Yes | Before confirmation |
| `setup_future_usage` | Yes | Before confirmation |
| `transfer_data` | No | Set at creation only |

**Important**: Updating metadata on a PaymentIntent does NOT update metadata on charges already created from it.

---

## Canceling a PaymentIntent

```typescript
// Simple cancellation
const canceledIntent = await stripe.paymentIntents.cancel('pi_xxx');

// With a cancellation reason
const canceledIntent = await stripe.paymentIntents.cancel('pi_xxx', {
  cancellation_reason: 'requested_by_customer',
  // Options: 'duplicate', 'fraudulent', 'requested_by_customer', 'abandoned'
});
```

### Cancellation Rules

- You can cancel a PaymentIntent in any state except `succeeded`
- Canceling releases any authorized funds (for manual capture)
- Canceled PaymentIntents cannot be re-confirmed
- Always cancel unused PaymentIntents to keep your Dashboard clean

---

## Handling requires_action

When a PaymentIntent enters `requires_action`, the customer must complete additional steps (usually 3D Secure authentication).

### Automatic Handling with Payment Element

```typescript
// stripe.confirmPayment() handles requires_action automatically
// It shows the 3DS modal and processes the result
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/payment/status',
  },
});
// Stripe.js manages the entire 3DS flow
```

### Manual Handling

```typescript
const { error, paymentIntent } = await stripe.confirmCardPayment(clientSecret);

if (paymentIntent?.status === 'requires_action') {
  // Handle the required action
  const { error: actionError, paymentIntent: updatedIntent } =
    await stripe.handleCardAction(clientSecret);

  if (actionError) {
    showError('Authentication failed. Please try again.');
  } else if (updatedIntent.status === 'requires_confirmation') {
    // After 3DS, confirm on server
    const response = await fetch('/confirm-payment', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ paymentIntentId: updatedIntent.id }),
    });
    const result = await response.json();
    if (result.success) {
      showSuccess();
    }
  }
}
```

### Server-Side Action Handling

```typescript
// After client completes 3DS, confirm server-side if needed
app.post('/confirm-payment', async (req, res) => {
  const { paymentIntentId } = req.body;

  const paymentIntent = await stripe.paymentIntents.confirm(paymentIntentId);

  if (paymentIntent.status === 'succeeded') {
    res.json({ success: true });
  } else {
    res.json({ success: false, status: paymentIntent.status });
  }
});
```

---

## Verifying Payment Status

### On the Return URL Page

```typescript
// Client-side: extract PaymentIntent info from URL
const clientSecret = new URLSearchParams(window.location.search).get(
  'payment_intent_client_secret'
);

if (clientSecret) {
  const { paymentIntent } = await stripe.retrievePaymentIntent(clientSecret);

  switch (paymentIntent?.status) {
    case 'succeeded':
      showMessage('Payment succeeded!');
      break;
    case 'processing':
      showMessage('Your payment is processing.');
      break;
    case 'requires_payment_method':
      showMessage('Your payment was not successful, please try again.');
      break;
    default:
      showMessage('Something went wrong.');
      break;
  }
}
```

### Server-Side Verification

```typescript
const paymentIntent = await stripe.paymentIntents.retrieve('pi_xxx');

switch (paymentIntent.status) {
  case 'succeeded':
    // Fulfill order
    await fulfillOrder(paymentIntent.metadata.order_id);
    break;
  case 'requires_capture':
    // Manual capture flow - capture when ready
    await stripe.paymentIntents.capture('pi_xxx');
    break;
  case 'requires_payment_method':
    // Payment failed
    const error = paymentIntent.last_payment_error;
    console.error(`Payment failed: ${error?.message}`);
    break;
  case 'requires_action':
    // Needs customer authentication
    break;
  case 'processing':
    // Async method - wait for webhook
    break;
}
```

### Via Webhooks (Recommended for Fulfillment)

```typescript
// Always use webhooks as the primary fulfillment trigger
app.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'] as string,
    process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (event.type === 'payment_intent.succeeded') {
    const paymentIntent = event.data.object as Stripe.PaymentIntent;
    fulfillOrder(paymentIntent.metadata.order_id);
  }

  res.json({ received: true });
});
```

---

## Idempotency

Always include idempotency keys on PaymentIntent creation and other mutating operations.

```typescript
import { v4 as uuidv4 } from 'uuid';

// Derive keys from business identifiers (preferred)
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 1099,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
    metadata: { order_id: orderId },
  },
  {
    idempotencyKey: `create-payment-order-${orderId}`,
  }
);

// For captures
await stripe.paymentIntents.capture('pi_xxx', undefined, {
  idempotencyKey: `capture-order-${orderId}`,
});

// For refunds
await stripe.refunds.create(
  { payment_intent: 'pi_xxx' },
  { idempotencyKey: `refund-order-${orderId}` }
);
```

### Idempotency Key Behavior

| Scenario | Result |
|----------|--------|
| First request | Executes normally, result cached |
| Same key, same params | Returns cached result |
| Same key, different params | Returns error |
| After 24+ hours | Key expires, fresh request |
| Failed validation | Key NOT consumed (safe to retry) |
| 500 error | Cached and returned for same key |

---

## Metadata

Attach up to 50 key-value pairs of custom data to a PaymentIntent.

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
  metadata: {
    order_id: 'order_abc123',
    customer_name: 'Jenny Rosen',
    product_sku: 'SKU-12345',
    campaign: 'summer_sale_2026',
  },
});
```

### Metadata Rules

| Rule | Limit |
|------|-------|
| Maximum keys | 50 per object |
| Key length | 40 characters |
| Value length | 500 characters |
| Copied to charges | Yes (at charge creation time) |
| Updates propagate | No (updating PI metadata does not update existing charges) |
| Searchable in Dashboard | Yes |
| Visible in reports | Yes |

### What NOT to Store in Metadata

- PII (personally identifiable information)
- Card numbers, CVCs, or tokens
- API keys or secrets
- Passwords or authentication credentials

Metadata is not encrypted at rest.

---

## Expanding Objects

Retrieve related objects in a single API call using `expand`:

```typescript
// Expand the payment method details
const paymentIntent = await stripe.paymentIntents.retrieve('pi_xxx', {
  expand: ['payment_method', 'customer', 'latest_charge'],
});

// Access expanded objects directly
console.log(paymentIntent.payment_method.card.last4);  // '4242'
console.log(paymentIntent.customer.email);             // 'jenny@example.com'
console.log(paymentIntent.latest_charge.receipt_url);

// Expand on creation
const pi = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  customer: 'cus_xxx',
  automatic_payment_methods: { enabled: true },
  expand: ['customer'],
});

// Expand nested fields
const piWithChargeDetails = await stripe.paymentIntents.retrieve('pi_xxx', {
  expand: ['latest_charge.balance_transaction'],
});
```

### Commonly Expanded Fields

| Field | Returns |
|-------|---------|
| `payment_method` | Full PaymentMethod object |
| `customer` | Full Customer object |
| `latest_charge` | Most recent Charge object |
| `latest_charge.balance_transaction` | Balance transaction details |
| `invoice` | Associated Invoice (subscription payments) |

---

## Statement Descriptors

Customize what appears on the customer's bank statement.

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  // Static descriptor (max 22 chars total)
  statement_descriptor: 'MYSTORE',
  // Dynamic suffix (appended to account default)
  statement_descriptor_suffix: 'ORDER 123',
  automatic_payment_methods: { enabled: true },
});
```

### Descriptor Rules

| Rule | Details |
|------|---------|
| Maximum length | 22 characters total |
| Forbidden characters | `< > ' " *` |
| Suffix behavior | Appended to account default with `*` separator |
| Character budget | Suffix consumes characters from the 22-char limit |
| Visibility | May take 1-2 billing cycles to appear |

---

## Off-Session Payments

Charge a saved payment method without the customer present.

```typescript
try {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 1099,
    currency: 'usd',
    customer: 'cus_xxx',
    payment_method: 'pm_xxx',
    off_session: true,
    confirm: true,
    automatic_payment_methods: {
      enabled: true,
      allow_redirects: 'never', // Off-session cannot redirect
    },
  }, {
    idempotencyKey: `off-session-charge-${orderId}`,
  });

  if (paymentIntent.status === 'succeeded') {
    console.log('Off-session payment succeeded');
  }
} catch (err: any) {
  if (err.code === 'authentication_required') {
    // Card requires 3DS - bring customer back on-session
    const paymentIntentId = err.raw.payment_intent.id;
    await sendAuthenticationEmail(paymentIntentId);
  } else if (err.code === 'card_declined') {
    // Card was declined
    await notifyPaymentFailed(err.raw.payment_intent.id);
  } else {
    throw err;
  }
}
```

---

## Common Pitfalls

1. **Creating new PaymentIntents on cart changes**: Update the existing PaymentIntent instead. Creating new ones leads to orphaned intents and potential double charges.

2. **Exposing the client secret**: Never log it, embed it in URLs, or expose it beyond the customer session. Always use TLS.

3. **Missing idempotency keys**: Without them, network retries can create duplicate payments.

4. **Relying on redirect for fulfillment**: Always use webhooks as the primary fulfillment trigger. Customers may close browsers before redirects complete.

5. **Ignoring `processing` status**: Bank transfers and other async methods stay in `processing` until confirmed. Always handle `payment_intent.succeeded` and `payment_intent.payment_failed` webhooks.

6. **Not handling `requires_action`**: Some payment methods require 3DS or redirect-based authentication. If you skip this, payments will stall.

7. **Forgetting to cancel unused PaymentIntents**: Uncanceled intents clutter your Dashboard. Cancel any PaymentIntent the customer abandons.

8. **Hardcoding `payment_method_types`**: Use `automatic_payment_methods: { enabled: true }` to let Stripe dynamically show relevant methods based on customer location and currency.

9. **Storing sensitive data in metadata**: Metadata is not encrypted at rest. Never store card numbers, passwords, or secrets.

10. **Not expanding related objects**: Making multiple API calls when one call with `expand` would suffice wastes quota and adds latency.
