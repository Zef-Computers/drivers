# Stripe Payouts Reference

Comprehensive guide to managing Stripe payouts: standard, instant, manual, schedules, connected accounts, failures, reversals, and cross-border.

---

## Table of Contents

- [Payout Object Overview](#payout-object-overview)
- [Standard Payouts](#standard-payouts)
- [Instant Payouts](#instant-payouts)
- [Manual Payouts](#manual-payouts)
- [Payout Schedules](#payout-schedules)
- [Connected Account Payouts](#connected-account-payouts)
- [Payout Failures and Retries](#payout-failures-and-retries)
- [Payout Reversals](#payout-reversals)
- [Cross-Border Payouts](#cross-border-payouts)
- [Minimum Payout Amounts](#minimum-payout-amounts)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Payout Object Overview

```typescript
// Payout object shape (key fields)
interface Payout {
  id: string;                    // "po_1ABC..."
  object: "payout";
  amount: number;                // Amount in smallest currency unit (cents)
  currency: string;              // "usd", "eur", "gbp", etc.
  arrival_date: number;          // Unix timestamp of expected arrival
  status: "pending" | "in_transit" | "paid" | "failed" | "canceled";
  method: "standard" | "instant";
  type: "bank_account" | "card";
  description: string | null;
  failure_code: string | null;   // Set when status is "failed"
  failure_message: string | null;
  metadata: Record<string, string>;
  automatic: boolean;            // true if created by Stripe's schedule
  source_type: "card" | "bank_account" | "fpx";
  balance_transaction: string;   // Balance transaction ID
  destination: string;           // Bank account or card ID
}
```

### Payout Statuses

| Status | Description |
|--------|-------------|
| `pending` | Payout created, not yet submitted to bank |
| `in_transit` | Submitted to bank, awaiting arrival |
| `paid` | Successfully deposited in bank account |
| `failed` | Bank returned the payout (see failure codes) |
| `canceled` | Canceled before submission to bank |

---

## Standard Payouts

Standard payouts follow a T+N business day schedule where T is the transaction time. Processing time varies by country.

### Timing by Country

| Country | Initial Period | Standard Timing |
|---------|---------------|-----------------|
| **United States** | T+2 business days | T+2 business days |
| **United Kingdom** | T+3 business days | T+2 business days |
| **Australia** | T+7 calendar days | T+2 business days |
| **Canada** | T+7 calendar days | T+2 business days |
| **Most EU** (AT, BE, DE, FR, etc.) | T+7 calendar days | T+3 business days |
| **Japan** | Weekly (T+4 biz days) | Weekly payouts |
| **Brazil** | T+30 calendar days | T+14 calendar days |
| **India** | T+2 domestic, T+5 international | Same |
| **New Zealand** | T+7 calendar days | T+4 business days |
| **Thailand** | Daily automatic | T+3 business days |

### Payment Method Timing Overrides

Certain payment methods have their own minimum settlement times regardless of country:

| Payment Method | Minimum Settlement |
|----------------|-------------------|
| ACH Debit | T+4 business days |
| SEPA Direct Debit | T+6 business days |
| Boleto (Brazil) | T+2 business days |
| Pix (Brazil) | T+2 business days |

### Retrieve a Payout

```typescript
const stripe = require("stripe")(process.env.STRIPE_SECRET_KEY);

// Retrieve payout details
const payout = await stripe.payouts.retrieve("po_1ABC123def456");
console.log(payout.status);        // "paid"
console.log(payout.arrival_date);  // Unix timestamp
console.log(payout.amount);        // 500000 (= $5,000.00)
```

### List Payouts

```typescript
// List recent payouts with filtering
const payouts = await stripe.payouts.list({
  status: "paid",
  arrival_date: {
    gte: Math.floor(new Date("2025-01-01").getTime() / 1000),
    lte: Math.floor(new Date("2025-01-31").getTime() / 1000),
  },
  limit: 100,
});

for (const payout of payouts.data) {
  console.log(`${payout.id}: ${payout.amount / 100} ${payout.currency.toUpperCase()}`);
}
```

---

## Instant Payouts

Instant payouts deliver funds within approximately 30 minutes, including weekends and holidays.

### Eligibility

- Account must have been active for a minimum period (varies)
- Supported debit card or bank account required as destination
- New Stripe accounts are NOT immediately eligible
- Eligibility can be checked in the Dashboard payouts section or via API

### Fees

Instant payouts incur an additional fee on top of standard processing fees. Fee varies by country (typically 1% of the payout amount with a minimum and cap).

### Creating an Instant Payout

```typescript
// Check if instant payouts are available
const balance = await stripe.balance.retrieve();
const instantAvailable = balance.instant_available;
console.log("Instant available:", instantAvailable);
// [{ amount: 250000, currency: 'usd', source_types: { card: 250000 } }]

// Create an instant payout
const instantPayout = await stripe.payouts.create({
  amount: 100000,  // $1,000.00
  currency: "usd",
  method: "instant",
  destination: "ba_1ABC123def456",  // Eligible debit card or bank account
  description: "Instant payout to seller",
});

console.log(instantPayout.status);       // "pending" -> quickly moves to "paid"
console.log(instantPayout.arrival_date); // Typically within 30 minutes
```

### Checking Instant Payout Eligibility via External Account

```typescript
// List external accounts and check instant payout support
const accounts = await stripe.accounts.listExternalAccounts(
  "acct_connected_123",
  { object: "bank_account", limit: 10 }
);

for (const account of accounts.data) {
  // Cards with `available_payout_methods` including "instant"
  // are eligible for instant payouts
  console.log(account.id, account.available_payout_methods);
}
```

---

## Manual Payouts

Manual payouts give you explicit control over when and how much to transfer.

### Enabling Manual Payouts

Set your payout schedule to "manual" in the Dashboard or via API. This prevents Stripe from automatically paying out your balance.

```typescript
// Update account to manual payout schedule
await stripe.accounts.update("acct_connected_123", {
  settings: {
    payouts: {
      schedule: {
        interval: "manual",
      },
    },
  },
});
```

### Creating a Manual Payout

```typescript
// First, check available balance
const balance = await stripe.balance.retrieve();
const availableUsd = balance.available.find((b) => b.currency === "usd");
console.log("Available USD:", availableUsd?.amount); // e.g., 500000 = $5,000.00

// Create a manual payout for a portion of available balance
const payout = await stripe.payouts.create({
  amount: 250000,  // $2,500.00
  currency: "usd",
  description: "Weekly settlement - Week 4",
  metadata: {
    batch_id: "batch_2025_w4",
    initiated_by: "finance_team",
  },
});

console.log(payout.id);     // "po_1ABC..."
console.log(payout.status); // "pending"
```

### Same-Day Payouts (Where Available)

- **US accounts** with T+2 settlement: up to 10 same-day payouts per day, max $1,000,000 USD each
- **UK accounts** with T+3 settlement: up to 10 same-day payouts per day, max 1,000,000 GBP each

---

## Payout Schedules

### Schedule Options

| Schedule | Description |
|----------|-------------|
| `daily` | Automatic payout every business day |
| `weekly` | Automatic payout on specified day of week |
| `monthly` | Automatic payout on specified day of month |
| `manual` | No automatic payouts; you create them via API/Dashboard |

### Country Restrictions

| Country | Allowed Schedules |
|---------|-------------------|
| Brazil | Daily only (mandatory) |
| India | Daily only (mandatory) |
| Japan | Weekly or monthly only (no daily) |
| Thailand | Daily default |
| All others | All schedule types available |

### Configuring Schedules via API

```typescript
// Set weekly payout schedule (every Friday)
await stripe.accounts.update("acct_123", {
  settings: {
    payouts: {
      schedule: {
        interval: "weekly",
        weekly_anchor: "friday",
      },
    },
  },
});

// Set monthly payout schedule (1st of each month)
await stripe.accounts.update("acct_123", {
  settings: {
    payouts: {
      schedule: {
        interval: "monthly",
        monthly_anchor: 1,  // 1-28, or 29/30/31 (capped to month end)
      },
    },
  },
});

// Set daily automatic payouts
await stripe.accounts.update("acct_123", {
  settings: {
    payouts: {
      schedule: {
        interval: "daily",
      },
    },
  },
});
```

### Schedule Behavior Notes

- Payouts scheduled on weekends or holidays arrive on the next business day
- Monthly dates that do not exist (e.g., Feb 30) shift to the last day of the month
- Minimum payout thresholds can be set to prevent tiny payouts

---

## Connected Account Payouts

For Stripe Connect platforms managing payouts to connected accounts.

### Platform-Initiated Payouts

```typescript
// Create payout on behalf of a connected account
const payout = await stripe.payouts.create(
  {
    amount: 150000,  // $1,500.00
    currency: "usd",
    description: "Seller payout - Order #1234",
    metadata: {
      seller_id: "seller_abc",
      order_id: "order_1234",
    },
  },
  {
    stripeAccount: "acct_connected_seller_123",
  }
);
```

### Setting Payout Schedule for Connected Accounts

```typescript
// Set manual payouts for a connected account (platform controls timing)
await stripe.accounts.update("acct_connected_seller_123", {
  settings: {
    payouts: {
      schedule: {
        interval: "manual",
      },
    },
  },
});
```

### Checking Connected Account Balance

```typescript
// Retrieve balance for a connected account
const balance = await stripe.balance.retrieve({
  stripeAccount: "acct_connected_seller_123",
});

console.log("Available:", balance.available);
console.log("Pending:", balance.pending);
```

---

## Payout Failures and Retries

When a bank cannot receive a payout, it returns the funds to Stripe.

### Common Failure Codes

| Failure Code | Description | Typical Action |
|-------------|-------------|----------------|
| `account_closed` | Bank account has been closed | Ask user to update bank details |
| `account_frozen` | Bank account is frozen | Ask user to resolve with their bank |
| `bank_account_restricted` | Bank restrictions on account | Ask user to resolve with their bank |
| `bank_ownership_changed` | Ownership mismatch | Verify bank account ownership |
| `could_not_process` | Bank could not process | Retry or contact bank |
| `debit_not_authorized` | Account does not allow debits | Use a different account |
| `declined` | Bank declined the transfer | Contact bank for details |
| `incorrect_account_holder_name` | Name mismatch | Update account holder info |
| `invalid_account_number` | Account number is invalid | Correct account number |
| `invalid_currency` | Currency not supported by account | Use correct currency |
| `no_account` | Account does not exist | Verify account details |

### Handling Payout Failures

```typescript
// Listen for payout.failed webhook
// In your webhook handler:
async function handlePayoutFailed(event: Stripe.Event) {
  const payout = event.data.object as Stripe.Payout;

  console.error(`Payout ${payout.id} failed:`, {
    failureCode: payout.failure_code,
    failureMessage: payout.failure_message,
    amount: payout.amount,
    currency: payout.currency,
  });

  // Alert your team or notify the connected account
  switch (payout.failure_code) {
    case "account_closed":
    case "no_account":
    case "invalid_account_number":
      // Request updated bank details from user
      await notifyUserToUpdateBankDetails(payout.destination);
      break;
    case "could_not_process":
    case "declined":
      // May be transient; consider retry
      await schedulePayoutRetry(payout);
      break;
    default:
      await escalateToSupport(payout);
  }
}
```

### Retrying a Failed Payout

```typescript
// Stripe does not auto-retry failed payouts.
// You must create a new payout after resolving the issue.
async function retryPayout(failedPayout: Stripe.Payout) {
  // Verify updated bank details are on file
  const payout = await stripe.payouts.create({
    amount: failedPayout.amount,
    currency: failedPayout.currency,
    description: `Retry of ${failedPayout.id}`,
    metadata: {
      retry_of: failedPayout.id,
      original_failure: failedPayout.failure_code ?? "unknown",
    },
  });

  return payout;
}
```

---

## Payout Reversals

A payout reversal occurs when a payout that was initially marked as `paid` is later returned by the bank.

### How Reversals Happen

- Bank returns funds after initial acceptance (can happen days later)
- Different from failures (which happen before the payout is marked `paid`)
- Reversed funds are added back to your Stripe balance

### Handling Payout Reversals

```typescript
// Listen for the payout.updated webhook where status changes
async function handlePayoutUpdated(event: Stripe.Event) {
  const payout = event.data.object as Stripe.Payout;
  const previousAttributes = event.data.previous_attributes as Partial<Stripe.Payout>;

  if (previousAttributes?.status === "paid" && payout.status === "failed") {
    // This is a reversal - payout was initially paid but then returned
    console.log(`Payout ${payout.id} was reversed after being paid`);
    console.log(`Failure code: ${payout.failure_code}`);

    // Funds are returned to your Stripe balance
    // You may need to:
    // 1. Notify the connected account (if applicable)
    // 2. Retry the payout with updated bank details
    // 3. Investigate the failure reason
  }
}
```

---

## Cross-Border Payouts

### Multi-Currency Settlement

Stripe supports settling in multiple currencies by adding bank accounts in each currency.

```typescript
// Add a GBP bank account for settlement
const bankAccount = await stripe.accounts.createExternalAccount(
  "acct_123",
  {
    external_account: {
      object: "bank_account",
      country: "GB",
      currency: "gbp",
      account_number: "00012345",
      routing_number: "108800",  // Sort code
    },
  }
);
```

### Currency Matching Behavior

- Charges in a configured settlement currency go directly to that currency's bank account
- Charges in unconfigured currencies convert to the default settlement currency
- Default currency is selectable and changeable at any time

### Required Bank Account Fields by Region

| Region | Required Fields |
|--------|----------------|
| **US** | Routing number (9-digit), Account number |
| **EU/IBAN-based** | IBAN |
| **UK** | Sort code, Account number |
| **Japan** | Bank code, Branch code, Account number, Account holder name |
| **Brazil** | Bank code, Branch code, Account number |
| **Hong Kong** | Clearing code, Branch code, Account number |
| **India** | IFSC code, Account number |
| **Mexico** | CLABE (18-digit) |
| **Australia** | BSB, Account number |

---

## Minimum Payout Amounts

| Currency | Minimum |
|----------|---------|
| USD | $0.01 |
| EUR | 1.00 EUR |
| GBP | 1.00 GBP |
| JPY | 1 JPY |
| SGD | $1.00 SGD |
| THB | 0.01 THB |

If your available balance is below the minimum, funds accumulate until the threshold is met.

---

## Webhooks

| Event | Description |
|-------|-------------|
| `payout.created` | A new payout has been created |
| `payout.updated` | Payout status or attributes changed |
| `payout.paid` | Payout successfully deposited to bank |
| `payout.failed` | Bank could not process the payout |
| `payout.canceled` | Payout was canceled before submission |
| `payout.reconciliation_completed` | Reconciliation data available |

### Webhook Handler Example

```typescript
import Stripe from "stripe";
import express from "express";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const app = express();

app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const sig = req.headers["stripe-signature"] as string;

    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err) {
      console.error("Webhook signature verification failed");
      return res.status(400).send();
    }

    switch (event.type) {
      case "payout.paid":
        const paidPayout = event.data.object as Stripe.Payout;
        console.log(`Payout ${paidPayout.id} deposited: ${paidPayout.amount}`);
        break;

      case "payout.failed":
        const failedPayout = event.data.object as Stripe.Payout;
        console.error(`Payout ${failedPayout.id} failed: ${failedPayout.failure_code}`);
        // Trigger alert to operations team
        break;

      case "payout.canceled":
        const canceledPayout = event.data.object as Stripe.Payout;
        console.log(`Payout ${canceledPayout.id} was canceled`);
        break;
    }

    res.json({ received: true });
  }
);
```

---

## Common Pitfalls

1. **Currency mismatch**: The payout currency must match the bank account's currency. Attempting to pay out USD to a EUR bank account will fail. Always verify the destination account's currency before creating a payout.

2. **Insufficient available balance**: Payouts draw from the `available` balance, not `pending`. If you have $10,000 pending but only $500 available, you can only pay out $500. Check `balance.available` before creating manual payouts.

3. **Instant payout on ineligible card**: Not all debit cards support instant payouts. Verify the card is eligible before attempting an instant payout. Credit cards are never eligible.

4. **Weekend/holiday scheduling**: Payouts scheduled on non-business days arrive on the next business day. Do not assume same-day arrival for payouts created on Friday evenings.

5. **Ignoring payout.failed webhooks**: Failed payouts do not auto-retry. You must detect failures via webhooks and create new payouts after resolving the underlying issue (e.g., invalid bank details).

6. **Connected account balance confusion**: When using Stripe Connect, each connected account has its own balance. Always specify `stripeAccount` when retrieving balances or creating payouts for connected accounts.

7. **Brazil/India schedule restrictions**: These countries mandate daily automatic payouts. Attempting to set a manual or weekly schedule will fail.

8. **Japan schedule restrictions**: Japan does not support daily payouts. Default is manual with weekly/monthly alternatives.

9. **Not handling reversals**: A payout marked as `paid` can still be reversed days later if the bank returns the funds. Always monitor `payout.updated` events for status changes from `paid` to `failed`.

10. **Test mode payout cards**: Use the specific test debit card numbers for each country when testing payout flows. Regular test card numbers (like `4242424242424242`) are not valid for payout testing.
