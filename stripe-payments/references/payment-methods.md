# Stripe Payment Methods

> Complete reference for all payment method types: cards, wallets, bank debits, bank redirects, buy now pay later, vouchers, real-time payments. Includes setup, currency support, and special handling for each.

---

## Table of Contents

1. [Overview](#overview)
2. [Dynamic Payment Methods](#dynamic-payment-methods)
3. [Cards](#cards)
4. [Wallets](#wallets)
5. [Bank Debits](#bank-debits)
6. [Bank Redirects](#bank-redirects)
7. [Bank Transfers](#bank-transfers)
8. [Buy Now Pay Later](#buy-now-pay-later)
9. [Real-Time Payments](#real-time-payments)
10. [Vouchers](#vouchers)
11. [PaymentMethod Object Structure](#paymentmethod-object-structure)
12. [Managing Payment Methods](#managing-payment-methods)
13. [Reusability Reference](#reusability-reference)
14. [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe supports a wide range of payment methods across categories. Each method has different characteristics for notification timing, reusability, geographic availability, and integration requirements.

| Category | Examples | Notification | Reusable |
|----------|----------|-------------|----------|
| Cards | Visa, Mastercard, Amex | Immediate | Yes |
| Wallets | Apple Pay, Google Pay, Link | Immediate | Varies |
| Bank Debits | ACH, SEPA, BECS, BACS | Delayed | Yes |
| Bank Redirects | iDEAL, Bancontact, Sofort, EPS | Varies | No |
| Bank Transfers | ACH Credit, Wire, SEPA Credit | Delayed | No |
| Buy Now Pay Later | Klarna, Afterpay, Affirm | Immediate | No |
| Real-Time Payments | FPX, PayNow, PromptPay, Pix | Near-immediate | No |
| Vouchers | Boleto, OXXO, Konbini | Delayed (days) | No |

---

## Dynamic Payment Methods

The recommended approach is to use `automatic_payment_methods` which dynamically shows relevant payment methods based on customer location, currency, and transaction amount.

```typescript
// Server: enable automatic payment methods
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'eur',
  automatic_payment_methods: {
    enabled: true,
  },
});
```

Manage which methods appear via the **Stripe Dashboard > Settings > Payment methods** without code changes. This is preferred over hardcoding `payment_method_types`.

### Explicit Payment Method Types

Only use when you need precise control:

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'eur',
  payment_method_types: [
    'card',
    'ideal',
    'sepa_debit',
    'bancontact',
    'sofort',
  ],
});
```

---

## Cards

### Supported Networks

| Network | Regions | Notes |
|---------|---------|-------|
| Visa | Global | Most widely accepted |
| Mastercard | Global | |
| American Express | Global | Higher interchange fees |
| Discover | US, Canada | |
| Diners Club | Global | |
| JCB | Asia Pacific, Global | Japanese card network |
| UnionPay | China, Global | Chinese card network |
| Cartes Bancaires | Europe (France) | French domestic network |
| Interac | Canada | Canadian debit network |
| Eftpos | Australia | Australian debit network |

### Card Setup

Cards work automatically with `automatic_payment_methods`:

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});
```

### Saving Cards for Future Use

```typescript
// During payment
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'usd',
  customer: 'cus_xxx',
  setup_future_usage: 'off_session', // Save for future charges
  automatic_payment_methods: { enabled: true },
});

// Without a payment (SetupIntent)
const setupIntent = await stripe.setupIntents.create({
  customer: 'cus_xxx',
  automatic_payment_methods: { enabled: true },
  usage: 'off_session',
});
```

### Card-Specific Properties

```typescript
// After a successful payment, inspect card details
const paymentIntent = await stripe.paymentIntents.retrieve('pi_xxx', {
  expand: ['payment_method'],
});

const card = paymentIntent.payment_method.card;
console.log(card.brand);      // 'visa'
console.log(card.last4);      // '4242'
console.log(card.exp_month);  // 12
console.log(card.exp_year);   // 2027
console.log(card.funding);    // 'credit', 'debit', 'prepaid', 'unknown'
console.log(card.country);    // 'US'
console.log(card.fingerprint); // Unique card identifier
```

### Test Card Numbers

| Card Number | Scenario |
|-------------|----------|
| `4242 4242 4242 4242` | Successful payment |
| `4000 0025 0000 3155` | Requires 3D Secure |
| `4000 0000 0000 9995` | Declined (insufficient funds) |
| `4000 0000 0000 0002` | Declined (generic) |
| `4000 0000 0000 0069` | Declined (expired card) |
| `4000 0000 0000 0127` | Declined (incorrect CVC) |
| `4000 0000 0000 0119` | Declined (processing error) |
| `5555 5555 5555 4444` | Mastercard success |
| `3782 822463 10005` | Amex success |
| `6011 1111 1111 1117` | Discover success |
| `3056 9309 0259 04` | Diners Club success |
| `3566 0020 2036 0505` | JCB success |
| `6200 0000 0000 0005` | UnionPay success |

---

## Wallets

### Apple Pay

| Property | Value |
|----------|-------|
| Regions | Global |
| Currencies | 135+ |
| Reusable | Yes (via tokenized card) |
| Setup | Domain verification required |

```typescript
// Apple Pay works automatically through the Payment Element
// No special server-side configuration needed

// Domain verification (one-time setup):
// 1. Download the domain association file from Stripe Dashboard
// 2. Host at: https://yourdomain.com/.well-known/apple-developer-merchantid-domain-association
// 3. Register domain in Stripe Dashboard > Settings > Payment methods > Apple Pay

// To verify programmatically:
const domain = await stripe.applePayDomains.create({
  domain_name: 'example.com',
});
```

### Google Pay

| Property | Value |
|----------|-------|
| Regions | Global |
| Currencies | 135+ |
| Reusable | Yes (via tokenized card) |
| Setup | No special setup required |

```typescript
// Google Pay works automatically through the Payment Element
// Enable in Dashboard > Settings > Payment methods
// No domain verification needed
```

### Link (Stripe's One-Click Checkout)

| Property | Value |
|----------|-------|
| Regions | US, Global (expanding) |
| Currencies | USD and others |
| Reusable | Yes |
| Setup | Automatic with Payment Element |

```typescript
// Link is automatically available when using Payment Element
// Customers can save and reuse payment details across Link-enabled merchants

// Use the Link Authentication Element for email-first checkout
const linkAuthElement = elements.create('linkAuthentication', {
  defaultValues: { email: 'customer@example.com' },
});
linkAuthElement.mount('#link-authentication-element');
```

### Cash App Pay

| Property | Value |
|----------|-------|
| Regions | US |
| Currencies | USD |
| Reusable | Yes |
| Setup | Enable in Dashboard |

### PayPal

| Property | Value |
|----------|-------|
| Regions | Global (200+ markets) |
| Currencies | 25+ |
| Reusable | Yes |
| Setup | Connect PayPal account in Dashboard |

### Alipay

| Property | Value |
|----------|-------|
| Regions | China, Asia Pacific |
| Currencies | CNY, AUD, CAD, EUR, GBP, HKD, JPY, SGD, USD |
| Reusable | No |
| Setup | Enable in Dashboard |

### WeChat Pay

| Property | Value |
|----------|-------|
| Regions | China, Asia Pacific |
| Currencies | CNY, AUD, CAD, EUR, GBP, HKD, JPY, SGD, USD |
| Reusable | No |
| Setup | Enable in Dashboard |

### GrabPay

| Property | Value |
|----------|-------|
| Regions | Singapore, Malaysia |
| Currencies | SGD, MYR |
| Reusable | No |
| Setup | Enable in Dashboard |

---

## Bank Debits

### ACH Direct Debit

| Property | Value |
|----------|-------|
| Regions | US |
| Currencies | USD |
| Reusable | Yes |
| Notification | Delayed (3-5 business days) |
| Disputes | Yes (up to 60 days) |

```typescript
// ACH works with automatic_payment_methods
// OR explicitly:
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  payment_method_types: ['us_bank_account'],
  customer: 'cus_xxx',
});

// ACH requires mandate acceptance
// The Payment Element handles this automatically

// For saving ACH for future use:
const setupIntent = await stripe.setupIntents.create({
  customer: 'cus_xxx',
  payment_method_types: ['us_bank_account'],
  payment_method_options: {
    us_bank_account: {
      financial_connections: {
        permissions: ['payment_method', 'balances'],
      },
    },
  },
});
```

**Special handling**: ACH payments are not immediate. The PaymentIntent status goes to `processing` and you must listen for `payment_intent.succeeded` or `payment_intent.payment_failed` webhooks. ACH also has dispute risk for up to 60 days.

### SEPA Direct Debit

| Property | Value |
|----------|-------|
| Regions | EU (SEPA zone) |
| Currencies | EUR |
| Reusable | Yes |
| Notification | Delayed (5-14 business days) |
| Mandate | Required |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'eur',
  payment_method_types: ['sepa_debit'],
  customer: 'cus_xxx',
  mandate_data: {
    customer_acceptance: {
      type: 'online',
      online: {
        ip_address: req.ip,
        user_agent: req.headers['user-agent'],
      },
    },
  },
});
```

**Special handling**: SEPA requires mandate acceptance. The Payment Element displays the mandate text automatically. Payments take 5-14 business days to confirm. Disputes are possible for up to 8 weeks (or 13 months for unauthorized debits).

### BECS Direct Debit (Australia)

| Property | Value |
|----------|-------|
| Regions | Australia |
| Currencies | AUD |
| Reusable | Yes |
| Notification | Delayed (3-5 business days) |

### BACS Direct Debit (UK)

| Property | Value |
|----------|-------|
| Regions | United Kingdom |
| Currencies | GBP |
| Reusable | Yes |
| Notification | Delayed (3-5 business days) |

---

## Bank Redirects

Bank redirect methods redirect the customer to their bank's online service to authenticate and approve the payment.

### iDEAL

| Property | Value |
|----------|-------|
| Regions | Netherlands |
| Currencies | EUR |
| Reusable | No (but can save as SEPA mandate) |
| Flow | Redirect to bank |

```typescript
// iDEAL with automatic_payment_methods
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'eur',
  automatic_payment_methods: { enabled: true },
});

// iDEAL payments generate a SEPA Direct Debit mandate that can be reused
// Set setup_future_usage to save the resulting SEPA mandate
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1099,
  currency: 'eur',
  payment_method_types: ['ideal'],
  customer: 'cus_xxx',
  setup_future_usage: 'off_session',
});
```

### Bancontact

| Property | Value |
|----------|-------|
| Regions | Belgium |
| Currencies | EUR |
| Reusable | No (but can save as SEPA mandate) |
| Flow | Redirect to bank |

### Sofort

| Property | Value |
|----------|-------|
| Regions | Austria, Belgium, Germany, Netherlands, Spain |
| Currencies | EUR |
| Reusable | No (can generate SEPA mandate) |
| Flow | Redirect to bank |
| Notification | Delayed (2-14 days for confirmation) |

**Special handling**: Sofort payments enter `processing` status and take days to confirm. Always handle via webhooks.

### giropay

| Property | Value |
|----------|-------|
| Regions | Germany |
| Currencies | EUR |
| Reusable | No |
| Flow | Redirect to bank |

### EPS

| Property | Value |
|----------|-------|
| Regions | Austria |
| Currencies | EUR |
| Reusable | No |
| Flow | Redirect to bank |

### Przelewy24 (P24)

| Property | Value |
|----------|-------|
| Regions | Poland |
| Currencies | EUR, PLN |
| Reusable | No |
| Flow | Redirect to bank |

### FPX

| Property | Value |
|----------|-------|
| Regions | Malaysia |
| Currencies | MYR |
| Reusable | No |
| Flow | Redirect to bank |

---

## Bank Transfers

Customers send funds via bank transfer (wire transfer, ACH credit). Stripe creates a virtual bank account for each customer.

| Method | Region | Currency |
|--------|--------|----------|
| ACH Credit Transfer | US | USD |
| Wire Transfer | US | USD |
| SEPA Credit Transfer | EU | EUR |
| UK Bank Transfer | UK | GBP |
| Japan Bank Transfer (Furikomi) | Japan | JPY |
| Mexico Bank Transfer | Mexico | MXN |

```typescript
// Bank transfer payments
const paymentIntent = await stripe.paymentIntents.create({
  amount: 50000,
  currency: 'usd',
  payment_method_types: ['customer_balance'],
  payment_method_data: {
    type: 'customer_balance',
  },
  payment_method_options: {
    customer_balance: {
      funding_type: 'bank_transfer',
      bank_transfer: {
        type: 'us_bank_transfer',
      },
    },
  },
  customer: 'cus_xxx',
});
```

**Special handling**: Bank transfers are delayed. The customer receives bank account details and must initiate the transfer themselves. Listen for `payment_intent.succeeded` webhook. Well-suited for large B2B transactions.

---

## Buy Now Pay Later

### Klarna

| Property | Value |
|----------|-------|
| Regions | US, UK, EU, AU, NZ, CA |
| Currencies | USD, GBP, EUR, AUD, NZD, CAD, SEK, NOK, DKK, PLN, CHF |
| Reusable | No |
| Notification | Immediate |
| Options | Pay in 4, Pay in 30 days, Financing |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,  // Minimum varies by country
  currency: 'usd',
  payment_method_types: ['klarna'],
  // Klarna requires these fields:
  payment_method_options: {
    klarna: {
      preferred_locale: 'en-US',
    },
  },
});
```

**Special handling**: Klarna has minimum and maximum amount requirements that vary by country. Klarna also requires specific product/order data for some flows. Payment is immediate to the merchant even though the customer pays in installments.

### Afterpay / Clearpay

| Property | Value |
|----------|-------|
| Regions | US, UK, AU, NZ, CA, EU |
| Currencies | USD, GBP, AUD, NZD, CAD, EUR |
| Reusable | No |
| Notification | Immediate |
| Options | Pay in 4 installments |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  payment_method_types: ['afterpay_clearpay'],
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
});
```

**Special handling**: Afterpay requires shipping address for most transactions. Has order amount limits (typically $2,000 USD max). Immediate notification to merchant.

### Affirm

| Property | Value |
|----------|-------|
| Regions | US, CA |
| Currencies | USD, CAD |
| Reusable | No |
| Notification | Immediate |
| Options | Pay in 4, Monthly payments (3-60 months) |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000, // Minimum $50 USD
  currency: 'usd',
  payment_method_types: ['affirm'],
});
```

**Special handling**: Affirm has a minimum of $50 USD and maximum of $30,000 USD. Requires product category information for some transactions. Payment is immediate to merchant.

### Zip (Previously Quadpay)

| Property | Value |
|----------|-------|
| Regions | US |
| Currencies | USD |
| Reusable | No |
| Notification | Immediate |

---

## Real-Time Payments

### Pix

| Property | Value |
|----------|-------|
| Regions | Brazil |
| Currencies | BRL |
| Reusable | No |
| Notification | Near-immediate |
| Expiry | QR code expires (configurable) |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'brl',
  payment_method_types: ['pix'],
  payment_method_options: {
    pix: {
      expires_after_seconds: 86400, // 24 hours
    },
  },
});
```

### PromptPay

| Property | Value |
|----------|-------|
| Regions | Thailand |
| Currencies | THB |
| Reusable | No |
| Notification | Near-immediate |

### PayNow

| Property | Value |
|----------|-------|
| Regions | Singapore |
| Currencies | SGD |
| Reusable | No |
| Notification | Near-immediate |

### PayTo

| Property | Value |
|----------|-------|
| Regions | Australia |
| Currencies | AUD |
| Reusable | Yes |
| Notification | Near-immediate |

### UPI (Unified Payments Interface)

| Property | Value |
|----------|-------|
| Regions | India |
| Currencies | INR |
| Reusable | No |
| Notification | Near-immediate |
| Availability | By invitation only |

---

## Vouchers

Voucher-based methods generate a payment code that the customer takes to a physical location to pay with cash.

### Boleto

| Property | Value |
|----------|-------|
| Regions | Brazil |
| Currencies | BRL |
| Reusable | No |
| Notification | Delayed (1-3 business days) |
| Expiry | Configurable (default 3 days) |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'brl',
  payment_method_types: ['boleto'],
  payment_method_options: {
    boleto: {
      expires_after_days: 3,
    },
  },
});
```

**Special handling**: Boleto generates a slip with a barcode. Customer pays at banks, ATMs, or authorized retail locations. Payment confirmation takes 1-3 business days. High abandonment rate since payment is not immediate.

### OXXO

| Property | Value |
|----------|-------|
| Regions | Mexico |
| Currencies | MXN |
| Reusable | No |
| Notification | Delayed (1-3 business days) |
| Expiry | Configurable |

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 50000,  // Amount in centavos
  currency: 'mxn',
  payment_method_types: ['oxxo'],
  payment_method_options: {
    oxxo: {
      expires_after_days: 3,
    },
  },
});
```

**Special handling**: OXXO generates a voucher with a barcode. Customer pays at any OXXO convenience store. Minimum 10 MXN, maximum 10,000 MXN per transaction.

### Konbini

| Property | Value |
|----------|-------|
| Regions | Japan |
| Currencies | JPY |
| Reusable | No |
| Notification | Delayed |
| Stores | 7-Eleven, Lawson, FamilyMart, Mini Stop, Daily Yamazaki, Seicomart |

### Multibanco

| Property | Value |
|----------|-------|
| Regions | Portugal |
| Currencies | EUR |
| Reusable | No |
| Notification | Delayed |

---

## PaymentMethod Object Structure

```typescript
interface PaymentMethod {
  id: string;                     // 'pm_xxx'
  object: 'payment_method';
  type: string;                   // 'card', 'us_bank_account', etc.
  created: number;                // Unix timestamp
  customer: string | null;        // Customer ID if attached
  livemode: boolean;

