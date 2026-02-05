# 3D Secure and SCA

> Complete reference for 3D Secure (3DS) authentication: when triggered, SCA requirements, exemptions, requesting 3DS, handling authentication flows, off-session payments, mandate collection, and testing.

---

## Table of Contents

1. [Overview](#overview)
2. [When 3DS is Triggered](#when-3ds-is-triggered)
3. [SCA Regulatory Requirements](#sca-regulatory-requirements)
4. [How 3DS Works with Payment Intents](#how-3ds-works-with-payment-intents)
5. [Automatic 3DS Handling](#automatic-3ds-handling)
6. [Manual 3DS Handling](#manual-3ds-handling)
7. [Requesting 3DS Explicitly](#requesting-3ds-explicitly)
8. [SCA Exemptions](#sca-exemptions)
9. [Off-Session Payments and 3DS](#off-session-payments-and-3ds)
10. [Mandate Collection](#mandate-collection)
11. [Saving Cards with SCA Optimization](#saving-cards-with-sca-optimization)
12. [Radar Rules for 3DS](#radar-rules-for-3ds)
13. [3DS Authentication Results](#3ds-authentication-results)
14. [Testing 3DS](#testing-3ds)
15. [Common Pitfalls](#common-pitfalls)

---

## Overview

3D Secure (3DS) is an authentication protocol that adds an additional security layer to card transactions. It verifies the legitimate cardholder through methods like:

- One-time passcodes sent via SMS
- App-based authentication (push notifications)
- Biometric verification (fingerprint, face ID)
- Password-based challenges

**3DS2** is the current version, providing a frictionless authentication flow where possible, compared to the older 3DS1 which always required a redirect.

### Benefits

| Benefit | Description |
|---------|-------------|
| Fraud reduction | Verifies cardholder identity |
| Liability shift | Fraud liability shifts from merchant to card issuer |
| Regulatory compliance | Satisfies SCA requirements |
| Higher approval rates | Issuers are more likely to approve authenticated transactions |

---

## When 3DS is Triggered

3DS is triggered in the following scenarios:

### Automatic Triggers

1. **Regulatory requirement**: SCA-regulated transactions (EEA, UK)
2. **Issuer request**: The card-issuing bank requires authentication
3. **Stripe Radar**: Stripe's fraud system recommends authentication
4. **High-risk indicators**: Unusual transaction patterns

### Stripe's Decision Flow

```
Transaction initiated
  ├── Is SCA required by regulation?
  │   └── Yes → Trigger 3DS
  ├── Does the issuer require 3DS?
  │   └── Yes → Trigger 3DS
  ├── Does Radar recommend 3DS?
  │   └── Yes → Trigger 3DS
  ├── Is an exemption applicable?
  │   └── Yes → Request exemption (may still get challenged)
  └── No triggers → Process without 3DS
```

---

## SCA Regulatory Requirements

Strong Customer Authentication (SCA) is a regulatory requirement in the following regions:

| Region | Status | Notes |
|--------|--------|-------|
| EEA (European Economic Area) | Required | In effect since September 14, 2019 |
| United Kingdom | Required | Post-Brexit, UK has its own SCA rules |
| India | Required | RBI mandate for recurring payments |
| Japan | Recommended | Increasing adoption |
| Australia | Recommended | For online card-not-present transactions |

### What SCA Requires

SCA requires two of the following three authentication factors:

1. **Something the customer knows**: Password, PIN
2. **Something the customer has**: Phone, hardware token
3. **Something the customer is**: Fingerprint, face recognition

### SCA-Regulated Transaction Types

| Transaction Type | SCA Required? |
|-----------------|---------------|
| Customer-initiated online payment | Yes |
| Recurring payment (first) | Yes |
| Recurring payment (subsequent) | No (with mandate) |
| Merchant-initiated transaction | No (with mandate) |
| Mail/phone order (MOTO) | No |
| One-leg-out (card from non-EEA) | No |

---

## How 3DS Works with Payment Intents

The PaymentIntent status flow with 3DS:

```
requires_payment_method
        |
   (attach card)
        |
        v
requires_confirmation
        |
    (confirm)
        |
        v
requires_action          ← 3DS authentication needed
        |
(customer authenticates)
        |
   ┌────┴────┐
   |         |
   v         v
succeeded   requires_payment_method
(auth ok)   (auth failed)
```

When a PaymentIntent enters `requires_action`, the `next_action` field contains the authentication details:

```typescript
// PaymentIntent with requires_action status
{
  "status": "requires_action",
  "next_action": {
    "type": "use_stripe_sdk",
    "use_stripe_sdk": {
      "type": "three_d_secure_redirect",
      "stripe_js": "https://js.stripe.com/...",
      "three_d_secure_2_source": "src_xxx"
    }
  }
}
```

---

## Automatic 3DS Handling

The easiest approach: let Stripe.js handle 3DS automatically through `confirmPayment()`.

### With Payment Element (Recommended)

```typescript
// Server: create PaymentIntent (3DS handled automatically)
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  automatic_payment_methods: { enabled: true },
});

// Client: Stripe.js handles 3DS modal/redirect
const { error, paymentIntent: result } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/payment/status',
  },
});

// If 3DS is needed:
// 1. Stripe.js shows the 3DS authentication modal automatically
// 2. Customer completes authentication
// 3. PaymentIntent transitions to 'succeeded' or 'requires_payment_method'
// 4. Customer is redirected to return_url

if (error) {
  // Authentication failed or was canceled
  showError(error.message);
}
```

### With Checkout Sessions

```typescript
// 3DS is fully automatic in Checkout Sessions
// No special configuration needed
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
// Stripe handles 3DS within the Checkout page
```

---

## Manual 3DS Handling

For cases where you need explicit control over the 3DS flow.

### Using handleCardAction

```typescript
// Step 1: Confirm the payment
const { error, paymentIntent } = await stripe.confirmCardPayment(clientSecret, {
  payment_method: 'pm_xxx',
});

if (error) {
  showError(error.message);
  return;
}

// Step 2: Check if 3DS is required
if (paymentIntent.status === 'requires_action') {
  // Step 3: Handle the 3DS challenge
  const { error: actionError, paymentIntent: updatedPI } =
    await stripe.handleCardAction(clientSecret);

  if (actionError) {
    // Customer failed authentication or canceled
    showError('Authentication failed. Please try another payment method.');
    return;
  }

  if (updatedPI.status === 'requires_confirmation') {
    // Step 4: Confirm on server after successful 3DS
    const response = await fetch('/api/confirm-payment', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ paymentIntentId: updatedPI.id }),
    });

    const result = await response.json();
    if (result.error) {
      showError(result.error);
    } else {
      showSuccess();
    }
  } else if (updatedPI.status === 'succeeded') {
    showSuccess();
  }
}
```

### Server-Side Confirmation After 3DS

```typescript
app.post('/api/confirm-payment', async (req, res) => {
  const { paymentIntentId } = req.body;

  try {
    const paymentIntent = await stripe.paymentIntents.confirm(paymentIntentId);

    if (paymentIntent.status === 'succeeded') {
      res.json({ success: true });
    } else if (paymentIntent.status === 'requires_action') {
      // Rare: another round of authentication needed
      res.json({
        requiresAction: true,
        clientSecret: paymentIntent.client_secret,
      });
    } else {
      res.json({ error: `Unexpected status: ${paymentIntent.status}` });
    }
  } catch (err: any) {
    res.json({ error: err.message });
  }
});
```

---

## Requesting 3DS Explicitly

You can explicitly request 3DS authentication using Stripe Radar rules or PaymentIntent parameters.

### Via Radar Rules

In the Stripe Dashboard, create Radar rules to request 3DS:

```
# Request 3DS for transactions over $100
Request 3D Secure if :amount_in_usd: > 10000

# Request 3DS for new customers
Request 3D Secure if :is_new_customer:

# Request 3DS for specific countries
Request 3D Secure if :card_country: in ('DE', 'FR', 'IT')

# Request 3DS for high-risk scores
Request 3D Secure if :risk_score: >= 75
```

### Via PaymentIntent Options

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  payment_method: 'pm_xxx',
  payment_method_options: {
    card: {
      request_three_d_secure: 'any',
      // 'any' - Request 3DS if supported by the card
      // 'automatic' - Stripe decides (default)
      // 'challenge' - Request a challenge (not just frictionless)
    },
  },
  automatic_payment_methods: { enabled: true },
});
```

### Via Confirmation

```typescript
const confirmed = await stripe.paymentIntents.confirm('pi_xxx', {
  payment_method_options: {
    card: {
      request_three_d_secure: 'any',
    },
  },
});
```

---

## SCA Exemptions

Stripe can request exemptions from SCA for eligible transactions. The issuing bank decides whether to grant the exemption.

### Exemption Types

| Exemption | Criteria | How Stripe Handles |
|-----------|----------|-------------------|
| **Low-value** | Under EUR 30 (cumulative limit: 5 transactions or EUR 100) | Automatic |
| **Low-risk (TRA)** | Based on acquirer's fraud rates | Automatic with Radar |
| **Merchant-initiated** | Recurring charges with prior mandate | Automatic with `off_session` |
| **Corporate cards** | B2B payments with corporate/virtual cards | Automatic |
| **Recurring fixed-amount** | Same amount, same merchant, recurring | Automatic with subscriptions |

### How Exemptions Work

```
Transaction initiated
  ├── Stripe identifies eligible exemption
  ├── Stripe requests exemption from issuer
  │   ├── Exemption granted → Payment proceeds without 3DS
  │   └── Exemption denied → 3DS triggered (soft decline)
  │       └── Customer authenticates → Payment proceeds
  └── No exemption applicable → Normal 3DS flow
```

### Automatic Exemption Handling

Stripe applies exemptions automatically when using the Payment Intents API. No special configuration needed:

```typescript
// Stripe handles exemptions automatically
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1500,  // EUR 15 - may qualify for low-value exemption
  currency: 'eur',
  automatic_payment_methods: { enabled: true },
});
```

### Handling Soft Declines

When an exemption is denied, Stripe automatically retries with 3DS:

```typescript
// This is handled transparently by Stripe
// If an exemption request is denied:
// 1. Stripe receives a soft decline
// 2. Stripe automatically retries with 3DS
// 3. The customer sees the 3DS challenge
// 4. Payment proceeds after authentication
```

---

## Off-Session Payments and 3DS

Off-session payments (merchant-initiated transactions) can sometimes trigger 3DS. This requires bringing the customer back online to authenticate.

### Creating Off-Session Payments

```typescript
try {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 1099,
    currency: 'eur',
    customer: 'cus_xxx',
    payment_method: 'pm_xxx',
    off_session: true,
    confirm: true,
    automatic_payment_methods: {
      enabled: true,
      allow_redirects: 'never', // Cannot redirect off-session
    },
  });

  if (paymentIntent.status === 'succeeded') {
    console.log('Off-session payment succeeded');
  }
} catch (err: any) {
  if (err.code === 'authentication_required') {
    // 3DS required - need to bring customer back
    const paymentIntentId = err.raw.payment_intent.id;
    await handleAuthenticationRequired(paymentIntentId);
  } else {
    throw err;
  }
}
```

### Recovery Flow for Off-Session 3DS

```typescript
async function handleAuthenticationRequired(paymentIntentId: string) {
  // Option 1: Create a Checkout Session to recover
  const session = await stripe.checkout.sessions.create({
    payment_intent: paymentIntentId,
    mode: 'payment',
    success_url: 'https://example.com/payment-recovered',
    cancel_url: 'https://example.com/payment-failed',
  });

  // Option 2: Send the customer a link to complete on your site
  const paymentIntent = await stripe.paymentIntents.retrieve(paymentIntentId);
  const clientSecret = paymentIntent.client_secret;

  // Send email/notification to customer with link containing client_secret
  await sendRecoveryEmail({
    customerEmail: 'customer@example.com',
    recoveryUrl: `https://example.com/recover-payment?secret=${clientSecret}`,
  });
}
```

### Recovery Page (Client-Side)

```typescript
// On the recovery page
const clientSecret = new URLSearchParams(window.location.search).get('secret');

if (clientSecret) {
  const { error, paymentIntent } = await stripe.confirmPayment({
    clientSecret,
    confirmParams: {
      return_url: 'https://example.com/payment-recovered',
    },
  });

  if (error) {
    showError(error.message);
  }
}
```

---

## Mandate Collection

Mandates authorize you to make future charges without the customer being present. Required for off-session payments under SCA.

### During Payment (Implicit Mandate)

```typescript
// setup_future_usage creates an implicit mandate
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  customer: 'cus_xxx',
  setup_future_usage: 'off_session', // Triggers SCA upfront for future use
  automatic_payment_methods: { enabled: true },
});
```

### Via SetupIntent (Explicit Mandate)

```typescript
const setupIntent = await stripe.setupIntents.create({
  customer: 'cus_xxx',
  automatic_payment_methods: { enabled: true },
  usage: 'off_session', // Authenticates upfront
  // Explicit mandate data (optional but recommended)
  mandate_data: {
    customer_acceptance: {
      type: 'online',
      online: {
        ip_address: '203.0.113.42',
        user_agent: 'Mozilla/5.0...',
      },
    },
  },
});
```

### Mandate Requirements for Off-Session Charging

When saving cards for off-session use, your checkout flow should:

1. **Display clear terms** explaining how the card will be charged
2. **Collect explicit consent** (checkbox or equivalent)
3. **Document the mandate** including:
   - Customer authorization for merchant-initiated charges
   - Expected payment frequency
   - Amount determination method
   - Cancellation policy

### Example Consent UI Text

```
"I authorize [Company Name] to charge my payment method for future
purchases. I can update or remove my payment method at any time in
my account settings."
```

---

## Saving Cards with SCA Optimization

When saving a card during payment, use `setup_future_usage` to trigger SCA upfront. This way, future off-session charges are less likely to require authentication.

```typescript
// Trigger SCA now so future charges don't need it
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  customer: 'cus_xxx',
  setup_future_usage: 'off_session',
  automatic_payment_methods: { enabled: true },
});

// Later: off-session charge (usually no 3DS needed)
const futurePayment = await stripe.paymentIntents.create({
  amount: 3000,
  currency: 'eur',
  customer: 'cus_xxx',
  payment_method: 'pm_xxx',
  off_session: true,
  confirm: true,
  automatic_payment_methods: {
    enabled: true,
    allow_redirects: 'never',
  },
});
```

### SetupIntent for Save-Only Flow

```typescript
// When saving a card without a payment
const setupIntent = await stripe.setupIntents.create({
  customer: 'cus_xxx',
  automatic_payment_methods: { enabled: true },
  usage: 'off_session', // Triggers SCA upfront
});

// Client: confirm the setup
const { error } = await stripe.confirmSetup({
  elements,
  confirmParams: {
    return_url: 'https://example.com/setup/complete',
  },
});
```

---

## Radar Rules for 3DS

Stripe Radar allows you to create custom rules to control when 3DS is requested.

### Rule Types

| Rule | Effect |
|------|--------|
| `Request 3D Secure if ...` | Triggers 3DS authentication |
| `Block if ...` | Blocks the transaction entirely |
| `Allow if ...` | Skips Radar review |
| `Review if ...` | Flags for manual review |

### Example Rules

```
# Always request 3DS for high-risk scores
Request 3D Secure if :risk_score: >= 65

# Request 3DS for international transactions
Request 3D Secure if :card_country: != :ip_country:

# Request 3DS for transactions over a threshold
Request 3D Secure if :amount_in_usd: > 25000

# Request 3DS for prepaid cards
Request 3D Secure if :card_funding: = 'prepaid'

# Request 3DS for first-time customers
Request 3D Secure if :is_new_customer:

# Request 3DS for specific email domains
Request 3D Secure if :email_domain: in ('freemail.com', 'tempmail.org')
```

---

## 3DS Authentication Results

### Checking 3DS Results on Charges

```typescript
const charge = await stripe.charges.retrieve('ch_xxx', {
  expand: ['payment_method_details'],
});

const threeDSecure = charge.payment_method_details?.card?.three_d_secure;

if (threeDSecure) {
  console.log('3DS version:', threeDSecure.version);
  console.log('Authentication flow:', threeDSecure.authentication_flow);
  console.log('Result:', threeDSecure.result);
  console.log('Result reason:', threeDSecure.result_reason);
}
```

### 3DS Result Values

| Result | Meaning |
|--------|---------|
| `authenticated` | Successfully authenticated |
| `attempted` | 3DS attempted but not supported by card |
| `not_supported` | Card does not support 3DS |
| `failed` | Authentication failed |
| `processing_error` | Error during authentication |

### Authentication Flow Values

| Flow | Meaning |
|------|---------|
| `frictionless` | Authenticated without customer interaction |
| `challenge` | Customer completed a challenge |

### Liability Shift

```typescript
// Check if liability shift occurred
const paymentIntent = await stripe.paymentIntents.retrieve('pi_xxx', {
  expand: ['latest_charge'],
});

const outcome = paymentIntent.latest_charge?.outcome;
console.log('Risk level:', outcome?.risk_level);
console.log('Seller message:', outcome?.seller_message);

// Liability shift info is in the three_d_secure object
const threeDSecure =
  paymentIntent.latest_charge?.payment_method_details?.card?.three_d_secure;

// 'authenticated' and 'attempted' results provide liability shift
const hasLiabilityShift =
  threeDSecure?.result === 'authenticated' ||
  threeDSecure?.result === 'attempted';
```

---

## Testing 3DS

### Test Cards for 3DS

| Card Number | 3DS Behavior |
|-------------|-------------|
| `4242 4242 4242 4242` | No 3DS required |
| `4000 0025 0000 3155` | Requires 3DS authentication (always succeeds) |
| `4000 0000 0000 3220` | Requires 3DS 2 authentication |
| `4000 0000 0000 3063` | Requires 3DS authentication (always fails) |
| `4000 0000 0000 3055` | Supports 3DS but not required |
| `4000 0027 6000 3184` | Requires 3DS, frictionless flow |
| `4000 0000 0000 3097` | 3DS required, authentication fails |

### Testing Off-Session 3DS

```typescript
// Use the 3DS-required test card to test recovery flow
const setupIntent = await stripe.setupIntents.create({
  customer: 'cus_xxx',
  payment_method_types: ['card'],
  usage: 'off_session',
});

// Confirm with a 3DS-required card on the client
// Then try an off-session charge - it will require authentication
```

### Testing with Stripe CLI

```bash
# Trigger a payment that requires authentication
stripe trigger payment_intent.requires_action

# Forward webhook events to your local server
stripe listen --forward-to localhost:4242/webhook

# Watch for 3DS-related events
stripe listen --events payment_intent.requires_action,payment_intent.succeeded,payment_intent.payment_failed
```

---

## Common Pitfalls

1. **Not handling `requires_action` status**: If your code does not handle this status, 3DS-triggered payments will stall indefinitely.

2. **Using `handleCardAction` instead of `confirmPayment`**: For most integrations, `confirmPayment()` handles 3DS automatically. Only use `handleCardAction()` if you need manual control.

3. **Forgetting off-session 3DS recovery**: Off-session payments can require authentication. Always implement a recovery flow that brings the customer back online.

4. **Not saving with SCA optimization**: When saving cards for future off-session use, always use `setup_future_usage: 'off_session'` or a SetupIntent with `usage: 'off_session'` to trigger SCA upfront.

5. **Missing mandates for recurring charges**: Without proper mandate establishment, recurring off-session charges may be declined by issuers requiring SCA.

6. **Testing only with non-3DS cards**: Always test with 3DS-required test cards (`4000 0025 0000 3155`) to verify your authentication flows work correctly.

7. **Ignoring the 3DS failure case**: Not all customers will successfully complete 3DS. Handle the failure gracefully and offer alternative payment methods.

8. **Requesting 3DS unnecessarily**: Requesting 3DS for every transaction adds friction. Use it strategically based on risk scores, transaction amounts, and regulatory requirements.

9. **Not checking 3DS results**: After a successful 3DS payment, check the `three_d_secure` result to verify authentication status and liability shift.

10. **Confusing 3DS1 and 3DS2**: 3DS2 (the current version) supports frictionless authentication. Most modern cards support 3DS2. The fallback to 3DS1 is decreasing.
