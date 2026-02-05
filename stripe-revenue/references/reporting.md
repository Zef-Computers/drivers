# Stripe Reporting

Comprehensive guide to Stripe's built-in financial reports, the Report Runs API, and programmatic report generation.

## Table of Contents

- [Overview](#overview)
- [Built-in Financial Reports](#built-in-financial-reports)
  - [Balance Report](#balance-report)
  - [Payout Reconciliation](#payout-reconciliation)
  - [Ending Balance Reconciliation](#ending-balance-reconciliation)
- [Reporting Categories](#reporting-categories)
- [Report Runs API](#report-runs-api)
- [Available Report Types](#available-report-types)
- [Downloading Reports Programmatically](#downloading-reports-programmatically)
- [Scheduled Reports](#scheduled-reports)
- [Activity Reports](#activity-reports)
- [Connected Account Reports](#connected-account-reports)
- [Report Filters and Settings](#report-filters-and-settings)
- [Integration with Accounting Systems](#integration-with-accounting-systems)
- [Webhooks for Reports](#webhooks-for-reports)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe provides built-in financial reports for reconciling your Stripe activity with your accounting records. Key capabilities:

- **Balance report**: Reconcile your Stripe balance like a bank statement
- **Payout reconciliation**: Break down individual transactions within each payout
- **Report Runs API**: Generate and download reports programmatically
- **Scheduled reports**: Automated daily, weekly, or monthly delivery
- **Multiple formats**: CSV, PDF, Excel exports
- **Reporting categories**: Standardized transaction categorization
- **Partner integrations**: NetSuite, Xero, QuickBooks connectors

---

## Built-in Financial Reports

### Balance Report

The balance report shows all activity in your Stripe balance, functioning like a bank statement.

**What it shows**:
- Starting balance for the period
- All balance transactions (charges, refunds, fees, payouts, adjustments)
- Ending balance
- Breakdown by reporting category

**Access**: Dashboard -> Reports -> Balance

```
Example Balance Report for January 2025:

Starting Balance (Jan 1):          $12,450.00
+ Charges:                        +$85,200.00
+ Other Income:                      +$150.00
- Refunds:                         -$3,400.00
- Stripe Fees:                     -$2,556.00
- Payouts:                        -$78,000.00
- Disputes:                          -$450.00
= Ending Balance (Jan 31):         $13,394.00
```

### Payout Reconciliation

Maps each payout to your bank account back to its component transactions.

**What it shows**:
- Each payout amount and date
- Individual charges, refunds, and fees within each payout
- Any adjustments or reserves

**Access**: Dashboard -> Reports -> Payout reconciliation

```typescript
// Programmatic payout reconciliation
async function reconcilePayout(payoutId: string): Promise<void> {
  // Get the payout details
  const payout = await stripe.payouts.retrieve(payoutId);
  console.log(`Payout ${payout.id}: ${payout.amount / 100} ${payout.currency}`);
  console.log(`Arrival date: ${new Date(payout.arrival_date * 1000).toISOString()}`);

  // Get all balance transactions for this payout
  const balanceTransactions = await stripe.balanceTransactions.list({
    payout: payoutId,
    limit: 100,
  });

  let totalCharges = 0;
  let totalRefunds = 0;
  let totalFees = 0;

  for (const bt of balanceTransactions.data) {
    switch (bt.reporting_category) {
      case 'charge':
        totalCharges += bt.amount;
        break;
      case 'refund':
        totalRefunds += bt.amount; // negative
        break;
      case 'fee':
        totalFees += bt.fee;
        break;
    }
    console.log(`  ${bt.reporting_category}: ${bt.amount / 100} (fee: ${bt.fee / 100})`);
  }

  console.log(`Summary: Charges=${totalCharges / 100}, Refunds=${totalRefunds / 100}, Fees=${totalFees / 100}`);
}
```

### Ending Balance Reconciliation

Verifies that your Stripe balance matches the expected ending balance based on all transactions.

**What it shows**:
- Opening balance
- Sum of all balance-affecting transactions
- Expected ending balance
- Actual ending balance
- Any discrepancies

**Use case**: Month-end close process, audit preparation

---

## Reporting Categories

The `reporting_category` field on `BalanceTransaction` objects provides standardized categorization for financial reporting. It is more useful than the raw `type` field.

### Category Mapping

| `type` (raw) | `reporting_category` | Description |
|-------------|---------------------|-------------|
| `charge`, `payment` | `charge` | Successful payments received |
| `refund`, `payment_refund` | `refund` | Refunds issued |
| `adjustment` | `dispute` | Dispute-related adjustments |
| `adjustment` | `dispute_reversal` | Dispute reversals (won disputes) |
| `payout_cancel`, `payout_failure` | `payout_reversal` | Payout reversals |
| `transfer`, `recipient_transfer` | `transfer` | Transfers (Connect) |
| `application_fee` | `platform_earning` | Platform application fees |
| `stripe_fee` | `fee` | Stripe processing fees |
| `reserve_transaction` | `connect_reserved_funds` | Connect reserve changes |
| `partial capture release` | `partial_capture_reversal` | Uncaptured authorized amounts |

### Using Reporting Categories

```typescript
// Fetch balance transactions with reporting categories
const transactions = await stripe.balanceTransactions.list({
  created: {
    gte: Math.floor(new Date('2025-01-01').getTime() / 1000),
    lte: Math.floor(new Date('2025-01-31').getTime() / 1000),
  },
  limit: 100,
});

// Group by reporting category
const summary: Record<string, { count: number; amount: number; fee: number }> = {};

for (const bt of transactions.data) {
  const cat = bt.reporting_category;
  if (!summary[cat]) {
    summary[cat] = { count: 0, amount: 0, fee: 0 };
  }
  summary[cat].count++;
  summary[cat].amount += bt.amount;
  summary[cat].fee += bt.fee;
}

for (const [category, data] of Object.entries(summary)) {
  console.log(
    `${category}: ${data.count} transactions, ` +
    `amount=${data.amount / 100}, fees=${data.fee / 100}`
  );
}
```

---

## Report Runs API

The Report Runs API allows you to generate and download financial reports programmatically.

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/reporting/report_runs` | Create a new report run |
| `GET` | `/v1/reporting/report_runs/:id` | Retrieve a report run |
| `GET` | `/v1/reporting/report_runs` | List report runs |

### Creating a Report Run

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Create a balance summary report
const reportRun = await stripe.reporting.reportRuns.create({
  report_type: 'balance.summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
    currency: 'usd',
    reporting_category: 'charge', // Optional: filter by category
  },
});

console.log('Report run created:', reportRun.id);
console.log('Status:', reportRun.status); // 'pending'
```

### Report Run Status Flow

```
pending -> succeeded -> (download available)
pending -> failed -> (check error field)
```

### Polling for Completion

```typescript
async function waitForReport(reportRunId: string): Promise<Stripe.Reporting.ReportRun> {
  const maxAttempts = 60;
  const pollInterval = 5000; // 5 seconds

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    const run = await stripe.reporting.reportRuns.retrieve(reportRunId);

    if (run.status === 'succeeded') {
      return run;
    }

    if (run.status === 'failed') {
      throw new Error(`Report failed: ${run.error}`);
    }

    await new Promise(resolve => setTimeout(resolve, pollInterval));
  }

  throw new Error('Report generation timed out');
}

// Usage
const completedRun = await waitForReport(reportRun.id);
console.log('Download URL:', completedRun.result?.url);
```

---

## Available Report Types

### Balance Reports

| Report Type ID | Description |
|---------------|-------------|
| `balance.summary.1` | Balance summary (like a bank statement) |
| `balance_change_from_activity.summary.1` | Activity summary by reporting category |
| `balance_change_from_activity.itemized.3` | Itemized balance changes |

### Payout Reports

| Report Type ID | Description |
|---------------|-------------|
| `payouts.summary.1` | Payout summary |
| `payouts.itemized.3` | Itemized transactions per payout |
| `payout_reconciliation.summary.1` | Payout reconciliation overview |
| `payout_reconciliation.itemized.5` | Detailed payout reconciliation |

### Ending Balance Reports

| Report Type ID | Description |
|---------------|-------------|
| `ending_balance_reconciliation.summary.1` | Ending balance summary |
| `ending_balance_reconciliation.itemized.4` | Itemized ending balance |

### Connect Reports

| Report Type ID | Description |
|---------------|-------------|
| `connected_account_balance_change_from_activity.summary.1` | Connected account activity |
| `connected_account_balance_change_from_activity.itemized.3` | Itemized connected activity |
| `connected_account_payouts.summary.1` | Connected account payouts |
| `connected_account_payouts.itemized.3` | Itemized connected payouts |
| `connected_account_ending_balance_reconciliation.summary.1` | Connected ending balance |

### Revenue Recognition Reports

| Report Type ID | Description |
|---------------|-------------|
| `revenue_recognition.deferred_revenue_summary.1` | Deferred revenue balances |
| `revenue_recognition.revenue_waterfall.1` | Revenue waterfall projections |
| `revenue_recognition.journal_entries.1` | Exportable journal entries |
| `revenue_recognition.debits_and_credits.1` | Full double-entry detail |

### Tax Reports

| Report Type ID | Description |
|---------------|-------------|
| `tax.transactions.1` | Tax transaction details |

---

## Downloading Reports Programmatically

### Complete Download Workflow

```typescript
import Stripe from 'stripe';
import { writeFile } from 'fs/promises';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

async function downloadReport(
  reportType: string,
  startDate: Date,
  endDate: Date,
  outputPath: string,
): Promise<void> {
  // Step 1: Create the report run
  console.log(`Creating ${reportType} report...`);
  const reportRun = await stripe.reporting.reportRuns.create({
    report_type: reportType,
    parameters: {
      interval_start: Math.floor(startDate.getTime() / 1000),
      interval_end: Math.floor(endDate.getTime() / 1000),
    },
  });

  // Step 2: Wait for completion
  console.log(`Waiting for report ${reportRun.id}...`);
  let run = reportRun;
  while (run.status === 'pending') {
    await new Promise(resolve => setTimeout(resolve, 5000));
    run = await stripe.reporting.reportRuns.retrieve(run.id);
    console.log(`  Status: ${run.status}`);
  }

  if (run.status === 'failed') {
    throw new Error(`Report failed: ${run.error}`);
  }

  // Step 3: Download the file
  const downloadUrl = run.result!.url!;
  console.log(`Downloading from: ${downloadUrl}`);

  const response = await fetch(downloadUrl, {
    headers: {
      Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
    },
  });

  if (!response.ok) {
    throw new Error(`Download failed: ${response.status}`);
  }

  const buffer = Buffer.from(await response.arrayBuffer());
  await writeFile(outputPath, buffer);
  console.log(`Report saved to: ${outputPath}`);
}

// Download a balance summary for January 2025
await downloadReport(
  'balance.summary.1',
  new Date('2025-01-01'),
  new Date('2025-02-01'),
  './reports/balance-summary-2025-01.csv',
);

// Download payout reconciliation
await downloadReport(
  'payout_reconciliation.itemized.5',
  new Date('2025-01-01'),
  new Date('2025-02-01'),
  './reports/payout-reconciliation-2025-01.csv',
);
```

### Batch Report Generation

```typescript
async function generateMonthlyReports(year: number, month: number): Promise<void> {
  const startDate = new Date(year, month - 1, 1);
  const endDate = new Date(year, month, 1);
  const prefix = `${year}-${String(month).padStart(2, '0')}`;

  const reportTypes = [
    { type: 'balance.summary.1', name: 'balance-summary' },
    { type: 'payout_reconciliation.itemized.5', name: 'payout-reconciliation' },
    { type: 'balance_change_from_activity.itemized.3', name: 'activity-detail' },
    { type: 'ending_balance_reconciliation.summary.1', name: 'ending-balance' },
  ];

  // Create all report runs in parallel
  const runs = await Promise.all(
    reportTypes.map(rt =>
      stripe.reporting.reportRuns.create({
        report_type: rt.type,
        parameters: {
          interval_start: Math.floor(startDate.getTime() / 1000),
          interval_end: Math.floor(endDate.getTime() / 1000),
        },
      }).then(run => ({ ...rt, runId: run.id }))
    ),
  );

  // Poll all runs until complete
  for (const run of runs) {
    let status = 'pending';
    while (status === 'pending') {
      await new Promise(resolve => setTimeout(resolve, 5000));
      const result = await stripe.reporting.reportRuns.retrieve(run.runId);
      status = result.status;

      if (status === 'succeeded') {
        // Download the report
        const response = await fetch(result.result!.url!, {
          headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
        });
        const buffer = Buffer.from(await response.arrayBuffer());
        await writeFile(`./reports/${prefix}-${run.name}.csv`, buffer);
        console.log(`Downloaded: ${run.name}`);
      } else if (status === 'failed') {
        console.error(`Failed: ${run.name} - ${result.error}`);
      }
    }
  }
}

// Generate all reports for January 2025
await generateMonthlyReports(2025, 1);
```

---

## Scheduled Reports

### Setting Up Scheduled Reports

Configure in Dashboard -> Reports -> Scheduled reports:

1. Select report type
2. Choose frequency: Daily, Weekly, or Monthly
3. Set delivery time
4. Add email recipients
5. Configure filters (currency, reporting category, etc.)

### Scheduled Report Options

| Frequency | Delivery | Content |
|-----------|----------|---------|
| Daily | Next day, configurable time | Previous day's data |
| Weekly | Configurable day and time | Previous week's data |
| Monthly | Configurable day and time | Previous month's data |

### Programmatic Scheduled Reports

For automated scheduled reports, combine the Report Runs API with a cron job or scheduled function:

```typescript
// Example: daily report generation with a cron job
// This would run every day at 8:00 AM UTC

import { CronJob } from 'cron';

const dailyReportJob = new CronJob('0 8 * * *', async () => {
  const yesterday = new Date();
  yesterday.setDate(yesterday.getDate() - 1);
  yesterday.setHours(0, 0, 0, 0);

  const today = new Date();
  today.setHours(0, 0, 0, 0);

  try {
    await downloadReport(
      'balance_change_from_activity.itemized.3',
      yesterday,
      today,
      `./reports/daily-activity-${yesterday.toISOString().slice(0, 10)}.csv`,
    );
    console.log('Daily report generated successfully');
  } catch (error) {
    console.error('Daily report generation failed:', error);
  }
});

dailyReportJob.start();
```

---

## Activity Reports

Activity reports provide a detailed breakdown of all financial activity in your account.

### Transaction-Level Detail

```typescript
// Get detailed activity for a date range
const balanceTransactions = await stripe.balanceTransactions.list({
  created: {
    gte: Math.floor(new Date('2025-01-01').getTime() / 1000),
    lte: Math.floor(new Date('2025-01-31').getTime() / 1000),
  },
  limit: 100,
  expand: ['data.source'],
});

for (const bt of balanceTransactions.data) {
  console.log({
    id: bt.id,
    type: bt.type,
    reporting_category: bt.reporting_category,
    amount: bt.amount / 100,
    fee: bt.fee / 100,
    net: bt.net / 100,
    currency: bt.currency,
    created: new Date(bt.created * 1000).toISOString(),
    description: bt.description,
    source: bt.source,
  });
}
```

### Paginating Through All Transactions

```typescript
async function getAllBalanceTransactions(
  startDate: Date,
  endDate: Date,
): Promise<Stripe.BalanceTransaction[]> {
  const allTransactions: Stripe.BalanceTransaction[] = [];
  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const params: Stripe.BalanceTransactionListParams = {
      created: {
        gte: Math.floor(startDate.getTime() / 1000),
        lte: Math.floor(endDate.getTime() / 1000),
      },
      limit: 100,
    };

    if (startingAfter) {
      params.starting_after = startingAfter;
    }

    const response = await stripe.balanceTransactions.list(params);
    allTransactions.push(...response.data);
    hasMore = response.has_more;

    if (response.data.length > 0) {
      startingAfter = response.data[response.data.length - 1].id;
    }
  }

  return allTransactions;
}

// Get all January 2025 transactions
const transactions = await getAllBalanceTransactions(
  new Date('2025-01-01'),
  new Date('2025-01-31'),
);
console.log(`Total transactions: ${transactions.length}`);
```

---

## Connected Account Reports

For platforms using Stripe Connect, generate reports across connected accounts.

### Connected Account Activity

```typescript
// Report for a specific connected account
const reportRun = await stripe.reporting.reportRuns.create({
  report_type: 'connected_account_balance_change_from_activity.itemized.3',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
    connected_account: 'acct_connected_xxx',
  },
});
```

### Aggregate Platform Report

```typescript
// Summary across all connected accounts
const platformReport = await stripe.reporting.reportRuns.create({
  report_type: 'connected_account_balance_change_from_activity.summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
  },
});
```

### Connected Account Payouts

```typescript
// Payout details for connected accounts
const payoutReport = await stripe.reporting.reportRuns.create({
  report_type: 'connected_account_payouts.itemized.3',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
  },
});
```

---

## Report Filters and Settings

### Common Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `interval_start` | Unix timestamp | Start of reporting period (required) |
| `interval_end` | Unix timestamp | End of reporting period (required) |
| `currency` | string | Filter by currency (e.g., 'usd') |
| `reporting_category` | string | Filter by category (e.g., 'charge', 'refund') |
| `payout` | string | Filter by specific payout ID |
| `connected_account` | string | Filter by connected account |
| `timezone` | string | Timezone for date boundaries |
| `columns` | array | Specific columns to include |

### Currency Filtering

```typescript
// USD-only balance report
const usdReport = await stripe.reporting.reportRuns.create({
  report_type: 'balance.summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
    currency: 'usd',
  },
});
```

### Timezone Configuration

```typescript
// Report in a specific timezone
const report = await stripe.reporting.reportRuns.create({
  report_type: 'balance_change_from_activity.itemized.3',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
    timezone: 'America/New_York',
  },
});
```

---

## Integration with Accounting Systems

### Direct Integrations

Stripe provides native integrations through the Stripe Apps marketplace:

| System | Integration Type | Features |
|--------|-----------------|----------|
| NetSuite | Stripe App | Auto-sync transactions, invoices, payments |
| Xero | Stripe App | Bank feed, invoice matching |
| QuickBooks Online | Stripe App | Transaction sync, categorization |

### Custom Integration Pattern

```typescript
// Build a custom accounting system integration
interface JournalEntry {
  date: string;
  description: string;
  debits: Array<{ account: string; amount: number }>;
  credits: Array<{ account: string; amount: number }>;
  reference: string;
}

function balanceTransactionToJournalEntry(
  bt: Stripe.BalanceTransaction,
  accountMapping: Record<string, string>,
): JournalEntry {
  const date = new Date(bt.created * 1000).toISOString().slice(0, 10);
  const amount = Math.abs(bt.amount) / 100;
  const feeAmount = bt.fee / 100;

  switch (bt.reporting_category) {
    case 'charge':
      return {
        date,
        description: `Payment received: ${bt.description}`,
        debits: [
          { account: accountMapping['stripe_balance'], amount },
        ],
        credits: [
          { account: accountMapping['revenue'], amount: amount - feeAmount },
          { account: accountMapping['stripe_fees'], amount: feeAmount },
        ],
        reference: bt.id,
      };

    case 'refund':
      return {
        date,
        description: `Refund issued: ${bt.description}`,
        debits: [
          { account: accountMapping['refunds'], amount },
        ],
        credits: [
          { account: accountMapping['stripe_balance'], amount },
        ],
        reference: bt.id,
      };

    case 'payout':
      return {
        date,
        description: `Payout to bank: ${bt.description}`,
        debits: [
          { account: accountMapping['bank_account'], amount },
        ],
        credits: [
          { account: accountMapping['stripe_balance'], amount },
        ],
        reference: bt.id,
      };

    default:
      return {
        date,
        description: `${bt.reporting_category}: ${bt.description}`,
        debits: [
          { account: accountMapping['other'], amount },
        ],
        credits: [
          { account: accountMapping['stripe_balance'], amount },
        ],
        reference: bt.id,
      };
  }
}

// Account mapping for your GL
const accountMapping = {
  stripe_balance: '1100',
  bank_account: '1000',
  revenue: '4000',
  stripe_fees: '6100',
  refunds: '4010',
  other: '9999',
};
```

---

## Webhooks for Reports

### Report Completion Webhook

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'reporting.report_run.succeeded': {
      const reportRun = event.data.object as Stripe.Reporting.ReportRun;
      console.log(`Report ready: ${reportRun.report_type}`);
      console.log(`Download: ${reportRun.result?.url}`);

      // Automatically download and process
      await processCompletedReport(reportRun);
      break;
    }

    case 'reporting.report_run.failed': {
      const reportRun = event.data.object as Stripe.Reporting.ReportRun;
      console.error(`Report failed: ${reportRun.report_type}`, reportRun.error);
      // Alert your team
      await notifyReportFailure(reportRun);
      break;
    }
  }

  res.json({ received: true });
});

async function processCompletedReport(reportRun: Stripe.Reporting.ReportRun): Promise<void> {
  const url = reportRun.result?.url;
  if (!url) return;

  const response = await fetch(url, {
    headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
  });

  const csv = await response.text();

  // Parse and ingest into your data warehouse or accounting system
  await ingestReportData(reportRun.report_type, csv);
}
```

---

## Common Pitfalls

### 1. Using Test Mode for Report Runs

**Problem**: Certain report types (especially balance and payout reports) only work with live-mode data. They fail silently or return empty results in test mode.

**Fix**: Use your live-mode API key for financial reports. Test your report download logic with test-mode-compatible report types first, then switch to live mode.

### 2. Not Handling Report Generation Delays

**Problem**: Assuming report runs complete instantly. They can take seconds to several minutes depending on data volume.

**Fix**: Always implement polling or use webhooks. Never assume synchronous completion.

```typescript
// Bad: assumes immediate result
const run = await stripe.reporting.reportRuns.create({ /* ... */ });
console.log(run.result?.url); // null! Report is still pending

// Good: poll until ready
const completedRun = await waitForReport(run.id);
console.log(completedRun.result?.url); // actual URL
```

### 3. Confusing `type` and `reporting_category`

**Problem**: Using the raw `type` field on balance transactions for financial categorization. The `type` field has inconsistent groupings (e.g., card charges vs. alternative payment method charges are different types but the same category).

**Fix**: Always use `reporting_category` for financial reporting. It consolidates related transaction types into meaningful categories.

### 4. Missing Transactions Due to Pagination

**Problem**: Only fetching the first page of balance transactions and missing the rest.

**Fix**: Always paginate through all results using `starting_after` or use auto-pagination.

### 5. Timezone Mismatches

**Problem**: Report date boundaries do not match your accounting periods because of timezone differences.

**Fix**: Set the `timezone` parameter on report runs to match your accounting timezone. Without it, Stripe uses UTC.

### 6. Not Reconciling Payouts Regularly

**Problem**: Payouts to your bank do not match your Stripe balance because individual transactions within payouts are not tracked.

**Fix**: Run payout reconciliation reports weekly. Match each payout to its component transactions. Investigate discrepancies immediately.

### 7. Ignoring Report Run Errors

**Problem**: Report runs fail but the error is not checked, leading to missing data.

**Fix**: Always check `run.status` and handle the `failed` state. Subscribe to the `reporting.report_run.failed` webhook for automated alerting.

### 8. Downloading Reports Without Authentication

**Problem**: Attempting to download the report CSV without including the API key in the request headers.

**Fix**: Always include the `Authorization: Bearer sk_xxx` header when fetching the report file URL.