  // Billing details
  billing_details: {
    name: string | null;
    email: string | null;
    phone: string | null;
    address: {
      line1: string | null;
      line2: string | null;
      city: string | null;
      state: string | null;
      postal_code: string | null;
      country: string | null;
    };
  };

  // Type-specific details (only one present based on type)
  card?: {
    brand: string;
    last4: string;
    exp_month: number;
    exp_year: number;
    funding: string;
    country: string;
    fingerprint: string;
    networks: { available: string[]; preferred: string | null };
  };
  us_bank_account?: {
    account_holder_type: string;
    account_type: string;
    bank_name: string;
    financial_connections_account: string;
    fingerprint: string;
    last4: string;
    routing_number: string;
  };
  sepa_debit?: {
    bank_code: string;
    branch_code: string;
    country: string;
    fingerprint: string;
    last4: string;
  };
  // ... other type-specific hashes
}
```

---

## Managing Payment Methods

### Create (Server-Side, Testing Only)

```typescript
// Typically created client-side for PCI compliance
// Server-side creation only for testing or PCI SAQ-D merchants
const paymentMethod = await stripe.paymentMethods.create({
  type: 'card',
  card: {
    number: '4242424242424242',
    exp_month: 12,
    exp_year: 2027,
    cvc: '123',
  },
  billing_details: { name: 'Jenny Rosen' },
});
```

### Attach to Customer

```typescript
const attached = await stripe.paymentMethods.attach('pm_xxx', {
  customer: 'cus_xxx',
});
```

### Detach from Customer

```typescript
const detached = await stripe.paymentMethods.detach('pm_xxx');
```

### List Customer's Payment Methods

```typescript
// All payment methods
const allMethods = await stripe.paymentMethods.list({
  customer: 'cus_xxx',
});

