# Stripe Connect Platform Fees

> Application fees, transfer amounts, fee calculation, collecting fees on direct vs destination charges, fee refunds, and viewing fee reports.

---

## Table of Contents

1. [Overview](#overview)
2. [Application Fees](#application-fees)
3. [Fee Collection by Charge Type](#fee-collection-by-charge-type)
4. [Transfer Amount Method](#transfer-amount-method)
5. [Implicit Fees with SCT](#implicit-fees-with-sct)
6. [Fee Calculation Patterns](#fee-calculation-patterns)
7. [Fee Refunds](#fee-refunds)
8. [Platform Pricing Models](#platform-pricing-models)
9. [Viewing Fee Reports](#viewing-fee-reports)
10. [Webhooks for Fee Tracking](#webhooks-for-fee-tracking)
11. [Common Pitfalls](#common-pitfalls)

---

## Overview

Platforms earn revenue from transactions processed through Stripe Connect. The primary mechanism is the **application fee** -- the platform's share of each transaction. There are multiple ways to collect fees depending on the charge type used.

### Key Concepts

| Concept | Description |
|---------|-------------|
| `application_fee_amount` | Explicit platform fee deducted from the charge |
| `transfer_data.amount` | Explicit transfer amount (platform keeps the difference) |
| Transfer gap (SCT) | Implicit fee: charge amount minus sum of transfers |
| Application Fee Object | `fee_xxx` -- represents the platform's collected fee |
| Application Fee Refund | `fr_xxx` -- reversal of a collected fee |

---

## Application Fees

The `application_fee_amount` parameter specifies the platform's fee in the smallest currency unit (e.g., cents for USD).

### Rules

- Must be a **positive integer**
- Must be **less than the charge amount**
- Denominated in the **smallest currency unit** (cents for USD, pence for GBP, etc.)
- Creates an `Application Fee` object (`fee_xxx`) that appears in the platform's fee reports
- For direct charges, application fees are created **asynchronously** by default

### Application Fee Object

```typescript
// The Application Fee object
interface ApplicationFee {
  id: string;                    // "fee_xxx"
  object: 'application_fee';
  account: string;               // Connected account ID
  amount: number;                // Fee amount in smallest currency unit
  amount_refunded: number;       // Amount refunded so far
  application: string;           // Platform application ID
  charge: string;                // Associated charge ID
  created: number;               // Unix timestamp
  currency: string;              // Three-letter ISO currency code
  livemode: boolean;
  refunded: boolean;             // Fully refunded?
  refunds: Stripe.ApiList<Stripe.FeeRefund>;
}
```

---

## Fee Collection by Charge Type

### Direct Charges

Platform collects fees via `application_fee_amount`. The fee is deducted from the connected account's balance and transferred to the platform.

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Direct charge with application fee
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2000,                    // $20.00
    currency: 'usd',
    application_fee_amount: 200,     // $2.00 platform fee
    automatic_payment_methods: { enabled: true },
  },
  { stripeAccount: 'acct_connected_id' }
);
```

**Fund flow ($20.00 charge, $2.00 app fee):**

```
Customer pays $20.00
  -> Connected Account: $20.00 - $0.88 (Stripe) - $2.00 (app fee) = $17.12
  -> Platform: $2.00 (application fee)
  -> Stripe: $0.88 (processing fee on connected account)
```

**Key:** Stripe fees are paid by the **connected account**, not the platform.

### Destination Charges -- Application Fee Method

Platform collects fees via `application_fee_amount`. The full charge minus the fee transfers to the connected account.

```typescript
// Destination charge with application fee
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,                    // $20.00
  currency: 'usd',
  application_fee_amount: 200,     // $2.00 platform fee
  transfer_data: {
    destination: 'acct_connected_id',
  },
});
```

**Fund flow ($20.00 charge, $2.00 app fee):**

```
Customer pays $20.00
  -> Connected Account: $20.00 - $2.00 (app fee) = $18.00
  -> Platform: $2.00 (app fee) - $0.88 (Stripe) = $1.12
  -> Stripe: $0.88 (processing fee on platform)
```

**Key:** Stripe fees are paid by the **platform** (deducted from the application fee).

### Destination Charges -- Transfer Amount Method

Platform specifies the exact amount to transfer. Platform keeps the difference.

```typescript
// Destination charge with transfer amount
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,                    // $20.00
  currency: 'usd',
  transfer_data: {
    amount: 1800,                  // $18.00 to connected account
    destination: 'acct_connected_id',
  },
});
```

**Fund flow ($20.00 charge, $18.00 transfer):**

```
Customer pays $20.00
  -> Connected Account: $18.00
  -> Platform: $20.00 - $18.00 - $0.88 (Stripe) = $1.12
  -> Stripe: $0.88 (processing fee on platform)
```

**Key:** No `Application Fee` object is created. The platform's revenue is the difference between the charge and transfer.

### Using Checkout Session

```typescript
// Checkout Session with destination charge and app fee
const session = await stripe.checkout.sessions.create({
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: { name: 'Product' },
        unit_amount: 2000,
      },
      quantity: 1,
    },
  ],
  payment_intent_data: {
    application_fee_amount: 200,
    transfer_data: {
      destination: 'acct_connected_id',
    },
  },
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});

// Checkout Session with transfer amount
const session2 = await stripe.checkout.sessions.create({
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: { name: 'Product' },
        unit_amount: 2000,
      },
      quantity: 1,
    },
  ],
  payment_intent_data: {
    transfer_data: {
      amount: 1800,
      destination: 'acct_connected_id',
    },
  },
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Implicit Fees with SCT

With separate charges and transfers, there is no `application_fee_amount`. The platform's fee is implicit -- it is the charge amount minus the sum of all transfers minus Stripe fees.

```typescript
// Charge $100.00
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_group: 'ORDER_100',
});

// Transfer $70.00 to seller
await stripe.transfers.create({
  amount: 7000,
  currency: 'usd',
  destination: 'acct_seller',
  transfer_group: 'ORDER_100',
});

// Transfer $20.00 to driver
await stripe.transfers.create({
  amount: 2000,
  currency: 'usd',
  destination: 'acct_driver',
  transfer_group: 'ORDER_100',
});

// Platform keeps: $100.00 - $70.00 - $20.00 - Stripe fees
// Approximately: $10.00 - $3.20 (Stripe) = $6.80
```

**Key:** No `Application Fee` object is created with SCT. The platform's revenue stays in the platform balance.

---

## Fee Calculation Patterns

### Percentage-Based Fee

```typescript
function calculateApplicationFee(
  chargeAmount: number,
  feePercentage: number,
): number {
  // chargeAmount is in cents
  return Math.round(chargeAmount * feePercentage);
}

// 10% platform fee on a $50.00 charge
const fee = calculateApplicationFee(5000, 0.10); // 500 cents = $5.00

const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  application_fee_amount: fee,
  transfer_data: { destination: 'acct_xxx' },
});
```

### Fixed Fee

```typescript
function calculateFixedFee(chargeAmount: number, fixedFee: number): number {
  // Ensure fee doesn't exceed charge
  return Math.min(fixedFee, chargeAmount - 1);
}

// $1.50 fixed fee
const fee = calculateFixedFee(5000, 150); // 150 cents = $1.50
```

### Percentage + Fixed Fee

```typescript
function calculateCombinedFee(
  chargeAmount: number,
  percentageFee: number,
  fixedFee: number,
): number {
  const calculated = Math.round(chargeAmount * percentageFee) + fixedFee;
  // Ensure fee doesn't exceed charge amount
  return Math.min(calculated, chargeAmount - 1);
}

// 5% + $0.50 on a $100.00 charge
const fee = calculateCombinedFee(10000, 0.05, 50); // 550 cents = $5.50
```

### Tiered Fee Structure

```typescript
interface FeeTier {
  minVolume: number;   // Minimum monthly volume (cents)
  percentage: number;  // Fee percentage for this tier
}

const tiers: FeeTier[] = [
  { minVolume: 0, percentage: 0.15 },        // 15% for < $1,000/mo
  { minVolume: 100000, percentage: 0.10 },   // 10% for $1,000-$10,000/mo
  { minVolume: 1000000, percentage: 0.07 },  // 7% for $10,000+/mo
];

function calculateTieredFee(
  chargeAmount: number,
  monthlyVolume: number,
): number {
  // Find applicable tier (highest minVolume that's <= monthlyVolume)
  const tier = [...tiers]
    .reverse()
    .find((t) => monthlyVolume >= t.minVolume) || tiers[0];

  return Math.round(chargeAmount * tier.percentage);
}
```

### Transfer Amount Calculation (Alternative to App Fee)

```typescript
function calculateTransferAmount(
  chargeAmount: number,
  platformFeePercentage: number,
): number {
  const platformFee = Math.round(chargeAmount * platformFeePercentage);
  return chargeAmount - platformFee;
}

// Platform takes 15%, seller gets 85%
const transferAmount = calculateTransferAmount(10000, 0.15); // 8500 = $85.00

const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_data: {
    amount: transferAmount,
    destination: 'acct_seller',
  },
});
```

---

## Fee Refunds

### Automatic Fee Refund (with charge refund)

When refunding a charge, you can optionally refund the application fee:

```typescript
// Refund charge and application fee
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  refund_application_fee: true,   // Refund the application fee too
});

// Refund charge but KEEP the application fee
const refund2 = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  refund_application_fee: false,  // Platform keeps its fee
});
```

### Partial Fee Refund

```typescript
// Partial charge refund with proportional fee refund
const chargeAmount = 10000;   // $100.00
const feeAmount = 1000;       // $10.00 (10% fee)
const refundAmount = 5000;    // $50.00 refund (50%)

// Proportional fee refund
const feeRefundAmount = Math.round(feeAmount * (refundAmount / chargeAmount));
// = $5.00

const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: refundAmount,
  refund_application_fee: true,  // Refunds proportional amount of fee
});
```

### Manual Fee Refund

```typescript
// Refund application fee independently
const feeRefund = await stripe.applicationFees.createRefund(
  'fee_xxx',
  {
    amount: 500,  // Partial refund of $5.00
  }
);
```

### Direct Charge Fee Refunds

For direct charges, application fee refund behavior:

```typescript
// Direct charge refund (on connected account)
const refund = await stripe.refunds.create(
  {
    payment_intent: 'pi_xxx',
    refund_application_fee: true,  // Refund fee back to connected account
  },
  { stripeAccount: 'acct_connected_id' }
);
```

### Destination Charge Fee Refunds with Transfer Reversal

```typescript
// Full refund with fee refund and transfer reversal
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  reverse_transfer: true,          // Reverse transfer to connected account
  refund_application_fee: true,    // Refund the application fee
});
```

---

## Platform Pricing Models

### Model 1: Stripe-Owned Pricing

Connected accounts pay Stripe fees directly. Platform earns via application fees, subscriptions, or other mechanisms.

- `controller.fees.payer = 'account'`
- Connected account sees Stripe fees on their dashboard
- Platform fee is separate from Stripe processing fees
- Works with Standard accounts

### Model 2: Platform-Owned Pricing (Buy Rate)

Platform purchases processing from Stripe at wholesale rates and bundles/resells to merchants at a markup.

- `controller.fees.payer = 'application'`
- Connected accounts do not see Stripe fees directly
- Platform absorbs Stripe fees and charges its own rates
- Works with Express and Custom accounts

### Setting the Pricing Model

```typescript
// Platform-owned pricing (Express/Custom)
const account = await stripe.accounts.create({
  controller: {
    fees: { payer: 'application' },         // Platform pays Stripe fees
    losses: { payments: 'application' },
    stripe_dashboard: { type: 'express' },
  },
});

// Stripe-owned pricing (Standard)
const account2 = await stripe.accounts.create({
  controller: {
    fees: { payer: 'account' },             // Account pays Stripe fees
    losses: { payments: 'stripe' },
    stripe_dashboard: { type: 'full' },
  },
});
```

---

## Viewing Fee Reports

### List Application Fees

```typescript
// List all application fees
const fees = await stripe.applicationFees.list({
  limit: 100,
  created: {
    gte: Math.floor(new Date('2026-01-01').getTime() / 1000),
    lte: Math.floor(new Date('2026-02-01').getTime() / 1000),
  },
});

for (const fee of fees.data) {
  console.log(`Fee ${fee.id}: ${fee.amount} ${fee.currency}`);
  console.log(`  From account: ${fee.account}`);
  console.log(`  Charge: ${fee.charge}`);
  console.log(`  Refunded: ${fee.amount_refunded}`);
}
```

### Retrieve Specific Fee

```typescript
const fee = await stripe.applicationFees.retrieve('fee_xxx');
console.log(`Amount: ${fee.amount}`);
console.log(`Refunded: ${fee.amount_refunded}`);
console.log(`Net: ${fee.amount - fee.amount_refunded}`);
```

### Calculate Revenue Summary

```typescript
async function getRevenueSummary(startDate: Date, endDate: Date) {
  let totalFees = 0;
  let totalRefunded = 0;
  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const params: Stripe.ApplicationFeeListParams = {
      limit: 100,
      created: {
        gte: Math.floor(startDate.getTime() / 1000),
        lte: Math.floor(endDate.getTime() / 1000),
      },
    };
    if (startingAfter) {
      params.starting_after = startingAfter;
    }

    const fees = await stripe.applicationFees.list(params);

    for (const fee of fees.data) {
      totalFees += fee.amount;
      totalRefunded += fee.amount_refunded;
    }

    hasMore = fees.has_more;
    if (fees.data.length > 0) {
      startingAfter = fees.data[fees.data.length - 1].id;
    }
  }

  return {
    grossFees: totalFees,
    refundedFees: totalRefunded,
    netRevenue: totalFees - totalRefunded,
  };
}
```

### Balance Transaction Reporting

```typescript
// Get platform balance transactions for fee tracking
const balanceTransactions = await stripe.balanceTransactions.list({
  type: 'application_fee',
  limit: 100,
  created: {
    gte: Math.floor(new Date('2026-01-01').getTime() / 1000),
  },
});

for (const txn of balanceTransactions.data) {
  console.log(`${txn.id}: ${txn.amount} ${txn.currency} (net: ${txn.net})`);
}
```

---

## Webhooks for Fee Tracking

```typescript
// Monitor fee-related events
switch (event.type) {
  case 'application_fee.created': {
    const fee = event.data.object as Stripe.ApplicationFee;
    console.log(`Fee collected: ${fee.amount} from ${fee.account}`);
    await recordFee(fee);
    break;
  }

  case 'application_fee.refunded': {
    const fee = event.data.object as Stripe.ApplicationFee;
    console.log(`Fee refunded: ${fee.amount_refunded} for ${fee.account}`);
    await recordFeeRefund(fee);
    break;
  }
}
```

---

## Common Pitfalls

### 1. Fee Exceeds Charge Amount

**Problem:** Setting `application_fee_amount` >= charge amount causes an error.

**Solution:** Always validate that the fee is less than the charge amount:

```typescript
const fee = Math.min(calculatedFee, chargeAmount - 1);
```

### 2. Not Accounting for Stripe Fees in Revenue

**Problem:** On destination charges and SCT, Stripe fees are deducted from the platform's share, reducing actual revenue.

**Solution:** When calculating expected revenue, subtract estimated Stripe processing fees:

```typescript
// Destination charge: platform's net = app fee - Stripe processing fee
// Direct charge: platform's net = app fee (Stripe fees on connected account)
```

### 3. Using transfer_data.amount and application_fee_amount Together

**Problem:** Using both on the same charge leads to unexpected fund flows.

**Solution:** Use one or the other, not both:
- `application_fee_amount`: Platform specifies its fee, connected account gets the rest
- `transfer_data.amount`: Platform specifies transfer amount, keeps the rest

### 4. Brazilian Platform Restriction

**Problem:** Brazilian-based platforms cannot collect application fees from Brazilian connected accounts due to regulatory restrictions.

**Solution:** Use a different fee collection mechanism (e.g., separate billing) for Brazilian connected accounts.

### 5. Not Refunding Fees on Full Refund

**Problem:** Refunding a charge without refunding the application fee means the platform keeps revenue from a transaction that was reversed.

**Solution:** Set `refund_application_fee: true` for full refunds:

```typescript
await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  refund_application_fee: true,
});
```

### 6. SCT Fee Tracking Difficulty

**Problem:** With SCT, there is no `Application Fee` object. Tracking platform revenue requires calculating the gap between charges and transfers.

**Solution:** Maintain internal records of charge amounts, transfer amounts, and Stripe fees to calculate platform revenue:

```typescript
const platformRevenue = chargeAmount - stripeFees - totalTransfers;
```

### 7. Currency Mismatch

**Problem:** Fees must be in the same currency as the charge. Cross-currency fees are not supported directly.

**Solution:** Ensure `application_fee_amount` uses the same currency unit as the charge. For multi-currency platforms, calculate fees in the charge's currency.
