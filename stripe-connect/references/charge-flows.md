# Stripe Connect Charge Flows

> Direct charges, destination charges, and separate charges and transfers (SCT): code for each, when to use, statement descriptor control, refund behavior, and fee handling.

---

## Table of Contents

1. [Overview](#overview)
2. [Direct Charges](#direct-charges)
3. [Destination Charges](#destination-charges)
4. [Separate Charges and Transfers (SCT)](#separate-charges-and-transfers-sct)
5. [The on_behalf_of Parameter](#the-on_behalf_of-parameter)
6. [Comparison Table](#comparison-table)
7. [Statement Descriptor Control](#statement-descriptor-control)
8. [Refund Behavior](#refund-behavior)
9. [Dispute Handling](#dispute-handling)
10. [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Connect offers three charge flow patterns. The choice impacts fund flow, liability, refund handling, and statement descriptors.

```
Direct Charges       -> Charge created ON the connected account
Destination Charges  -> Charge on platform, immediate transfer to ONE connected account
SCT                  -> Charge on platform, separate transfers to MULTIPLE connected accounts
```

---

## Direct Charges

Payments are created directly on the connected account using the `Stripe-Account` header. The charge appears on the connected account's balance, not the platform's.

### How It Works

1. Platform creates a PaymentIntent or Checkout Session using the `stripeAccount` option
2. Funds land in connected account's balance
3. Platform collects a fee via `application_fee_amount`
4. Connected account's statement descriptor appears to the customer

### Fund Flow

```
Customer pays $10.00
  -> Connected Account receives: $8.18 ($10.00 - $0.59 Stripe fees - $1.23 app fee)
  -> Platform receives: $1.23 (application fee)
  -> Stripe receives: $0.59 (processing fee)
```

### Code Examples

#### PaymentIntent (Direct)

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Create a direct charge on the connected account
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 1000,                    // $10.00
    currency: 'usd',
    application_fee_amount: 123,     // $1.23 platform fee
    automatic_payment_methods: { enabled: true },
  },
  { stripeAccount: 'acct_connected_id' }  // Key: stripeAccount header
);
```

#### Checkout Session (Direct)

```typescript
const session = await stripe.checkout.sessions.create(
  {
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: { name: 'Product Name' },
          unit_amount: 1000,
        },
        quantity: 1,
      },
    ],
    payment_intent_data: {
      application_fee_amount: 123,
    },
    mode: 'payment',
    success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
    cancel_url: 'https://example.com/cancel',
  },
  { stripeAccount: 'acct_connected_id' }
);
```

#### Client-Side (React with Payment Element)

```typescript
import { loadStripe } from '@stripe/stripe-js';
import { Elements, PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js';

function DirectChargeCheckout({
  clientSecret,
  connectedAccountId,
}: {
  clientSecret: string;
  connectedAccountId: string;
}) {
  // Initialize Stripe.js with the connected account
  const stripePromise = loadStripe('pk_test_...', {
    stripeAccount: connectedAccountId,
  });

  return (
    <Elements stripe={stripePromise} options={{ clientSecret }}>
      <PaymentForm />
    </Elements>
  );
}

function PaymentForm() {
  const stripe = useStripe();
  const elements = useElements();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: 'https://example.com/success',
      },
    });

    if (error) {
      console.error('Payment failed:', error.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button type="submit" disabled={!stripe}>Pay</button>
    </form>
  );
}
```

### Key Requirements

- Connected account must have `card_payments` capability active
- All API calls must use the `stripeAccount` option (maps to `Stripe-Account` header)
- Only works with Standard, Express, and Custom accounts

### When to Use

- SaaS platforms where connected accounts are the primary merchants
- Customers are primarily aware of the connected account, not the platform
- Connected accounts have full Dashboard access (Standard accounts)
- You want the connected account's statement descriptor to appear

---

## Destination Charges

The charge is created on the platform's account and a portion is immediately transferred to a connected account.

### How It Works

1. Platform creates a PaymentIntent with `transfer_data.destination`
2. Funds land in platform's balance
3. Specified amount or remainder (after `application_fee_amount`) transfers to connected account
4. Platform's statement descriptor appears to customer (unless `on_behalf_of` is set)

### Fund Flow

**Method A: Application Fee** (platform keeps a fee, transfers the rest)

```
Customer pays $10.00 (app fee: $1.23)
  -> Connected Account receives: $8.77 ($10.00 - $1.23)
  -> Platform receives: $0.64 ($1.23 app fee - $0.59 Stripe fees)
  -> Stripe receives: $0.59
```

**Method B: Transfer Amount** (platform specifies exact transfer)

```
Customer pays $10.00 (transfer amount: $8.77)
  -> Connected Account receives: $8.77
  -> Platform receives: $0.64 ($10.00 - $8.77 - $0.59 Stripe fees)
  -> Stripe receives: $0.59
```

### Code Examples

#### Method A: Application Fee Amount

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Destination charge with application fee
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1000,                              // $10.00
  currency: 'usd',
  application_fee_amount: 123,               // $1.23 platform fee
  transfer_data: {
    destination: 'acct_connected_id',        // Connected account receives the rest
  },
});
```

#### Method B: Transfer Amount

```typescript
// Destination charge with explicit transfer amount
const paymentIntent = await stripe.paymentIntents.create({
  amount: 1000,                              // $10.00
  currency: 'usd',
  transfer_data: {
    amount: 877,                             // $8.77 to connected account
    destination: 'acct_connected_id',
  },
});
// Platform keeps $10.00 - $8.77 - Stripe fees
```

#### Checkout Session (Destination)

```typescript
// With application fee
const session = await stripe.checkout.sessions.create({
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: { name: 'T-shirt' },
        unit_amount: 1000,
      },
      quantity: 1,
    },
  ],
  payment_intent_data: {
    application_fee_amount: 123,
    transfer_data: {
      destination: 'acct_connected_id',
    },
  },
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

#### With on_behalf_of

```typescript
// Use connected account's statement descriptor and settlement
const session = await stripe.checkout.sessions.create({
  line_items: [/* ... */],
  payment_intent_data: {
    application_fee_amount: 123,
    on_behalf_of: 'acct_connected_id',     // Connected account is settlement merchant
    transfer_data: {
      destination: 'acct_connected_id',
    },
  },
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### When to Use

- Marketplaces (home rentals, rideshare)
- Single connected account per transaction
- Platform wants to control the payment experience
- Works with Express and Custom accounts (not Standard)

---

## Separate Charges and Transfers (SCT)

The charge and transfers are fully decoupled. Charge is on the platform; separate transfer(s) go to connected accounts.

### How It Works

1. Platform creates a charge (PaymentIntent/Checkout Session) with a `transfer_group`
2. Funds land in platform's balance
3. Platform creates one or more separate Transfers linked by `transfer_group`
4. Transfer amounts do not need to match the charge amount
5. Transfers can happen asynchronously after the charge succeeds

### Fund Flow

```
Customer pays $100.00
  -> Platform balance: $100.00 - $3.20 Stripe fees = $96.80
  -> Transfer to Restaurant (acct_restaurant): $35.00
  -> Transfer to Driver (acct_driver): $8.00
  -> Platform keeps: $96.80 - $35.00 - $8.00 = $53.80
```

### Code Examples

#### Step 1: Create Charge with Transfer Group

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

const session = await stripe.checkout.sessions.create({
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: { name: `Order #${orderId}` },
        unit_amount: 10000, // $100.00
      },
      quantity: 1,
    },
  ],
  payment_intent_data: {
    transfer_group: `ORDER_${orderId}`,  // Links charges and transfers
  },
  mode: 'payment',
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

#### Step 2: Create Transfers (after payment succeeds)

```typescript
// Transfer to restaurant
const transfer1 = await stripe.transfers.create({
  amount: 3500,                           // $35.00
  currency: 'usd',
  destination: 'acct_restaurant',
  transfer_group: `ORDER_${orderId}`,     // Same transfer group
});

// Transfer to driver
const transfer2 = await stripe.transfers.create({
  amount: 800,                            // $8.00
  currency: 'usd',
  destination: 'acct_driver',
  transfer_group: `ORDER_${orderId}`,
});

// Platform keeps the rest minus Stripe fees
```

#### Using source_transaction for Safety

```typescript
// Transfer only processes after the charge's funds are available
// This prevents negative balance issues
const transfer = await stripe.transfers.create({
  amount: 7000,
  currency: 'usd',
  destination: 'acct_connected',
  source_transaction: 'ch_1234567890',   // Specific charge ID
});
```

#### Complete SCT Workflow

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Step 1: Create charge
async function createOrderCharge(orderId: string, amount: number) {
  const paymentIntent = await stripe.paymentIntents.create({
    amount,
    currency: 'usd',
    transfer_group: `ORDER_${orderId}`,
    automatic_payment_methods: { enabled: true },
  });

  return paymentIntent;
}

// Step 2: Distribute funds (called from webhook after payment succeeds)
async function distributeOrderFunds(
  orderId: string,
  chargeId: string,
  distributions: Array<{ accountId: string; amount: number }>,
) {
  const transfers = await Promise.all(
    distributions.map((dist) =>
      stripe.transfers.create({
        amount: dist.amount,
        currency: 'usd',
        destination: dist.accountId,
        transfer_group: `ORDER_${orderId}`,
        source_transaction: chargeId,   // Ensures funds are available first
      })
    )
  );

  return transfers;
}

// Step 3: Handle in webhook
async function handlePaymentSuccess(paymentIntent: Stripe.PaymentIntent) {
  const orderId = paymentIntent.transfer_group?.replace('ORDER_', '');
  if (!orderId) return;

  const chargeId = paymentIntent.latest_charge as string;

  await distributeOrderFunds(orderId, chargeId, [
    { accountId: 'acct_restaurant', amount: 3500 },
    { accountId: 'acct_driver', amount: 800 },
  ]);
}
```

### When to Use

- One-to-many splits (delivery platform: store + driver)
- Many-to-one relationships (carpool ride-hailing)
- Charges created before the destination account is known
- Transfers before payment is processed (ad networks)
- Transfer amounts exceeding associated payment amounts
- Any scenario requiring multi-party fund splitting

---

## The on_behalf_of Parameter

Available for destination charges and SCT. When set to a connected account ID, Stripe automatically:

- Settles charges in the connected account's country and currency
- Applies the connected account's country-specific fee structure
- Uses the connected account's statement descriptor
- Uses the connected account's address/phone on customer statements
- Pays out the connected account per its `delay_days` setting
- Minimizes currency conversions for cross-border transactions

```typescript
// Destination charge with on_behalf_of
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  application_fee_amount: 200,
  on_behalf_of: 'acct_connected_id',       // Settlement merchant
  transfer_data: {
    destination: 'acct_connected_id',
  },
});

// SCT with on_behalf_of
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  on_behalf_of: 'acct_connected_id',
  transfer_group: 'ORDER_100',
});
```

### Geographic Requirement

If platform and connected account are not in the same region, you **must** use `on_behalf_of` for destination charges and SCT.

Cross-border transfers are supported between: US, Canada, UK, EEA, and Switzerland.

---

## Comparison Table

| Feature | Direct | Destination | SCT |
|---------|--------|-------------|-----|
| Charge appears on | Connected account | Platform | Platform |
| Multiple recipients | No | No | **Yes** |
| Statement descriptor | Connected account | Platform* | Platform* |
| Refund liability | Connected account | Platform | Platform |
| Dispute liability | Connected account | Platform | Platform |
| Stripe fee payer | Connected account | Platform | Platform |
| Deferred transfers | N/A | No | **Yes** |
| Works with Standard | Yes | No | No |
| Works with Express | Yes | Yes | Yes |
| Works with Custom | Yes | Yes | Yes |
| on_behalf_of | N/A | Yes | Yes |
| application_fee_amount | Yes | Yes | No (implicit) |
| transfer_data | No | Yes | No |
| transfer_group | No | No | Yes |

*With `on_behalf_of`, connected account's descriptor is used instead.

---

## Statement Descriptor Control

| Charge Type | Without on_behalf_of | With on_behalf_of |
|-------------|---------------------|-------------------|
| Direct | Connected account's descriptor | N/A |
| Destination | Platform's descriptor | Connected account's descriptor |
| SCT | Platform's descriptor | Connected account's descriptor |

### Setting Descriptors

```typescript
// Set on connected account
await stripe.accounts.update('acct_xxx', {
  settings: {
    payments: {
      statement_descriptor: 'SELLER NAME',
      statement_descriptor_prefix: 'SELLER',
    },
  },
});

// Override per-charge (direct charges only)
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 1000,
    currency: 'usd',
    statement_descriptor: 'CUSTOM DESCRIPTOR',
    statement_descriptor_suffix: 'ORDER 123',
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Refund Behavior

### Direct Charges

- Debited from the **connected account's** balance
- If insufficient funds, refund status becomes `pending` and processes automatically once balance is sufficient
- Application fee is automatically refunded to the platform unless specified otherwise

```typescript
// Refund a direct charge
const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_xxx',
    // Optionally keep the application fee
    refund_application_fee: false,
  },
  { stripeAccount: 'acct_connected_id' }
);
```

### Destination Charges

- Debited from the **platform's** balance
- Platform can reverse transfers to recover refund costs

```typescript
// Full refund with transfer reversal
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  reverse_transfer: true,              // Reverse the transfer to connected account
  refund_application_fee: true,        // Also refund the application fee
});

// Partial refund
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: 500,                         // Partial refund of $5.00
  reverse_transfer: true,
});
```

### SCT

- Debited from the **platform's** balance
- Platform must manually reverse transfers to recover costs

```typescript
// Refund the charge
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
});

// Reverse transfers separately
const reversal1 = await stripe.transfers.createReversal('tr_restaurant', {
  amount: 3500,  // Full reversal
});

const reversal2 = await stripe.transfers.createReversal('tr_driver', {
  amount: 800,   // Full reversal
});
```

---

## Dispute Handling

### Direct Charges

- Disputed amount debited from **connected account** balance, not platform
- Dispute fee billed per platform configuration

### Destination Charges and SCT

- Platform balance is automatically debited for disputed amount **and** dispute fee
- Platform can reverse transfers to connected accounts to recover costs

```typescript
// In webhook handler for charge.dispute.created
async function handleDispute(dispute: Stripe.Dispute) {
  const chargeId = dispute.charge as string;
  const charge = await stripe.charges.retrieve(chargeId, {
    expand: ['transfer'],
  });

  if (charge.transfer) {
    // Reverse the transfer to recover disputed funds
    const transfer = charge.transfer as Stripe.Transfer;
    await stripe.transfers.createReversal(transfer.id, {
      amount: dispute.amount,
    });
  }
}
```

---

## Common Pitfalls

### 1. Using SCT When Destination Charges Suffice

**Problem:** SCT adds unnecessary complexity for single-recipient scenarios.

**Solution:** Default to destination charges for simple marketplace flows. Only use SCT when you need multi-party splits or deferred transfers.

### 2. Creating Transfers Without Sufficient Balance (SCT)

**Problem:** Transfers fail when platform balance is insufficient.

**Solution:** Always use `source_transaction` to link transfers to specific charges. This ensures transfers wait until charge funds are available:

```typescript
const transfer = await stripe.transfers.create({
  amount: 7000,
  currency: 'usd',
  destination: 'acct_xxx',
  source_transaction: 'ch_xxx',  // Waits for funds
});
```

### 3. Forgetting on_behalf_of for Cross-Region

**Problem:** Transfers between accounts in different regions fail without `on_behalf_of`.

**Solution:** Use `on_behalf_of` when platform and connected account are in different regions:

```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'eur',
  on_behalf_of: 'acct_eu_seller',
  transfer_data: { destination: 'acct_eu_seller' },
});
```

### 4. Not Reversing Transfers on Refund

**Problem:** Platform absorbs the full cost of refunds on destination/SCT charges without recovering from connected accounts.

**Solution:** Always set `reverse_transfer: true` on destination charge refunds, and manually reverse SCT transfers:

```typescript
// Destination charge
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  reverse_transfer: true,
});

// SCT
await stripe.transfers.createReversal('tr_xxx');
```

### 5. Confusing Statement Descriptors

**Problem:** The wrong name appears to the customer on their bank statement.

**Solution:** Understand the rules:
- Direct charges: always the connected account's descriptor
- Destination/SCT without `on_behalf_of`: platform's descriptor
- Destination/SCT with `on_behalf_of`: connected account's descriptor

### 6. Using Direct Charges with Express/Custom (Unnecessary)

**Problem:** Direct charges work with Express/Custom but may not be the best fit since the platform bears liability anyway.

**Solution:** For Express/Custom accounts, prefer destination charges or SCT since the platform already assumes liability. Direct charges make the most sense for Standard accounts where the connected account is the merchant of record.

### 7. Not Handling Pending Refunds

**Problem:** For direct charges, if the connected account has insufficient balance, the refund becomes `pending` indefinitely.

**Solution:** Monitor refund status and notify the connected account to ensure their balance can cover refunds:

```typescript
const refund = await stripe.refunds.retrieve('re_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

if (refund.status === 'pending') {
  // Notify connected account about pending refund
  console.log('Refund pending - connected account balance insufficient');
}
```