// Filtered by type
const cards = await stripe.paymentMethods.list({
  customer: 'cus_xxx',
  type: 'card',
});

const bankAccounts = await stripe.paymentMethods.list({
  customer: 'cus_xxx',
  type: 'us_bank_account',
});
```

### Update Payment Method

```typescript
const updated = await stripe.paymentMethods.update('pm_xxx', {
  billing_details: {
    name: 'Jennifer Rosen',
    email: 'jennifer@example.com',
  },
  // Control redisplay
  allow_redisplay: 'always', // 'always', 'limited', 'unspecified'
});
```

### Set Default Payment Method

```typescript
await stripe.customers.update('cus_xxx', {
  invoice_settings: {
    default_payment_method: 'pm_xxx',
  },
});
```

---

## Reusability Reference

| Payment Method | Reusable | Save Approach |
|---------------|----------|---------------|
| Cards | Yes | `setup_future_usage` or SetupIntent |
| Apple Pay | Yes | Via tokenized card |
| Google Pay | Yes | Via tokenized card |
| Link | Yes | Automatic |
| ACH Direct Debit | Yes | SetupIntent |
| SEPA Direct Debit | Yes | SetupIntent with mandate |
| BECS Direct Debit | Yes | SetupIntent with mandate |
| BACS Direct Debit | Yes | SetupIntent with mandate |
| Cash App Pay | Yes | `setup_future_usage` |
| PayPal | Yes | `setup_future_usage` |
| PayTo | Yes | SetupIntent |
| iDEAL | No* | *Creates reusable SEPA mandate |
| Bancontact | No* | *Creates reusable SEPA mandate |
| Sofort | No* | *Creates reusable SEPA mandate |
| Klarna | No | Single-use only |
| Afterpay | No | Single-use only |
| Affirm | No | Single-use only |
| Boleto | No | Single-use only |
| OXXO | No | Single-use only |
| giropay | No | Single-use only |
| EPS | No | Single-use only |
| P24 | No | Single-use only |
| Pix | No | Single-use only |

---

## Common Pitfalls

1. **Hardcoding payment method types**: Use `automatic_payment_methods: { enabled: true }` to let Stripe dynamically show relevant methods. Manage via Dashboard.

2. **Not handling delayed notifications**: Bank debits, bank transfers, and vouchers do not confirm immediately. Always handle `processing` status and listen for webhooks.

3. **Ignoring dispute windows**: ACH has a 60-day dispute window. SEPA has 8 weeks (or 13 months for unauthorized). Factor this into your risk management.

4. **Missing mandates for bank debits**: SEPA, BECS, and BACS require mandate acceptance. The Payment Element handles this automatically, but custom integrations must include mandate text.

5. **Forgetting amount limits**: Buy Now Pay Later methods have minimum and maximum transaction amounts. Affirm requires at least $50 USD. OXXO maxes at 10,000 MXN.

6. **Not collecting required data**: Afterpay requires shipping address. Klarna may require product details. Bank debits require customer name and email.

7. **Treating all methods as immediate**: Only cards, wallets, and BNPL confirm immediately. All other methods have varying confirmation delays.

8. **Not testing each payment method**: Each method has a different UI flow. Test redirect-based, modal-based, and voucher-based flows separately.

9. **Ignoring currency restrictions**: Each payment method supports specific currencies. iDEAL only works with EUR. ACH only works with USD. Verify currency support before enabling methods.

10. **Not handling the `requires_action` status for bank redirects**: Bank redirect methods require the customer to be redirected to their bank. Ensure your `return_url` handles the redirect back correctly.
