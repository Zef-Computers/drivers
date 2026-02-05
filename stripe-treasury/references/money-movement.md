# Money Movement

Comprehensive reference for all Treasury money movement objects: InboundTransfer, OutboundPayment, OutboundTransfer, ReceivedCredit, ReceivedDebit, CreditReversal, and IntraStripe flows.

---

## Table of Contents

- [Overview](#overview)
- [Money Movement Map](#money-movement-map)
- [InboundTransfer](#inboundtransfer)
- [OutboundPayment](#outboundpayment)
- [OutboundTransfer](#outboundtransfer)
- [ReceivedCredit](#receivedcredit)
- [ReceivedDebit](#receiveddebit)
- [CreditReversal](#creditreversal)
- [IntraStripe Flows](#intrastripe-flows)
- [Payouts to Financial Accounts](#payouts-to-financial-accounts)
- [Timing Reference](#timing-reference)
- [Test Mode Helpers](#test-mode-helpers)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Treasury supports six primary money movement objects that track funds entering and leaving financial accounts. Each has its own lifecycle with distinct status transitions.

**OutboundPayment vs OutboundTransfer:**
- `OutboundPayment` sends funds to a third party (vendor, customer). Supports attaching a `customer` and `description`.
- `OutboundTransfer` moves funds to an account owned by the same entity (e.g., their external bank account). Used for self-transfers.

---

## Money Movement Map

```
External Bank Account          Financial Account          Stripe Balance
       │                             │                         │
       │  ── InboundTransfer ──▶     │                         │
       │                             │                         │
       │     ◀── OutboundPayment ──  │                         │
       │     ◀── OutboundTransfer ── │                         │
       │                             │                         │
       │  ── ReceivedCredit ──▶      │                         │
       │     ◀── ReceivedDebit ──    │                         │
       │                             │                         │
       │                             │  ◀── Payout ──          │
       │                             │  ── Top-up ──▶          │
       │                             │                         │
       │                             │  ◀── IntraStripe ──▶    │
```

---

## InboundTransfer

Pulls funds from an external US bank account into a financial account via ACH.

### Lifecycle States

```
┌─────────────┐     ┌─────────────┐
│  processing │────▶│  succeeded  │  (terminal)
└─────────────┘     └─────────────┘
       │
       ├───────────▶ failed         (terminal)
       │
       ├───────────▶ canceled       (terminal)
       │
       └───────────▶ requires_confirmation
                          │
                          ├──▶ processing
                          └──▶ canceled
```

| Status | Description |
|--------|-------------|
| `processing` | Transfer initiated, funds in transit |
| `requires_confirmation` | Held for platform review (if manual review enabled) |
| `succeeded` | Funds deposited into financial account; Transaction created |
| `failed` | Transfer failed (e.g., invalid account, insufficient funds) |
| `canceled` | Canceled before network submission |

### Create InboundTransfer

```typescript
const inboundTransfer = await stripe.treasury.inboundTransfers.create(
  {
    financial_account: 'fa_xxx',
    amount: 100000, // $1,000.00
    currency: 'usd',
    origin_payment_method: 'pm_xxx', // verified US bank account
    description: 'Fund account from checking',
    statement_descriptor: 'ACME FUND', // max 10 chars
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Same-Day ACH

```typescript
const sameDayTransfer = await stripe.treasury.inboundTransfers.create(
  {
    financial_account: 'fa_xxx',
    amount: 500000,
    currency: 'usd',
    origin_payment_method: 'pm_xxx',
    origin_payment_method_options: {
      us_bank_account: {
        ach: {
          submission: 'same_day', // 'same_day' | 'standard'
        },
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Confirm a Held Transfer (Manual Review)

```typescript
// If platform_review feature is enabled on the financial account,
// transfers arrive in requires_confirmation status
const confirmed = await stripe.treasury.inboundTransfers.confirm(
  'ibt_xxx',
  {
    // Optional: delay fund availability (seconds)
    // funds_availability_delay: 86400, // 24 hours
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Cancel InboundTransfer

```typescript
const canceled = await stripe.treasury.inboundTransfers.cancel(
  'ibt_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);
```

### Failure Codes

| Code | Description |
|------|-------------|
| `account_closed` | Source bank account is closed |
| `account_frozen` | Source bank account is frozen |
| `bank_account_restricted` | Source account has restrictions |
| `bank_ownership_changed` | Ownership of source account changed |
| `could_not_process` | Generic processing failure |
| `invalid_account_number` | Account number is invalid |
| `incorrect_account_holder_name` | Name mismatch |
| `invalid_currency` | Currency not supported |
| `no_account` | Account does not exist |
| `insufficient_funds` | Source account has insufficient funds |
| `debit_not_authorized` | Debit not authorized by account holder |

### Webhooks

- `treasury.inbound_transfer.created`
- `treasury.inbound_transfer.succeeded`
- `treasury.inbound_transfer.failed`

---

## OutboundPayment

Sends funds from a financial account to a third-party bank account or another financial account. Use for paying vendors, customers, or any external party.

### Lifecycle States

```
┌─────────────┐     ┌──────────┐     ┌──────────┐
│  processing │────▶│  posted  │────▶│ returned │  (terminal)
└─────────────┘     └──────────┘     └──────────┘
       │
       ├───────────▶ canceled       (terminal)
       │
       └───────────▶ failed         (terminal)
```

| Status | Description |
|--------|-------------|
| `processing` | Created; funds held in pending transaction; cancelable |
| `posted` | Funds left the account; submitted to network |
| `returned` | Funds bounced back from destination; restored via new transaction |
| `canceled` | Canceled before network submission |
| `failed` | Confirmation/validation failed; pending transaction voided |

### Create OutboundPayment

```typescript
// Pay a vendor via ACH
const payment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 50000, // $500.00
    currency: 'usd',
    destination_payment_method: 'pm_xxx', // recipient's bank account
    description: 'Invoice #1234 payment',
    statement_descriptor: 'ACME PAY', // max 10 chars for ACH
    end_user_details: {
      present: true,
      ip_address: '192.168.1.1',
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Create with Inline Payment Method Data

```typescript
// Send without a pre-created PaymentMethod
const payment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 250000, // $2,500.00
    currency: 'usd',
    destination_payment_method_data: {
      type: 'us_bank_account',
      us_bank_account: {
        routing_number: '110000000',
        account_number: '000123456789',
        account_holder_type: 'company',
      },
      billing_details: {
        name: 'Vendor Corp',
        address: {
          line1: '123 Main St',
          city: 'San Francisco',
          state: 'CA',
          postal_code: '94111',
          country: 'US',
        },
      },
    },
    description: 'Monthly service payment',
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Send via Wire

```typescript
const wirePayment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 1000000, // $10,000.00
    currency: 'usd',
    destination_payment_method_data: {
      type: 'us_bank_account',
      us_bank_account: {
        routing_number: '021000021', // wire-capable routing number
        account_number: '000123456789',
        account_holder_type: 'company',
      },
      billing_details: {
        name: 'Vendor Corp',
        address: {
          line1: '456 Market St',
          city: 'New York',
          state: 'NY',
          postal_code: '10001',
          country: 'US',
        },
      },
    },
    destination_payment_method_options: {
      us_bank_account: {
        network: 'us_domestic_wire',
      },
    },
    statement_descriptor: 'Wire payment for services rendered', // max 140 chars for wire
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Cancel OutboundPayment

```typescript
// Only possible while cancelable === true
const payment = await stripe.treasury.outboundPayments.retrieve(
  'obp_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

if (payment.cancelable) {
  await stripe.treasury.outboundPayments.cancel(
    'obp_xxx',
    {},
    { stripeAccount: 'acct_xxx' }
  );
}
```

### Tracking Details

After submission, tracking information becomes available:

```typescript
const payment = await stripe.treasury.outboundPayments.retrieve(
  'obp_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

if (payment.tracking_details) {
  if (payment.tracking_details.type === 'ach') {
    console.log('ACH Trace ID:', payment.tracking_details.ach.trace_id);
  } else if (payment.tracking_details.type === 'us_domestic_wire') {
    console.log('IMAD:', payment.tracking_details.us_domestic_wire.imad);
    console.log('OMAD:', payment.tracking_details.us_domestic_wire.omad);
  }
}
```

### Return Codes

| Code | Description |
|------|-------------|
| `account_closed` | Destination account closed |
| `account_frozen` | Destination account frozen |
| `bank_account_restricted` | Destination has restrictions |
| `bank_ownership_changed` | Ownership changed |
| `could_not_process` | Generic failure |
| `invalid_account_number` | Invalid account number |
| `incorrect_account_holder_name` | Name mismatch |
| `invalid_currency` | Currency mismatch |
| `no_account` | Account does not exist |
| `declined` | Destination declined the transfer |

### Webhooks

- `treasury.outbound_payment.created`
- `treasury.outbound_payment.posted`
- `treasury.outbound_payment.failed`
- `treasury.outbound_payment.canceled`
- `treasury.outbound_payment.returned`
- `treasury.outbound_payment.expected_arrival_date_updated`
- `treasury.outbound_payment.tracking_details_updated`

---

## OutboundTransfer

Moves funds from a financial account to an external bank account owned by the same entity. Use for withdrawals and self-transfers.

### Lifecycle States

Same as OutboundPayment:

```
processing → posted → returned (terminal)
processing → canceled (terminal)
processing → failed (terminal)
```

### Create OutboundTransfer

```typescript
const transfer = await stripe.treasury.outboundTransfers.create(
  {
    financial_account: 'fa_xxx',
    amount: 200000, // $2,000.00
    currency: 'usd',
    destination_payment_method: 'pm_xxx', // connected account's own bank
    description: 'Withdraw to operating account',
    statement_descriptor: 'WITHDRAW',
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Create with Inline Destination

```typescript
const transfer = await stripe.treasury.outboundTransfers.create(
  {
    financial_account: 'fa_xxx',
    amount: 200000,
    currency: 'usd',
    destination_payment_method_data: {
      type: 'us_bank_account',
      us_bank_account: {
        routing_number: '110000000',
        account_number: '000123456789',
        account_holder_type: 'individual',
      },
      billing_details: {
        name: 'Jane Doe',
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Webhooks

- `treasury.outbound_transfer.created`
- `treasury.outbound_transfer.posted`
- `treasury.outbound_transfer.failed`
- `treasury.outbound_transfer.canceled`
- `treasury.outbound_transfer.returned`
- `treasury.outbound_transfer.expected_arrival_date_updated`
- `treasury.outbound_transfer.tracking_details_updated`

---

## ReceivedCredit

Represents funds arriving at a financial account. Stripe creates these automatically when money is received from an external source (ACH, wire) or from another financial account.

### Statuses

ReceivedCredits are created in a terminal status:

| Status | Description |
|--------|-------------|
| `succeeded` | Funds received; Transaction created |
| `failed` | Transfer declined (e.g., account closed/frozen) |

### Supported Networks

| Network | Source |
|---------|--------|
| `ach` | External bank account via ACH |
| `us_domestic_wire` | External bank account via wire |
| `stripe` | Another financial account (OutboundPayment/Payout) |

### Handling ReceivedCredits

```typescript
app.post('/webhooks/treasury', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.received_credit.created') {
    const receivedCredit = event.data.object as Stripe.Treasury.ReceivedCredit;

    console.log('Received credit:', {
      amount: receivedCredit.amount,
      network: receivedCredit.network,
      status: receivedCredit.status,
      financialAccount: receivedCredit.financial_account,
    });

    if (receivedCredit.status === 'succeeded') {
      // Update your application's balance display
      await updateUserBalance(
        receivedCredit.financial_account,
        receivedCredit.amount
      );
    }

    // Check source details
    const details = receivedCredit.received_payment_method_details;
    if (details.type === 'us_bank_account') {
      console.log('From bank:', details.us_bank_account?.bank_name);
      console.log('Last 4:', details.us_bank_account?.last4);
    }
  }

  res.json({ received: true });
});
```

### List ReceivedCredits

```typescript
const receivedCredits = await stripe.treasury.receivedCredits.list(
  {
    financial_account: 'fa_xxx',
    status: 'succeeded',
    limit: 25,
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Webhooks

- `treasury.received_credit.created`
- `treasury.received_credit.succeeded`
- `treasury.received_credit.failed`

---

## ReceivedDebit

Represents funds being pulled from a financial account by an external party (e.g., ACH debit initiated by someone else). Stripe creates these automatically.

### Statuses

| Status | Description |
|--------|-------------|
| `succeeded` | Debit completed; funds removed |
| `failed` | Debit was blocked or failed |

### Handling ReceivedDebits

```typescript
if (event.type === 'treasury.received_debit.created') {
  const receivedDebit = event.data.object as Stripe.Treasury.ReceivedDebit;

  console.log('Received debit:', {
    amount: receivedDebit.amount,
    network: receivedDebit.network,
    status: receivedDebit.status,
    initiatingPaymentMethodDetails: receivedDebit.initiating_payment_method_details,
  });

  // Alert user about unexpected debits
  if (receivedDebit.status === 'succeeded') {
    await notifyUserOfDebit(
      receivedDebit.financial_account,
      receivedDebit.amount
    );
  }
}
```

### Webhooks

- `treasury.received_debit.created`
- `treasury.received_debit.succeeded`
- `treasury.received_debit.failed`

---

## CreditReversal

Returns funds from a ReceivedCredit back to the sender. Not all received credits are reversible.

### Reversibility Rules

| `reversal_details.restricted_reason` | `reversal_details.deadline` | Can Reverse? |
|--------------------------------------|----------------------------|-------------|
| `null` | `null` | Yes, anytime |
| `null` | timestamp | Yes, before deadline |
| `deadline_passed` | timestamp | No, too late |
| `source_flow_restricted` | `null` | No |
| `network_restricted` | `null` | No (wire transfers) |
| `already_reversed` | `null` | No, already done |

### Create CreditReversal

```typescript
// First check if the received credit is reversible
const receivedCredit = await stripe.treasury.receivedCredits.retrieve(
  'rc_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

if (
  !receivedCredit.reversal_details.restricted_reason &&
  (!receivedCredit.reversal_details.deadline ||
    receivedCredit.reversal_details.deadline > Math.floor(Date.now() / 1000))
) {
  const reversal = await stripe.treasury.creditReversals.create(
    {
      received_credit: 'rc_xxx',
    },
    { stripeAccount: 'acct_xxx' }
  );

  console.log('Reversal status:', reversal.status); // 'processing'
}
```

### Lifecycle

```
processing → posted (terminal)
```

### Webhooks

- `treasury.credit_reversal.created`
- `treasury.credit_reversal.posted`

---

## IntraStripe Flows

Instant transfers between a connected account's Stripe payments balance and their financial account.

### Payout to Financial Account

Move funds from Stripe payments balance to the financial account:

```typescript
// First, set the financial account as an external account
const bankAccount = await stripe.accounts.createExternalAccount(
  'acct_xxx',
  {
    external_account: {
      object: 'bank_account',
      country: 'US',
      currency: 'usd',
      routing_number: financialAccount.financial_addresses[0].aba.routing_number,
      account_number: financialAccount.financial_addresses[0].aba.account_number,
    },
  }
);

// Create a payout
const payout = await stripe.payouts.create(
  {
    amount: 100000, // $1,000.00
    currency: 'usd',
    destination: bankAccount.id,
    method: 'standard', // arrives within 2 hours
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Automatic Payouts

```typescript
// Configure automatic daily payouts to financial account
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'daily',
        delay_days: 1, // T+1 (requires approval)
      },
    },
  },
});
```

### Instant Payouts

```typescript
// Instant payout (within 30 minutes, requires platform enablement)
const instantPayout = await stripe.payouts.create(
  {
    amount: 50000,
    currency: 'usd',
    destination: bankAccount.id,
    method: 'instant',
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Payouts to Financial Accounts

When a financial account is configured as the default external account for a connected account, payouts from Stripe Payments flow directly into the financial account.

### Speed Options

| Method | Timing | Balance Source |
|--------|--------|---------------|
| `standard` | Within 2 hours | `available` balance |
| `instant` | Within 30 minutes | `instant_available` balance |

### Automatic T+1 Payouts

With credit approval, platforms can enable T+1 settlement, meaning payment funds arrive in the financial account the next business day:

```typescript
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'daily',
        delay_days: 1,
      },
    },
  },
});
```

---

## Timing Reference

| Transfer Type | Network | Typical Timing |
|---------------|---------|----------------|
| InboundTransfer | ACH (standard) | 2-4 business days |
| InboundTransfer | ACH (same-day) | Same business day |
| OutboundPayment | ACH | 1-2 business days |
| OutboundPayment | Wire | Same day / next business day |
| OutboundTransfer | ACH | 1-2 business days |
| OutboundTransfer | Wire | Same day / next business day |
| Payout (standard) | IntraStripe | Within 2 hours |
| Payout (instant) | IntraStripe | Within 30 minutes |
| OutboundPayment | Stripe (to FA) | Minutes |
| ReceivedCredit | ACH | When received (initiated externally) |
| ReceivedCredit | Wire | When received (initiated externally) |

---

## Test Mode Helpers

Stripe provides test helper endpoints to simulate money movement lifecycle transitions.

### InboundTransfer Test Helpers

```typescript
// Force succeed
await stripe.testHelpers.treasury.inboundTransfers.succeed('ibt_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

// Force fail
await stripe.testHelpers.treasury.inboundTransfers.fail('ibt_xxx', {
  failure_details: { code: 'insufficient_funds' },
}, { stripeAccount: 'acct_xxx' });

// Simulate return (after success)
await stripe.testHelpers.treasury.inboundTransfers.returnInboundTransfer('ibt_xxx', {}, {
  stripeAccount: 'acct_xxx',
});
```

### OutboundPayment Test Helpers

```typescript
// Force post
await stripe.testHelpers.treasury.outboundPayments.post('obp_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

// Force fail
await stripe.testHelpers.treasury.outboundPayments.fail('obp_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

// Simulate return
await stripe.testHelpers.treasury.outboundPayments.returnOutboundPayment('obp_xxx', {
  returned_details: { code: 'account_closed' },
}, { stripeAccount: 'acct_xxx' });
```

### OutboundTransfer Test Helpers

```typescript
// Force post
await stripe.testHelpers.treasury.outboundTransfers.post('obt_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

// Force fail
await stripe.testHelpers.treasury.outboundTransfers.fail('obt_xxx', {}, {
  stripeAccount: 'acct_xxx',
});

// Simulate return
await stripe.testHelpers.treasury.outboundTransfers.returnOutboundTransfer('obt_xxx', {
  returned_details: { code: 'no_account' },
}, { stripeAccount: 'acct_xxx' });
```

### ReceivedCredit Test Helper

```typescript
// Simulate an incoming credit
await stripe.testHelpers.treasury.receivedCredits.create({
  financial_account: 'fa_xxx',
  network: 'ach',
  amount: 100000,
  currency: 'usd',
}, { stripeAccount: 'acct_xxx' });
```

### Test Payment Method Tokens

| Token | Behavior |
|-------|----------|
| `pm_usBankAccount` | Processing → Succeeded |
| `pm_usBankAccount_processing` | Stays in processing |
| `pm_usBankAccount_internalFailure` | Processing → Failed |
| `pm_usBankAccount_dispute` | Processing → Succeeded → Returned |
| `pm_usBankAccount_noAccount` | Returns with `no_account` |
| `pm_usBankAccount_accountClosed` | Returns with `account_closed` |

---

## Common Pitfalls

1. **OutboundPayment vs OutboundTransfer confusion.** Use `OutboundPayment` for paying third parties (supports `customer` field, more compliance metadata). Use `OutboundTransfer` for moving money to accounts the connected account owns. Using the wrong one can cause compliance issues.

2. **Cancelation window is short.** `cancelable` becomes `false` as soon as the transfer is submitted to the network. For ACH, this can happen within minutes. Always check the `cancelable` flag before attempting cancellation.

3. **Returns can happen days later.** An OutboundPayment in `posted` status can transition to `returned` days after posting (ACH returns have a 60-day window). Always handle the `returned` webhook, even for transfers that appeared successful.

4. **Wire transfers require complete billing addresses.** Unlike ACH, wire outbound payments/transfers require a full billing address on the payment method. Missing address fields will cause the transfer to fail.

5. **Statement descriptors have length limits.** ACH: max 10 characters. Wire: max 140 characters. Exceeding these silently truncates or causes errors.

6. **Same-day ACH has cutoff times.** Same-day ACH inbound transfers must be initiated before the daily cutoff (typically 2 PM ET). Transfers initiated after cutoff process on the next business day.

7. **InboundTransfer insufficient funds risk.** ACH debits can be returned for insufficient funds days after the transfer appears successful. Consider using the manual review feature (`requires_confirmation`) for high-risk transfers or implementing hold periods before making funds available to users.

8. **ReceivedCredits cannot be predicted.** You have no control over when external parties send funds. Always handle `treasury.received_credit.created` webhooks to update your application state in real time.

9. **Wire transfers cannot be reversed via CreditReversal.** If you receive a wire transfer as a ReceivedCredit, the `reversal_details.restricted_reason` will be `network_restricted`. You must use an OutboundPayment or OutboundTransfer to return the funds manually.

10. **Test mode requires explicit state transitions.** Unlike live mode, test mode transfers do not automatically progress through states. Use the test helper endpoints to advance transfers through their lifecycle.
