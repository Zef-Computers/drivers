# Stripe Balance Reference

Comprehensive guide to Stripe balance management: available vs pending, balance transactions, fee details, reconciliation, reserved funds, negative balances, and exports.

---

## Table of Contents

- [Balance Object Overview](#balance-object-overview)
- [Available vs Pending Balance](#available-vs-pending-balance)
- [Balance Transactions](#balance-transactions)
- [Fee Details](#fee-details)
- [Net Amounts](#net-amounts)
- [Balance by Source Type](#balance-by-source-type)
- [Reserved Funds](#reserved-funds)
- [Negative Balance Handling](#negative-balance-handling)
- [Reconciliation Workflow](#reconciliation-workflow)
- [Balance Transaction Exports](#balance-transaction-exports)
- [Connected Account Balances](#connected-account-balances)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Balance Object Overview

```typescript
// Balance object shape
interface Balance {
  object: "balance";
  available: BalanceAmount[];        // Ready to pay out
  pending: BalanceAmount[];          // Not yet available
  connect_reserved?: BalanceAmount[]; // Reserved for Connect
  instant_available?: BalanceAmount[]; // Available for instant payouts
  issuing?: {
    available: BalanceAmount[];       // Issuing balance
  };
  livemode: boolean;
}

interface BalanceAmount {
  amount: number;             // Amount in smallest currency unit
  currency: string;           // "usd", "eur", etc.
  source_types?: {
    card?: number;            // Amount from card payments
    bank_account?: number;    // Amount from bank transfers
    fpx?: number;             // Amount from FPX payments
  };
}
```

### Retrieving Your Balance

```typescript
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

const balance = await stripe.balance.retrieve();

console.log("Available balance:");
for (const b of balance.available) {
  console.log(`  ${b.currency.toUpperCase()}: ${b.amount / 100}`);
  if (b.source_types) {
    console.log(`    Card: ${(b.source_types.card ?? 0) / 100}`);
    console.log(`    Bank: ${(b.source_types.bank_account ?? 0) / 100}`);
  }
}

console.log("\nPending balance:");
for (const b of balance.pending) {
  console.log(`  ${b.currency.toUpperCase()}: ${b.amount / 100}`);
}

if (balance.instant_available) {
  console.log("\nInstant payout available:");
  for (const b of balance.instant_available) {
    console.log(`  ${b.currency.toUpperCase()}: ${b.amount / 100}`);
  }
}
```

---

## Available vs Pending Balance

### Available Balance

Funds that are immediately accessible for payouts or refunds.

- Payments that have completed the settlement period (T+N days)
- Refund reversals (failed refunds returned to you)
- Won dispute funds reinstated
- Transferred funds from connected accounts

### Pending Balance

Funds from recent transactions that are still within the settlement period.

- Recent card charges (within T+2 to T+7 depending on country)
- ACH debits in processing (T+4)
- SEPA debits in processing (T+6)

### Instant Available Balance

A subset of the available balance that is eligible for instant payouts. This may be less than the full available balance depending on instant payout eligibility rules.

```typescript
// Practical balance check before taking action
const balance = await stripe.balance.retrieve();

function getAmount(balances: Stripe.Balance.Available[], currency: string): number {
  return balances.find((b) => b.currency === currency)?.amount ?? 0;
}

const availableUsd = getAmount(balance.available, "usd");
const pendingUsd = getAmount(balance.pending, "usd");
const instantUsd = getAmount(balance.instant_available ?? [], "usd");

console.log(`Available for standard payout: $${availableUsd / 100}`);
console.log(`Available for instant payout: $${instantUsd / 100}`);
console.log(`Pending (not yet available): $${pendingUsd / 100}`);
console.log(`Total (available + pending): $${(availableUsd + pendingUsd) / 100}`);
```

---

## Balance Transactions

Every movement of funds in or out of your Stripe balance creates a Balance Transaction. These are the source of truth for reconciliation.

### Balance Transaction Object

```typescript
interface BalanceTransaction {
  id: string;                    // "txn_1ABC..."
  object: "balance_transaction";
  amount: number;                // Gross amount (positive = credit, negative = debit)
  currency: string;
  available_on: number;          // Unix timestamp - when funds become available
  created: number;               // Unix timestamp - when transaction was created
  description: string | null;
  fee: number;                   // Total fee amount
  fee_details: FeeDetail[];      // Breakdown of fees
  net: number;                   // amount - fee (what you actually receive/pay)
  reporting_category: string;    // Category for reports
  source: string;                // ID of the source object (charge, refund, payout, etc.)
  status: "available" | "pending";
  type: string;                  // Transaction type
}

interface FeeDetail {
  amount: number;
  currency: string;
  description: string;       // e.g., "Stripe processing fees"
  application: string | null; // Connect application fee
  type: string;              // e.g., "stripe_fee", "application_fee"
}
```

### Transaction Types

| Type | Direction | Description |
|------|-----------|-------------|
| `charge` | Credit (+) | Successful payment received |
| `refund` | Debit (-) | Refund issued to customer |
| `adjustment` | Either | Manual adjustment by Stripe |
| `application_fee` | Credit (+) | Connect application fee received |
| `application_fee_refund` | Debit (-) | Application fee refunded |
| `transfer` | Debit (-) | Transfer to connected account |
| `payout` | Debit (-) | Payout to your bank account |
| `payout_cancel` | Credit (+) | Canceled payout reversed |
| `payout_failure` | Credit (+) | Failed payout reversed |
| `stripe_fee` | Debit (-) | Stripe platform fee |
| `dispute` | Debit (-) | Dispute filed (funds held) |
| `dispute_reversal` | Credit (+) | Won dispute (funds returned) |
| `issuing_authorization_hold` | Debit (-) | Issuing hold |
| `issuing_authorization_release` | Credit (+) | Issuing hold released |
| `issuing_transaction` | Debit (-) | Issuing card transaction |
| `topup` | Credit (+) | Balance top-up |

### Listing Balance Transactions

```typescript
// List recent balance transactions
const transactions = await stripe.balanceTransactions.list({
  limit: 100,
  created: {
    gte: Math.floor(new Date("2025-01-01").getTime() / 1000),
    lte: Math.floor(new Date("2025-01-31").getTime() / 1000),
  },
});

for (const txn of transactions.data) {
  console.log({
    id: txn.id,
    type: txn.type,
    gross: txn.amount / 100,
    fee: txn.fee / 100,
    net: txn.net / 100,
    currency: txn.currency,
    availableOn: new Date(txn.available_on * 1000).toISOString(),
    source: txn.source,
  });
}
```

### Filtering by Type

```typescript
// Get only charge transactions
const charges = await stripe.balanceTransactions.list({
  type: "charge",
  limit: 100,
});

// Get only refund transactions
const refunds = await stripe.balanceTransactions.list({
  type: "refund",
  limit: 100,
});

// Get only payout transactions
const payouts = await stripe.balanceTransactions.list({
  type: "payout",
  limit: 100,
});
```

### Retrieving a Single Transaction

```typescript
const txn = await stripe.balanceTransactions.retrieve("txn_1ABC123def456");

console.log({
  gross: `$${txn.amount / 100}`,
  fee: `$${txn.fee / 100}`,
  net: `$${txn.net / 100}`,
  type: txn.type,
  reportingCategory: txn.reporting_category,
  source: txn.source,
});
```

---

## Fee Details

Every balance transaction includes a breakdown of all fees charged.

### Fee Structure

```typescript
// Examine fee breakdown
const txn = await stripe.balanceTransactions.retrieve("txn_1ABC123def456");

console.log(`Gross: $${txn.amount / 100}`);
console.log(`Total fees: $${txn.fee / 100}`);
console.log(`Net: $${txn.net / 100}`);

for (const feeDetail of txn.fee_details) {
  console.log(`  ${feeDetail.description}: $${feeDetail.amount / 100} (${feeDetail.type})`);
}
// Example output:
// Gross: $100.00
// Total fees: $3.20
// Net: $96.80
//   Stripe processing fees: $2.90 (stripe_fee)
//   International card fee: $0.30 (stripe_fee)
```

### Common Fee Types

| Fee Type | Description |
|----------|-------------|
| `stripe_fee` | Standard Stripe processing fee |
| `application_fee` | Connect platform application fee |
| `tax` | Tax on Stripe fees (where applicable) |

### Calculating Effective Fee Rate

```typescript
// Calculate effective fee rate for a batch of transactions
const transactions = await stripe.balanceTransactions.list({
  type: "charge",
  created: {
    gte: Math.floor(new Date("2025-01-01").getTime() / 1000),
    lte: Math.floor(new Date("2025-01-31").getTime() / 1000),
  },
  limit: 100,
});

let totalGross = 0;
let totalFees = 0;
let totalNet = 0;

for (const txn of transactions.data) {
  totalGross += txn.amount;
  totalFees += txn.fee;
  totalNet += txn.net;
}

const effectiveRate = (totalFees / totalGross) * 100;

console.log(`Total gross: $${totalGross / 100}`);
console.log(`Total fees: $${totalFees / 100}`);
console.log(`Total net: $${totalNet / 100}`);
console.log(`Effective fee rate: ${effectiveRate.toFixed(2)}%`);
```

---

## Net Amounts

The `net` field on a balance transaction represents the actual impact on your balance: `net = amount - fee`.

```typescript
// Calculate daily net by type
const transactions = await stripe.balanceTransactions.list({
  created: {
    gte: Math.floor(new Date("2025-01-15").getTime() / 1000),
    lte: Math.floor(new Date("2025-01-16").getTime() / 1000),
  },
  limit: 100,
});

const netByType: Record<string, number> = {};

for (const txn of transactions.data) {
  if (!netByType[txn.type]) {
    netByType[txn.type] = 0;
  }
  netByType[txn.type] += txn.net;
}

console.log("Daily net by type:");
for (const [type, net] of Object.entries(netByType)) {
  console.log(`  ${type}: $${net / 100}`);
}
// Example:
//   charge: $4,850.00
//   refund: -$200.00
//   dispute: -$150.00
//   payout: -$3,000.00
```

---

## Balance by Source Type

Balance amounts can be broken down by the source of funds (card, bank_account, fpx).

```typescript
const balance = await stripe.balance.retrieve();

for (const b of balance.available) {
  console.log(`\n${b.currency.toUpperCase()} Available: ${b.amount / 100}`);

  if (b.source_types) {
    const card = b.source_types.card ?? 0;
    const bank = b.source_types.bank_account ?? 0;
    const fpx = b.source_types.fpx ?? 0;

    console.log(`  From cards: ${card / 100}`);
    console.log(`  From bank accounts: ${bank / 100}`);
    console.log(`  From FPX: ${fpx / 100}`);
  }
}
```

### Why Source Types Matter

- **Payout source matching**: Some payouts draw from specific source types
- **Reconciliation**: Break down revenue by payment method
- **Reporting**: Understand revenue mix

---

## Reserved Funds

Stripe may reserve a portion of your balance in certain situations.

### When Reserves Apply

- **New accounts**: Stripe may hold a reserve while establishing your processing history
- **High dispute rates**: Accounts with elevated dispute rates may have a rolling reserve
- **Connect platforms**: `connect_reserved` holds funds for connected account operations
- **Issuing**: Funds reserved for Stripe Issuing card transactions

### Checking Reserved Funds

```typescript
const balance = await stripe.balance.retrieve();

// Connect reserved funds
if (balance.connect_reserved) {
  for (const b of balance.connect_reserved) {
    console.log(`Connect reserved ${b.currency.toUpperCase()}: ${b.amount / 100}`);
  }
}

// Issuing reserved funds
if (balance.issuing) {
  for (const b of balance.issuing.available) {
    console.log(`Issuing available ${b.currency.toUpperCase()}: ${b.amount / 100}`);
  }
}
```

### Reserve Impact on Payouts

Reserved funds are NOT included in the available balance. Your maximum payout amount is the available balance minus any reserves.

---

## Negative Balance Handling

Your Stripe balance can go negative in several scenarios.

### Causes of Negative Balance

| Cause | Description |
|-------|-------------|
| Refunds | Refunding more than your available balance |
| Disputes | Dispute debits when balance is low |
| Payout failures | Payout sent but charge later fails |
| Fee charges | Monthly fees when balance is zero |

### How Stripe Handles Negative Balances

1. **Automatic recovery**: Stripe deducts from future incoming payments until the balance returns to positive
2. **Top-up requests**: Stripe may request a manual top-up via bank transfer if the negative balance persists
3. **Payout holds**: Automatic payouts are paused while balance is negative
4. **Refund behavior**: Card refunds queue as `pending` until balance is sufficient; non-card refunds fail immediately

### Monitoring and Handling

```typescript
// Check for negative balance
const balance = await stripe.balance.retrieve();

for (const b of balance.available) {
  if (b.amount < 0) {
    console.warn(
      `ALERT: Negative ${b.currency.toUpperCase()} balance: ${b.amount / 100}`
    );
    // Actions to consider:
    // 1. Pause refund processing
    // 2. Top up the balance via bank transfer
    // 3. Review dispute exposure
    // 4. Alert finance team
  }
}
```

### Preventing Negative Balances

```typescript
// Check balance before issuing refund
async function safeRefund(paymentIntentId: string, amount?: number): Promise<Stripe.Refund | null> {
  const balance = await stripe.balance.retrieve();
  const availableUsd = balance.available.find((b) => b.currency === "usd");
  const available = availableUsd?.amount ?? 0;

  const refundAmount = amount ?? 0; // If undefined, it's a full refund

  if (available < refundAmount) {
    console.warn(
      `Insufficient balance for refund: available $${available / 100}, needed $${refundAmount / 100}`
    );
    // Queue for later or alert team
    return null;
  }

  return stripe.refunds.create({
    payment_intent: paymentIntentId,
    ...(amount ? { amount } : {}),
  });
}
```

---

## Reconciliation Workflow

### Daily Reconciliation Process

```typescript
// Step 1: Get balance at start and end of period
async function reconcileDay(date: string) {
  const startOfDay = Math.floor(new Date(`${date}T00:00:00Z`).getTime() / 1000);
  const endOfDay = Math.floor(new Date(`${date}T23:59:59Z`).getTime() / 1000);

  // Step 2: Get all balance transactions for the day
  let allTransactions: Stripe.BalanceTransaction[] = [];
  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const batch = await stripe.balanceTransactions.list({
      created: { gte: startOfDay, lte: endOfDay },
      limit: 100,
      ...(startingAfter ? { starting_after: startingAfter } : {}),
    });

    allTransactions = allTransactions.concat(batch.data);
    hasMore = batch.has_more;
    if (batch.data.length > 0) {
      startingAfter = batch.data[batch.data.length - 1].id;
    }
  }

  // Step 3: Summarize by type
  const summary: Record<string, { count: number; gross: number; fees: number; net: number }> = {};

  for (const txn of allTransactions) {
    if (!summary[txn.type]) {
      summary[txn.type] = { count: 0, gross: 0, fees: 0, net: 0 };
    }
    summary[txn.type].count++;
    summary[txn.type].gross += txn.amount;
    summary[txn.type].fees += txn.fee;
    summary[txn.type].net += txn.net;
  }

  // Step 4: Output reconciliation report
  console.log(`\nReconciliation Report for ${date}`);
  console.log("=".repeat(70));
  console.log(
    `${"Type".padEnd(25)} ${"Count".padStart(6)} ${"Gross".padStart(12)} ${"Fees".padStart(10)} ${"Net".padStart(12)}`
  );
  console.log("-".repeat(70));

  let totalNet = 0;
  for (const [type, data] of Object.entries(summary)) {
    console.log(
      `${type.padEnd(25)} ${String(data.count).padStart(6)} ${`$${(data.gross / 100).toFixed(2)}`.padStart(12)} ${`$${(data.fees / 100).toFixed(2)}`.padStart(10)} ${`$${(data.net / 100).toFixed(2)}`.padStart(12)}`
    );
    totalNet += data.net;
  }

  console.log("-".repeat(70));
  console.log(
    `${"TOTAL".padEnd(25)} ${String(allTransactions.length).padStart(6)} ${"".padStart(12)} ${"".padStart(10)} ${`$${(totalNet / 100).toFixed(2)}`.padStart(12)}`
  );

  return { summary, totalNet, transactionCount: allTransactions.length };
}
```

### Matching Payouts to Balance Transactions

```typescript
// Find all balance transactions included in a specific payout
async function getPayoutTransactions(payoutId: string) {
  const transactions = await stripe.balanceTransactions.list({
    payout: payoutId,
    limit: 100,
  });

  let payoutTotal = 0;
  for (const txn of transactions.data) {
    console.log(`${txn.id}: ${txn.type} - net $${txn.net / 100}`);
    payoutTotal += txn.net;
  }

  console.log(`\nPayout total: $${payoutTotal / 100}`);
  return transactions.data;
}
```

### Report Availability

- Balance data is computed daily starting at midnight UTC
- Reports are available by noon UTC the following day
- Example: Activity on January 15 is available by January 16 at 12:00 PM UTC

---

## Balance Transaction Exports

### Via API (Programmatic)

```typescript
// Export all balance transactions for a month to CSV
import * as fs from "fs";

async function exportBalanceTransactions(year: number, month: number) {
  const startDate = new Date(year, month - 1, 1);
  const endDate = new Date(year, month, 0, 23, 59, 59);

  const startTs = Math.floor(startDate.getTime() / 1000);
  const endTs = Math.floor(endDate.getTime() / 1000);

  const csvRows: string[] = [
    "id,created,available_on,type,source,amount,fee,net,currency,description,reporting_category",
  ];

  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const batch = await stripe.balanceTransactions.list({
      created: { gte: startTs, lte: endTs },
      limit: 100,
      ...(startingAfter ? { starting_after: startingAfter } : {}),
    });

    for (const txn of batch.data) {
      csvRows.push(
        [
          txn.id,
          new Date(txn.created * 1000).toISOString(),
          new Date(txn.available_on * 1000).toISOString(),
          txn.type,
          txn.source,
          txn.amount / 100,
          txn.fee / 100,
          txn.net / 100,
          txn.currency,
          `"${(txn.description ?? "").replace(/"/g, '""')}"`,
          txn.reporting_category,
        ].join(",")
      );
    }

    hasMore = batch.has_more;
    if (batch.data.length > 0) {
      startingAfter = batch.data[batch.data.length - 1].id;
    }
  }

  const filename = `balance_transactions_${year}_${String(month).padStart(2, "0")}.csv`;
  fs.writeFileSync(filename, csvRows.join("\n"));
  console.log(`Exported ${csvRows.length - 1} transactions to ${filename}`);
}
```

### Via Stripe Reporting API

```typescript
// Create a reporting run for balance transactions
const reportingRun = await stripe.reporting.reportRuns.create({
  report_type: "balance_change_from_activity.itemized.3",
  parameters: {
    interval_start: Math.floor(new Date("2025-01-01").getTime() / 1000),
    interval_end: Math.floor(new Date("2025-02-01").getTime() / 1000),
  },
});

// Check report status (poll until ready)
let report = await stripe.reporting.reportRuns.retrieve(reportingRun.id);
while (report.status === "pending") {
  await new Promise((resolve) => setTimeout(resolve, 5000));
  report = await stripe.reporting.reportRuns.retrieve(reportingRun.id);
}

if (report.status === "succeeded" && report.result) {
  console.log(`Report ready: ${report.result.url}`);
  // Download the CSV from the URL
}
```

### Dashboard Export

Two export formats available from the Stripe Dashboard:

| Format | Contents |
|--------|----------|
| **Summary CSV** | Matches the Dashboard display with category totals |
| **Itemized CSV** | Full transaction list with all fields including custom metadata |

---

## Connected Account Balances

For Stripe Connect platforms, each connected account has its own independent balance.

```typescript
// Retrieve a connected account's balance
const connectedBalance = await stripe.balance.retrieve({
  stripeAccount: "acct_connected_123",
});

console.log("Connected account balance:");
for (const b of connectedBalance.available) {
  console.log(`  Available ${b.currency.toUpperCase()}: ${b.amount / 100}`);
}
for (const b of connectedBalance.pending) {
  console.log(`  Pending ${b.currency.toUpperCase()}: ${b.amount / 100}`);
}
```

### Platform vs Connected Account Balance Flow

```
Customer Payment ($100)
       │
       ├── Platform Fee ($10) ──→ Platform Balance
       │
       └── Net Amount ($90) ───→ Connected Account Balance
                                    │
                                    ├── Available (after settlement)
                                    └── Pending (during settlement)
```

---

## Webhooks

| Event | Description |
|-------|-------------|
| `balance.available` | Your available balance has changed |
| `payout.paid` | Payout completed (balance decreased) |
| `payout.failed` | Payout failed (balance restored) |
| `charge.succeeded` | New charge (balance will increase after settlement) |
| `charge.refunded` | Refund issued (balance decreased) |
| `charge.dispute.created` | Dispute filed (balance decreased) |
| `charge.dispute.funds_reinstated` | Won dispute (balance restored) |

```typescript
// Monitor balance changes
async function handleBalanceWebhook(event: Stripe.Event) {
  if (event.type === "balance.available") {
    const balance = event.data.object as Stripe.Balance;

    for (const b of balance.available) {
      console.log(`Balance update: ${b.currency.toUpperCase()} available: ${b.amount / 100}`);

      // Alert if balance drops below threshold
      if (b.currency === "usd" && b.amount < 100000) { // Less than $1,000
        await alertFinanceTeam({
          currency: b.currency,
          amount: b.amount,
          message: "USD balance below $1,000 threshold",
        });
      }
    }
  }
}
```

---

## Common Pitfalls

1. **Confusing available and pending**: Payouts and refunds draw from `available` only, not `pending`. A $10,000 pending balance cannot be used for immediate payouts or refunds. Wait for the settlement period.

2. **Not accounting for fees in reconciliation**: The `amount` field is gross; the `net` field is what you actually receive. Always use `net` for revenue calculations and `fee` for cost tracking.

3. **Ignoring multi-currency balances**: If you accept payments in multiple currencies, you have separate balances for each. A $5,000 USD balance cannot cover a 5,000 EUR refund.

4. **Not paginating balance transactions**: The API returns max 100 transactions per call. For reconciliation, always paginate using `has_more` and `starting_after` to get complete data.

5. **Assuming real-time balance accuracy**: Balance updates are near-real-time but not instantaneous. For critical decisions (large payouts), retrieve the balance immediately before acting.

6. **Not monitoring for negative balances**: Negative balances halt automatic payouts and may trigger Stripe to request a manual top-up. Set up alerts on the `balance.available` webhook.

7. **Reconciling on `created` instead of `available_on`**: The `created` timestamp is when the transaction occurred; `available_on` is when funds become available for payout. Use the correct timestamp for your reconciliation needs.

8. **Missing the reporting delay**: Daily balance reports computed at midnight UTC are available by noon the next day. Do not expect same-day reporting for late-day transactions.

9. **Not matching payouts to transactions**: Use the `payout` parameter when listing balance transactions to see exactly which transactions were included in a specific payout. This is essential for bank statement reconciliation.

10. **Ignoring connect_reserved**: For Connect platforms, the `connect_reserved` balance is set aside for connected account operations. It reduces your effective available balance.

11. **Not handling instant_available separately**: The `instant_available` balance may be less than `available`. Not all available funds are eligible for instant payouts.

12. **Balance transaction types for accounting**: Map `reporting_category` to your accounting categories. Do not rely solely on `type` as it is more granular than needed for most accounting systems.
