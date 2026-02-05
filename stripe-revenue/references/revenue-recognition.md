# Stripe Revenue Recognition

Comprehensive guide to implementing ASC 606 / IFRS 15 compliant revenue recognition with Stripe.

## Table of Contents

- [Overview](#overview)
- [ASC 606 / IFRS 15 Five-Step Model](#asc-606--ifrs-15-five-step-model)
- [Enabling Revenue Recognition](#enabling-revenue-recognition)
- [Revenue Schedules](#revenue-schedules)
- [Recognition Rules](#recognition-rules)
- [Deferred Revenue Tracking](#deferred-revenue-tracking)
- [Waterfall Reports](#waterfall-reports)
- [Journal Entries](#journal-entries)
- [Service Period Recognition](#service-period-recognition)
- [Multi-Element Arrangements](#multi-element-arrangements)
- [Refund and Dispute Impact](#refund-and-dispute-impact)
- [Configuration Options](#configuration-options)
- [API and Programmatic Access](#api-and-programmatic-access)
- [Data Import for Custom Transactions](#data-import-for-custom-transactions)
- [Multi-Currency Handling](#multi-currency-handling)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Revenue Recognition automates the application of ASC 606 (US GAAP) and IFRS 15 (international) standards to your Stripe transactions. It uses double-entry accounting principles with debits and credits, treating each invoice line item as its own performance obligation.

Key capabilities:
- Automatic revenue schedules from subscription and invoice data
- Recognized and deferred revenue summaries
- Downloadable waterfall charts and accounting reports
- Interactive revenue numbers for full audit transparency
- Configurable accounting period controls and recognition rules
- General ledger mapping and chart of accounts integration
- CSV export and API access for journal entries

---

## ASC 606 / IFRS 15 Five-Step Model

Both standards follow the same five-step framework. Stripe Revenue Recognition maps to each step:

### Step 1: Identify the Contract

Stripe maps contracts from:
- **Subscriptions**: The subscription itself is the contract
- **Invoices**: Each invoice represents a contract or contract modification
- **One-time charges**: Individual payment intents or charges

```typescript
// A subscription creates the contract automatically
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_monthly_pro' }],
  // Revenue Recognition automatically picks up this contract
});
```

### Step 2: Identify Performance Obligations

Each invoice line item is treated as a separate performance obligation. Stripe identifies:
- Subscription line items (monthly, annual, etc.)
- One-time invoice line items
- Usage-based metered billing items
- Setup fees and one-time charges on invoices

### Step 3: Determine the Transaction Price

The transaction price is the invoice line item amount, adjusted for:
- Discounts (coupons, promotion codes)
- Taxes (excluded from recognizable revenue)
- Credits and credit notes

### Step 4: Allocate the Transaction Price

For multi-line invoices, each line item amount is its allocated transaction price. For bundled pricing, you configure treatment rules to split allocation.

### Step 5: Recognize Revenue

Revenue is recognized based on the service period:
- **Over time**: Subscription line items with a defined period are amortized evenly
- **Point in time**: Items without a service period are recognized immediately upon invoice finalization

---

## Enabling Revenue Recognition

1. Navigate to **Dashboard -> Settings -> Revenue Recognition**
2. Set your **accounting period start date** (typically your fiscal year start)
3. Configure your **chart of accounts** mapping
4. Set **recognition rules** for different product types
5. Review and close accounting periods monthly

```typescript
// No API call needed to enable -- it's a Dashboard setting.
// Once enabled, Stripe processes all existing and new transactions.

// You can verify it's active by checking for revenue recognition data:
const summary = await stripe.reporting.reportRuns.create({
  report_type: 'revenue_recognition.deferred_revenue_summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
  },
});
```

---

## Revenue Schedules

A revenue schedule defines how and when revenue from a transaction is recognized over time.

### Automatic Schedule Generation

Stripe automatically generates revenue schedules for:

| Transaction Type | Schedule Behavior |
|-----------------|-------------------|
| Monthly subscription | Recognized evenly over the billing period |
| Annual subscription | Spread over 12 months |
| One-time invoice item with period | Spread over the defined service period |
| One-time charge (no period) | Recognized immediately at finalization |
| Metered usage | Recognized at the end of the billing period |

### How Schedules Work

```
Example: $1,200 annual subscription starting Jan 1

Month     | Recognized | Deferred Remaining
----------|------------|-------------------
January   | $100       | $1,100
February  | $100       | $1,000
March     | $100       | $900
...       | ...        | ...
December  | $100       | $0
```

### Custom Service Periods on Invoice Line Items

```typescript
// Create an invoice with explicit service periods
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  auto_advance: true,
});

await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  amount: 12000, // $120.00
  currency: 'usd',
  description: 'Annual support contract',
  period: {
    start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    end: Math.floor(new Date('2026-01-01').getTime() / 1000),
  },
});

// Revenue Recognition will amortize $120 over 12 months
```

---

## Recognition Rules

Recognition rules control how Stripe treats different types of revenue. Configure these in Dashboard -> Revenue Recognition -> Settings.

### Default Rules

| Scenario | Default Treatment |
|----------|------------------|
| Subscription invoices | Amortized evenly over the billing period |
| One-time items with period | Amortized over the defined period |
| One-time items without period | Recognized at invoice finalization |
| Metered billing | Recognized when invoice is finalized (end of period) |

### Custom Treatment Rules

You can override defaults by creating treatment rules that match on:
- **Product**: Apply rules to specific products
- **Price**: Apply rules to specific price objects
- **Metadata**: Match on invoice or line item metadata
- **Description patterns**: Match on line item descriptions

```typescript
// Use metadata to tag line items for custom recognition treatment
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 50000,
  currency: 'usd',
  description: 'Implementation services',
  metadata: {
    revenue_treatment: 'immediate', // Custom tag for your treatment rule
    project_id: 'proj_123',
  },
});
```

### Exclusion Rules

Exclude certain transactions from revenue recognition entirely:
- Internal test transactions
- Specific product types that are pass-through
- Taxes and fees (excluded by default)

---

## Deferred Revenue Tracking

Deferred revenue represents amounts collected but not yet earned. Stripe tracks this automatically.

### Deferred Revenue Accounts

The system maintains these key accounts:
- **Deferred Revenue**: Liability account for unrecognized amounts
- **Recognized Revenue**: Income account for earned amounts
- **Contra Revenue**: For refunds and disputes against recognized revenue

### Deferred Revenue Flow

```
Invoice Finalized ($1,200 annual sub):
  DR: Accounts Receivable    $1,200
  CR: Deferred Revenue        $1,200

Monthly Recognition ($100/month):
  DR: Deferred Revenue        $100
  CR: Recognized Revenue      $100

Payment Received:
  DR: Cash (Stripe Balance)   $1,200
  CR: Accounts Receivable     $1,200
```

### Querying Deferred Revenue

```typescript
// Generate a deferred revenue summary report
const reportRun = await stripe.reporting.reportRuns.create({
  report_type: 'revenue_recognition.deferred_revenue_summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-01-31').getTime() / 1000),
  },
});

// Poll until the report is ready
const checkReport = async (id: string): Promise<void> => {
  const run = await stripe.reporting.reportRuns.retrieve(id);
  if (run.status === 'succeeded') {
    console.log('Report download URL:', run.result?.url);
    return;
  }
  if (run.status === 'failed') {
    throw new Error(`Report failed: ${run.error}`);
  }
  // Still pending, wait and retry
  await new Promise(r => setTimeout(r, 5000));
  return checkReport(id);
};

await checkReport(reportRun.id);
```

---

## Waterfall Reports

Waterfall reports show how revenue recognized in future periods changes over time, giving a forward-looking view of expected revenue recognition.

### What a Waterfall Shows

```
              Jan     Feb     Mar     Apr     May     Jun
As of Jan:   $500    $500    $500    $500    $500    $500
As of Feb:   --      $520    $510    $510    $510    $510
As of Mar:   --      --      $530    $520    $520    $520

Changes show: new bookings, upgrades, downgrades, cancellations, refunds
```

### Generating Waterfall Data

```typescript
// Revenue waterfall report via API
const waterfall = await stripe.reporting.reportRuns.create({
  report_type: 'revenue_recognition.revenue_waterfall.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-07-01').getTime() / 1000),
    columns: ['amount_recognized', 'amount_deferred', 'amount_refunded'],
  },
});
```

### Using Waterfall Data

Common use cases:
- **Forecasting**: Project future recognized revenue
- **Trend analysis**: Track how bookings translate to recognized revenue
- **Audit support**: Show auditors the full revenue recognition timeline
- **Board reporting**: Monthly/quarterly recognized revenue projections

---

## Journal Entries

Stripe generates journal entries that can be exported to your general ledger or accounting system.

### Entry Types

| Event | Debit Account | Credit Account |
|-------|--------------|----------------|
| Invoice finalized | Accounts Receivable | Deferred Revenue |
| Revenue recognized | Deferred Revenue | Recognized Revenue |
| Payment received | Cash / Stripe Balance | Accounts Receivable |
| Refund issued | Contra Revenue / Deferred Revenue | Accounts Receivable |
| Dispute opened | Contra Revenue | Accounts Receivable |
| Dispute won | Accounts Receivable | Contra Revenue |

### Exporting Journal Entries

```typescript
// Export journal entries for a period
const journalEntries = await stripe.reporting.reportRuns.create({
  report_type: 'revenue_recognition.journal_entries.1',
  parameters: {
    interval_start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2025-02-01').getTime() / 1000),
  },
});

// Download the CSV when ready
// The CSV maps to your configured chart of accounts
```

### Chart of Accounts Mapping

Map Stripe's internal accounts to your GL accounts:

```
Stripe Account              -> Your GL Account
─────────────────────────────────────────────
Accounts Receivable         -> 1200 - Trade Receivables
Deferred Revenue            -> 2400 - Unearned Revenue
Recognized Revenue          -> 4000 - Subscription Revenue
Contra Revenue (Refunds)    -> 4010 - Sales Returns
Contra Revenue (Disputes)   -> 4020 - Chargebacks
Cash (Stripe Balance)       -> 1100 - Stripe Cash
```

Configure this mapping in Dashboard -> Revenue Recognition -> Chart of Accounts.

---

## Service Period Recognition

### Subscriptions

For subscriptions, the service period is automatically derived from the billing interval:

```typescript
// Monthly subscription: recognized over each month
const monthlyPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900,
  currency: 'usd',
  recurring: { interval: 'month' },
});

// Annual subscription: recognized over 12 months
const annualPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 29000,
  currency: 'usd',
  recurring: { interval: 'year' },
});
```

### Subscription Changes (Upgrades / Downgrades)

When a subscription is upgraded or downgraded mid-cycle:

```
Original: $100/month plan, Jan 1 - Jan 31
Upgrade to $200/month on Jan 16:

Jan 1-15:  Recognize $50 from original plan (prorated)
Jan 16-31: Recognize $100 from new plan (prorated)
Credit note: Issued for unused portion of original plan

Revenue Recognition automatically handles the proration and
adjusts deferred revenue balances accordingly.
```

```typescript
// Upgrade a subscription - Revenue Recognition handles the rest
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: 'si_xxx',
    price: 'price_premium_monthly',
  }],
  proration_behavior: 'create_prorations',
});
```

### Trial Periods

During trial periods, no revenue is recognized. Recognition begins when the trial ends and the first invoice is finalized.

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_monthly_pro' }],
  trial_period_days: 14,
  // No revenue recognized during the 14-day trial
  // Recognition starts when first paid invoice is finalized
});
```

---

## Multi-Element Arrangements

When a single contract includes multiple deliverables (performance obligations), each must be recognized independently.

### Bundled Subscriptions

```typescript
// A subscription with multiple line items (each is a performance obligation)
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: 'price_platform_access' },  // Recognized over subscription period
    { price: 'price_setup_fee' },         // Recognized immediately (one-time)
    { price: 'price_support_addon' },     // Recognized over subscription period
  ],
});
```

### Invoice with Mixed Obligations

```typescript
// Multi-element invoice: some items recognized over time, some immediately
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
});

// 1. Software license - recognized over 12 months
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  amount: 120000,
  currency: 'usd',
  description: 'Annual software license',
  period: {
    start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    end: Math.floor(new Date('2026-01-01').getTime() / 1000),
  },
});

// 2. Implementation services - recognized immediately (no period)
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  amount: 50000,
  currency: 'usd',
  description: 'Implementation and onboarding',
  // No period = immediate recognition
});

// 3. Training package - recognized over 3 months
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  amount: 30000,
  currency: 'usd',
  description: 'Training program',
  period: {
    start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    end: Math.floor(new Date('2025-04-01').getTime() / 1000),
  },
});

// Finalize to trigger recognition schedules
await stripe.invoices.finalizeInvoice(invoice.id);
```

### Stand-Alone Selling Price Allocation

If you need to allocate a discount across multiple performance obligations based on their stand-alone selling prices, use treatment rules in Revenue Recognition settings to define allocation ratios.

---

## Refund and Dispute Impact

### Refunds

Refunds reverse both recognized and deferred revenue:

```
Scenario: $1,200 annual subscription, 3 months recognized ($300), full refund

Before refund:
  Recognized Revenue: $300
  Deferred Revenue: $900

Full refund journal entries:
  DR: Contra Revenue (Refund)  $300   (reverses recognized)
  DR: Deferred Revenue         $900   (reverses deferred)
  CR: Accounts Receivable      $1,200

After refund:
  Net Recognized Revenue: $0
  Deferred Revenue: $0
```

### Partial Refunds

```typescript
// Partial refund: Revenue Recognition allocates proportionally
const refund = await stripe.refunds.create({
  charge: 'ch_xxx',
  amount: 600, // $6.00 partial refund on a $12.00 charge
});

// If $4 was recognized and $8 deferred:
// Refund splits: $2 contra revenue, $4 deferred revenue reversal
// (proportional to recognized vs. deferred)
```

### Disputes (Chargebacks)

```
Dispute opened:
  DR: Contra Revenue (Dispute)  $amount
  CR: Accounts Receivable       $amount

Dispute won (reversed):
  DR: Accounts Receivable       $amount
  CR: Contra Revenue (Dispute)  $amount

Dispute lost:
  No additional entry (already recorded as contra revenue)
  Dispute fee:
  DR: Dispute Fee Expense       $15.00
  CR: Cash (Stripe Balance)     $15.00
```

---

## Configuration Options

### Accounting Periods

- **Period length**: Monthly (standard) or custom
- **Close date**: When the period becomes read-only
- **Auto-close**: Automatically close periods after a set number of days
- **Reopen**: Reopen a closed period for corrections (creates adjustment entries)

### Recognition Settings

| Setting | Options | Default |
|---------|---------|---------|
| Default recognition | Over time / Immediate | Over time (subscriptions) |
| Proration handling | Automatic / Manual | Automatic |
| Discount allocation | Pro-rata / Specific items | Pro-rata |
| Tax treatment | Exclude from revenue | Exclude |
| Fee treatment | Separate / Net against revenue | Separate |

### General Ledger Mapping

Configure mapping between Stripe accounts and your GL:
1. Go to Dashboard -> Revenue Recognition -> Chart of Accounts
2. Map each Stripe account to your GL account number
3. Set account names and types (asset, liability, revenue, expense)
4. Configure sub-accounts for granular reporting

---

## API and Programmatic Access

### Available Report Types

| Report Type ID | Description |
|---------------|-------------|
| `revenue_recognition.deferred_revenue_summary.1` | Deferred revenue balances |
| `revenue_recognition.revenue_waterfall.1` | Revenue waterfall projections |
| `revenue_recognition.journal_entries.1` | Exportable journal entries |
| `revenue_recognition.debits_and_credits.1` | Full double-entry detail |

### Creating and Downloading Reports

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

async function generateRevenueReport(
  reportType: string,
  startDate: Date,
  endDate: Date,
): Promise<string> {
  // Create the report run
  const reportRun = await stripe.reporting.reportRuns.create({
    report_type: reportType,
    parameters: {
      interval_start: Math.floor(startDate.getTime() / 1000),
      interval_end: Math.floor(endDate.getTime() / 1000),
    },
  });

  // Poll for completion
  let run = reportRun;
  while (run.status === 'pending') {
    await new Promise(resolve => setTimeout(resolve, 5000));
    run = await stripe.reporting.reportRuns.retrieve(run.id);
  }

  if (run.status === 'failed') {
    throw new Error(`Report generation failed: ${run.error}`);
  }

  // Return the download URL
  return run.result!.url!;
}

// Generate a deferred revenue summary for Q1 2025
const url = await generateRevenueReport(
  'revenue_recognition.deferred_revenue_summary.1',
  new Date('2025-01-01'),
  new Date('2025-04-01'),
);
console.log('Download report at:', url);
```

### Webhook Integration

```typescript
// Listen for report completion
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'reporting.report_run.succeeded') {
    const reportRun = event.data.object as Stripe.Reporting.ReportRun;
    const downloadUrl = reportRun.result?.url;

    // Download and ingest into your accounting system
    await syncToAccountingSystem(downloadUrl, reportRun.report_type);
  }

  res.json({ received: true });
});
```

---

## Data Import for Custom Transactions

For revenue from outside Stripe (e.g., wire transfers, off-platform payments), use the Data Import feature.

### Import Format

Prepare a CSV with columns:
- `transaction_id`: Unique identifier
- `amount`: Transaction amount in smallest currency unit
- `currency`: Three-letter ISO currency code
- `customer_id`: Stripe customer ID (optional)
- `description`: Line item description
- `service_period_start`: Unix timestamp
- `service_period_end`: Unix timestamp
- `recognized_at`: When to recognize (optional, for immediate recognition)

### Upload via Dashboard

Dashboard -> Revenue Recognition -> Data Import -> Upload CSV

### Treatment Rules for Imports

Create treatment rules that match on imported transaction metadata to control recognition behavior.

---

## Multi-Currency Handling

Revenue Recognition handles multi-currency transactions by:

1. **Presentment currency**: The currency the customer pays in
2. **Settlement currency**: The currency you receive in your Stripe balance
3. **Reporting currency**: The currency used in revenue reports (configured in settings)

```
Customer pays EUR 100 (presentment)
  -> Settled as USD 108 (settlement, at exchange rate)
  -> Reported as USD 108 (reporting currency)

Revenue schedule uses the settlement amount.
FX gains/losses are tracked separately.
```

Exchange rates are locked at the time of the transaction. Subsequent rate changes do not affect recognized amounts.

---

## Common Pitfalls

### 1. Not Setting Service Periods on Invoice Items

**Problem**: One-time invoice items without a `period` are recognized immediately, even if they represent ongoing services.

**Fix**: Always set `period.start` and `period.end` on invoice items that should be recognized over time.

```typescript
// Wrong: recognized immediately
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 120000,
  description: 'Annual support',
});

// Correct: recognized over 12 months
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 120000,
  description: 'Annual support',
  period: {
    start: Math.floor(new Date('2025-01-01').getTime() / 1000),
    end: Math.floor(new Date('2026-01-01').getTime() / 1000),
  },
});
```

### 2. Closing Accounting Periods Too Late

**Problem**: Leaving periods open allows backdated transactions to modify already-reviewed numbers.

**Fix**: Close periods promptly (within 15-30 days of period end). Use auto-close if possible.

### 3. Ignoring Credit Notes

**Problem**: Issuing credit notes without understanding their revenue recognition impact.

**Fix**: Credit notes create contra revenue entries. Use them intentionally and track the impact on recognized vs. deferred revenue.

### 4. Mixing Tax and Revenue

**Problem**: Tax amounts being included in revenue recognition totals.

**Fix**: Stripe excludes tax by default. Verify your treatment rules do not override this. Tax should flow to a tax liability account, not revenue.

### 5. Not Mapping GL Accounts Before Going Live

**Problem**: Using default Stripe account names makes reconciliation with your accounting system difficult.

**Fix**: Map your chart of accounts in Revenue Recognition settings before your first period close. This ensures journal entries export with your GL account numbers.

### 6. Subscription Upgrades Creating Unexpected Entries

**Problem**: Mid-cycle upgrades generate proration invoices that create additional journal entries, complicating reconciliation.

**Fix**: Understand that upgrades/downgrades generate credit notes (for unused time) and new charges (for the new plan's prorated period). Both flow through Revenue Recognition automatically.

### 7. Forgetting to Handle Disputes

**Problem**: Disputes create contra revenue entries that are often overlooked in month-end close.

**Fix**: Monitor the `charge.dispute.created` webhook and include dispute impact in your monthly revenue reconciliation process.

### 8. Multi-Currency Rounding Differences

**Problem**: Small rounding differences between presentment and settlement currencies cause reconciliation mismatches.

**Fix**: Stripe handles rounding at the transaction level. Accept minor (sub-cent) differences and configure a rounding tolerance in your reconciliation process.
