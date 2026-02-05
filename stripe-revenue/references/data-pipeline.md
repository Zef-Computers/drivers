# Stripe Data Pipeline

Comprehensive guide to exporting Stripe data, building sync pipelines, and integrating with data warehouses.

## Table of Contents

- [Overview](#overview)
- [Stripe Data Pipeline Product](#stripe-data-pipeline-product)
  - [Supported Destinations](#supported-destinations)
  - [Data Warehouse Setup (Snowflake)](#data-warehouse-setup-snowflake)
  - [Data Warehouse Setup (Redshift)](#data-warehouse-setup-redshift)
  - [Cloud Storage Exports](#cloud-storage-exports)
- [Webhook-Based Data Sync](#webhook-based-data-sync)
  - [Setting Up a Webhook Listener](#setting-up-a-webhook-listener)
  - [Event-Driven Sync Architecture](#event-driven-sync-architecture)
  - [Handling Webhook Failures](#handling-webhook-failures)
- [API Pagination for Bulk Data](#api-pagination-for-bulk-data)
  - [Auto-Pagination](#auto-pagination)
  - [Manual Cursor-Based Pagination](#manual-cursor-based-pagination)
  - [Bulk Export Patterns](#bulk-export-patterns)
- [Building Reconciliation Systems](#building-reconciliation-systems)
  - [Payout Reconciliation](#payout-reconciliation)
  - [Invoice Reconciliation](#invoice-reconciliation)
  - [Balance Reconciliation](#balance-reconciliation)
- [Audit Trail Patterns](#audit-trail-patterns)
  - [Event Logging](#event-logging)
  - [Change Tracking](#change-tracking)
  - [Compliance Requirements](#compliance-requirements)
- [Real-Time vs. Batch Processing](#real-time-vs-batch-processing)
- [Data Architecture Patterns](#data-architecture-patterns)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Moving Stripe data into your own systems is essential for analytics, reconciliation, compliance, and reporting. Stripe provides multiple mechanisms:

| Method | Latency | Volume | Complexity | Best For |
|--------|---------|--------|------------|----------|
| Stripe Data Pipeline | Daily batch | Full dataset | Low (no-code) | Warehousing, analytics |
| Webhooks | Near real-time | Event-driven | Medium | Event processing, sync |
| API pagination | On-demand | Any volume | Medium | Backfills, one-time exports |
| Report Runs API | Minutes | Aggregated | Low | Financial reports |
| Sigma | Daily refresh | SQL queries | Low | Ad-hoc analytics |

---

## Stripe Data Pipeline Product

Stripe Data Pipeline is a no-code product that automatically exports all your Stripe data to a data warehouse or cloud storage destination.

### Supported Destinations

| Destination | Type | Setup |
|------------|------|-------|
| Snowflake | Data warehouse | Dashboard configuration |
| Amazon Redshift | Data warehouse | Dashboard configuration |
| Google Cloud Storage | Cloud storage | Dashboard configuration |
| Amazon S3 | Cloud storage | Dashboard configuration |
| Azure Blob Storage | Cloud storage | Dashboard configuration |

### Data Warehouse Setup (Snowflake)

#### Step 1: Configure in Dashboard

```
Dashboard -> Data -> Data Pipeline -> Add destination -> Snowflake
```

Provide:
- Snowflake account identifier
- Database name
- Schema name
- Warehouse name
- User credentials (or use key-pair auth)

#### Step 2: Grant Permissions in Snowflake

```sql
-- Create a dedicated database for Stripe data
CREATE DATABASE stripe_data;
CREATE SCHEMA stripe_data.raw;

-- Create a role for Stripe
CREATE ROLE stripe_loader;
GRANT USAGE ON DATABASE stripe_data TO ROLE stripe_loader;
GRANT USAGE ON SCHEMA stripe_data.raw TO ROLE stripe_loader;
GRANT CREATE TABLE ON SCHEMA stripe_data.raw TO ROLE stripe_loader;
GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA stripe_data.raw TO ROLE stripe_loader;
GRANT INSERT, UPDATE, DELETE ON FUTURE TABLES IN SCHEMA stripe_data.raw TO ROLE stripe_loader;

-- Create a warehouse for loading
CREATE WAREHOUSE stripe_loader_wh
  WITH WAREHOUSE_SIZE = 'X-SMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE;

GRANT USAGE ON WAREHOUSE stripe_loader_wh TO ROLE stripe_loader;

-- Create a user for Stripe
CREATE USER stripe_pipeline
  DEFAULT_ROLE = stripe_loader
  DEFAULT_WAREHOUSE = stripe_loader_wh;

GRANT ROLE stripe_loader TO USER stripe_pipeline;
```

#### Step 3: Query Stripe Data in Snowflake

```sql
-- After initial sync, query your Stripe data
SELECT
  id,
  amount / 100.0 AS amount_usd,
  currency,
  status,
  created
FROM stripe_data.raw.charges
WHERE status = 'succeeded'
  AND created >= DATEADD('month', -1, CURRENT_DATE())
ORDER BY created DESC;

-- MRR calculation in Snowflake
WITH active_subs AS (
  SELECT
    s.id,
    si.price_id,
    p.unit_amount,
    p.recurring_interval,
    si.quantity
  FROM stripe_data.raw.subscriptions s
  JOIN stripe_data.raw.subscription_items si ON si.subscription_id = s.id
  JOIN stripe_data.raw.prices p ON p.id = si.price_id
  WHERE s.status = 'active'
)
SELECT
  SUM(CASE
    WHEN recurring_interval = 'month' THEN unit_amount * quantity
    WHEN recurring_interval = 'year' THEN (unit_amount * quantity) / 12
  END) / 100.0 AS mrr
FROM active_subs;
```

### Data Warehouse Setup (Redshift)

#### Step 1: Configure in Dashboard

```
Dashboard -> Data -> Data Pipeline -> Add destination -> Redshift
```

Provide:
- Cluster endpoint
- Database name
- Schema name
- Port (default 5439)
- User credentials
- S3 staging bucket (for COPY operations)

#### Step 2: Grant Permissions in Redshift

```sql
-- Create schema and user
CREATE SCHEMA stripe_raw;
CREATE USER stripe_pipeline PASSWORD 'secure_password';
GRANT USAGE ON SCHEMA stripe_raw TO stripe_pipeline;
GRANT CREATE ON SCHEMA stripe_raw TO stripe_pipeline;
ALTER DEFAULT PRIVILEGES IN SCHEMA stripe_raw
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO stripe_pipeline;
```

#### Step 3: Query Stripe Data in Redshift

```sql
-- Revenue by month in Redshift
SELECT
  DATE_TRUNC('month', created) AS month,
  COUNT(*) AS charge_count,
  SUM(amount) / 100.0 AS gross_revenue,
  SUM(amount_refunded) / 100.0 AS refunds,
  SUM(amount - amount_refunded) / 100.0 AS net_revenue
FROM stripe_raw.charges
WHERE status = 'succeeded'
GROUP BY 1
ORDER BY 1 DESC;
```

### Cloud Storage Exports

#### S3 Configuration

```
Dashboard -> Data -> Data Pipeline -> Add destination -> Amazon S3
```

Provide:
- S3 bucket name
- Prefix path (e.g., `stripe-data/`)
- IAM role ARN or access key credentials

#### S3 Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowStripePipelineWrite",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::STRIPE_ACCOUNT_ID:root"
      },
      "Action": [
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource": "arn:aws:s3:::your-bucket/stripe-data/*"
    }
  ]
}
```

#### File Format

Data Pipeline exports data as:
- **Format**: CSV or JSON (configurable)
- **Structure**: One file per table per export
- **Naming**: `{prefix}/{table_name}/{date}/{export_id}.csv`
- **Frequency**: Daily exports (configurable)

#### Processing S3 Exports

```typescript
import { S3Client, GetObjectCommand, ListObjectsV2Command } from '@aws-sdk/client-s3';

const s3 = new S3Client({ region: 'us-east-1' });

async function processStripeExport(date: string): Promise<void> {
  // List all files for a given date
  const listCommand = new ListObjectsV2Command({
    Bucket: 'your-bucket',
    Prefix: `stripe-data/charges/${date}/`,
  });

  const objects = await s3.send(listCommand);

  for (const obj of objects.Contents || []) {
    const getCommand = new GetObjectCommand({
      Bucket: 'your-bucket',
      Key: obj.Key!,
    });

    const response = await s3.send(getCommand);
    const body = await response.Body!.transformToString();

    // Parse and process the CSV data
    const rows = parseCSV(body);
    await ingestToDatabase(rows);
  }
}
```

---

## Webhook-Based Data Sync

Webhooks provide near real-time data sync. Stripe sends HTTP POST requests to your endpoint when events occur.

### Setting Up a Webhook Listener

```typescript
import Stripe from 'stripe';
import express from 'express';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const app = express();

// Use raw body for signature verification
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const sig = req.headers['stripe-signature']!;

    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!,
      );
    } catch (err) {
      console.error('Webhook signature verification failed:', err);
      return res.status(400).send('Invalid signature');
    }

    // Process the event
    try {
      await processWebhookEvent(event);
      res.json({ received: true });
    } catch (err) {
      console.error('Event processing failed:', err);
      // Return 200 to prevent retries for application errors
      // Log the error and reprocess later
      res.json({ received: true, error: true });
    }
  },
);

app.listen(3000);
```

### Event-Driven Sync Architecture

```typescript
interface SyncHandler {
  handle(event: Stripe.Event): Promise<void>;
}

class ChargeSyncHandler implements SyncHandler {
  async handle(event: Stripe.Event): Promise<void> {
    const charge = event.data.object as Stripe.Charge;

    switch (event.type) {
      case 'charge.succeeded':
        await this.upsertCharge(charge);
        break;
      case 'charge.refunded':
        await this.updateChargeRefund(charge);
        break;
      case 'charge.failed':
        await this.recordFailedCharge(charge);
        break;
      case 'charge.dispute.created':
        await this.recordDispute(charge);
        break;
    }
  }

  private async upsertCharge(charge: Stripe.Charge): Promise<void> {
    await db.query(`
      INSERT INTO charges (id, amount, currency, status, customer_id, created_at, metadata)
      VALUES ($1, $2, $3, $4, $5, $6, $7)
      ON CONFLICT (id) DO UPDATE SET
        status = EXCLUDED.status,
        amount_refunded = EXCLUDED.amount_refunded,
        updated_at = NOW()
    `, [
      charge.id,
      charge.amount,
      charge.currency,
      charge.status,
      charge.customer,
      new Date(charge.created * 1000),
      JSON.stringify(charge.metadata),
    ]);
  }

  private async updateChargeRefund(charge: Stripe.Charge): Promise<void> {
    await db.query(`
      UPDATE charges
      SET amount_refunded = $2, refunded = $3, updated_at = NOW()
      WHERE id = $1
    `, [charge.id, charge.amount_refunded, charge.refunded]);
  }

  private async recordFailedCharge(charge: Stripe.Charge): Promise<void> {
    await db.query(`
      INSERT INTO failed_charges (id, amount, currency, failure_code, failure_message, created_at)
      VALUES ($1, $2, $3, $4, $5, $6)
      ON CONFLICT (id) DO NOTHING
    `, [
      charge.id,
      charge.amount,
      charge.currency,
      charge.failure_code,
      charge.failure_message,
      new Date(charge.created * 1000),
    ]);
  }

  private async recordDispute(charge: Stripe.Charge): Promise<void> {
    // Handle dispute creation
  }
}

class SubscriptionSyncHandler implements SyncHandler {
  async handle(event: Stripe.Event): Promise<void> {
    const subscription = event.data.object as Stripe.Subscription;

    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
        await this.upsertSubscription(subscription);
        break;
      case 'customer.subscription.deleted':
        await this.markSubscriptionDeleted(subscription);
        break;
    }
  }

  private async upsertSubscription(sub: Stripe.Subscription): Promise<void> {
    await db.query(`
      INSERT INTO subscriptions (
        id, customer_id, status, current_period_start,
        current_period_end, cancel_at_period_end, created_at
      ) VALUES ($1, $2, $3, $4, $5, $6, $7)
      ON CONFLICT (id) DO UPDATE SET
        status = EXCLUDED.status,
        current_period_start = EXCLUDED.current_period_start,
        current_period_end = EXCLUDED.current_period_end,
        cancel_at_period_end = EXCLUDED.cancel_at_period_end,
        updated_at = NOW()
    `, [
      sub.id,
      sub.customer,
      sub.status,
      new Date(sub.current_period_start * 1000),
      new Date(sub.current_period_end * 1000),
      sub.cancel_at_period_end,
      new Date(sub.created * 1000),
    ]);
  }

  private async markSubscriptionDeleted(sub: Stripe.Subscription): Promise<void> {
    await db.query(`
      UPDATE subscriptions
      SET status = 'canceled', canceled_at = $2, ended_at = $3, updated_at = NOW()
      WHERE id = $1
    `, [sub.id, sub.canceled_at ? new Date(sub.canceled_at * 1000) : null,
        sub.ended_at ? new Date(sub.ended_at * 1000) : null]);
  }
}

// Event router
const handlers: Record<string, SyncHandler> = {
  'charge.succeeded': new ChargeSyncHandler(),
  'charge.refunded': new ChargeSyncHandler(),
  'charge.failed': new ChargeSyncHandler(),
  'charge.dispute.created': new ChargeSyncHandler(),
  'customer.subscription.created': new SubscriptionSyncHandler(),
  'customer.subscription.updated': new SubscriptionSyncHandler(),
  'customer.subscription.deleted': new SubscriptionSyncHandler(),
};

async function processWebhookEvent(event: Stripe.Event): Promise<void> {
  const handler = handlers[event.type];
  if (handler) {
    await handler.handle(event);
  } else {
    console.log(`Unhandled event type: ${event.type}`);
  }
}
```

### Handling Webhook Failures

```typescript
// Implement idempotency to handle redelivered events
class IdempotentEventProcessor {
  private processedEvents = new Set<string>();

  async process(event: Stripe.Event): Promise<boolean> {
    // Check if already processed (use database in production)
    const exists = await db.query(
      'SELECT 1 FROM processed_events WHERE event_id = $1',
      [event.id],
    );

    if (exists.rows.length > 0) {
      console.log(`Event ${event.id} already processed, skipping`);
      return false;
    }

    // Process the event in a transaction
    await db.query('BEGIN');
    try {
      // Record the event as processed
      await db.query(
        'INSERT INTO processed_events (event_id, type, created_at) VALUES ($1, $2, NOW())',
        [event.id, event.type],
      );

      // Process the event
      await processWebhookEvent(event);

      await db.query('COMMIT');
      return true;
    } catch (error) {
      await db.query('ROLLBACK');
      throw error;
    }
  }
}
```

#### Retry Strategy

Stripe retries failed webhook deliveries with exponential backoff:

```
Attempt 1: Immediate
Attempt 2: ~1 hour later
Attempt 3: ~2 hours later
Attempt 4: ~4 hours later
... up to 72 hours total
```

#### Recovering Missed Events

```typescript
// Fetch events that may have been missed
async function recoverMissedEvents(since: Date): Promise<void> {
  const events = await stripe.events.list({
    created: { gte: Math.floor(since.getTime() / 1000) },
    limit: 100,
  });

  for await (const event of stripe.events.list({
    created: { gte: Math.floor(since.getTime() / 1000) },
    limit: 100,
  })) {
    // Check if this event was already processed
    const exists = await db.query(
      'SELECT 1 FROM processed_events WHERE event_id = $1',
      [event.id],
    );

    if (exists.rows.length === 0) {
      console.log(`Recovering missed event: ${event.id} (${event.type})`);
      await processWebhookEvent(event);
    }
  }
}
```

---

## API Pagination for Bulk Data

### Auto-Pagination

The Stripe Node.js SDK supports automatic pagination:

```typescript
// Auto-paginate through all charges
const allCharges: Stripe.Charge[] = [];

for await (const charge of stripe.charges.list({
  created: {
    gte: Math.floor(new Date('2025-01-01').getTime() / 1000),
    lte: Math.floor(new Date('2025-01-31').getTime() / 1000),
  },
  limit: 100,
})) {
  allCharges.push(charge);
}

console.log(`Fetched ${allCharges.length} charges`);
```

### Manual Cursor-Based Pagination

```typescript
async function paginateCharges(
  startDate: Date,
  endDate: Date,
): Promise<Stripe.Charge[]> {
  const allCharges: Stripe.Charge[] = [];
  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const params: Stripe.ChargeListParams = {
      created: {
        gte: Math.floor(startDate.getTime() / 1000),
        lte: Math.floor(endDate.getTime() / 1000),
      },
      limit: 100,
    };

    if (startingAfter) {
      params.starting_after = startingAfter;
    }

    const response = await stripe.charges.list(params);
    allCharges.push(...response.data);
    hasMore = response.has_more;

    if (response.data.length > 0) {
      startingAfter = response.data[response.data.length - 1].id;
    }

    // Respect rate limits
    await new Promise(resolve => setTimeout(resolve, 100));
  }

  return allCharges;
}
```

### Bulk Export Patterns

#### Full Data Export

```typescript
interface ExportConfig {
  startDate: Date;
  endDate: Date;
  outputDir: string;
}

async function fullStripeExport(config: ExportConfig): Promise<void> {
  const { startDate, endDate, outputDir } = config;
  const dateFilter = {
    gte: Math.floor(startDate.getTime() / 1000),
    lte: Math.floor(endDate.getTime() / 1000),
  };

  // Export charges
  console.log('Exporting charges...');
  const charges: Stripe.Charge[] = [];
  for await (const charge of stripe.charges.list({ created: dateFilter, limit: 100 })) {
    charges.push(charge);
  }
  await writeJSON(`${outputDir}/charges.json`, charges);
  console.log(`  ${charges.length} charges exported`);

  // Export customers
  console.log('Exporting customers...');
  const customers: Stripe.Customer[] = [];
  for await (const customer of stripe.customers.list({ created: dateFilter, limit: 100 })) {
    customers.push(customer);
  }
  await writeJSON(`${outputDir}/customers.json`, customers);
  console.log(`  ${customers.length} customers exported`);

  // Export subscriptions
  console.log('Exporting subscriptions...');
  const subscriptions: Stripe.Subscription[] = [];
  for await (const sub of stripe.subscriptions.list({ created: dateFilter, limit: 100 })) {
    subscriptions.push(sub);
  }
  await writeJSON(`${outputDir}/subscriptions.json`, subscriptions);
  console.log(`  ${subscriptions.length} subscriptions exported`);

  // Export invoices
  console.log('Exporting invoices...');
  const invoices: Stripe.Invoice[] = [];
  for await (const invoice of stripe.invoices.list({ created: dateFilter, limit: 100 })) {
    invoices.push(invoice);
  }
  await writeJSON(`${outputDir}/invoices.json`, invoices);
  console.log(`  ${invoices.length} invoices exported`);

  // Export balance transactions
  console.log('Exporting balance transactions...');
  const balanceTxns: Stripe.BalanceTransaction[] = [];
  for await (const bt of stripe.balanceTransactions.list({ created: dateFilter, limit: 100 })) {
    balanceTxns.push(bt);
  }
  await writeJSON(`${outputDir}/balance_transactions.json`, balanceTxns);
  console.log(`  ${balanceTxns.length} balance transactions exported`);
}

async function writeJSON(path: string, data: unknown): Promise<void> {
  const { writeFile } = await import('fs/promises');
  await writeFile(path, JSON.stringify(data, null, 2));
}
```

#### Incremental Sync Pattern

```typescript
class IncrementalStripeSync {
  private lastSyncTimestamps: Record<string, number> = {};

  async syncCharges(): Promise<number> {
    const lastSync = this.lastSyncTimestamps['charges'] || 0;
    let count = 0;

    for await (const charge of stripe.charges.list({
      created: { gt: lastSync },
      limit: 100,
    })) {
      await this.upsertCharge(charge);
      count++;
      this.lastSyncTimestamps['charges'] = Math.max(
        this.lastSyncTimestamps['charges'] || 0,
        charge.created,
      );
    }

    console.log(`Synced ${count} new/updated charges`);
    return count;
  }

  async syncSubscriptions(): Promise<number> {
    const lastSync = this.lastSyncTimestamps['subscriptions'] || 0;
    let count = 0;

    for await (const sub of stripe.subscriptions.list({
      created: { gt: lastSync },
      limit: 100,
    })) {
      await this.upsertSubscription(sub);
      count++;
      this.lastSyncTimestamps['subscriptions'] = Math.max(
        this.lastSyncTimestamps['subscriptions'] || 0,
        sub.created,
      );
    }

    console.log(`Synced ${count} new/updated subscriptions`);
    return count;
  }

  async runFullSync(): Promise<void> {
    await Promise.all([
      this.syncCharges(),
      this.syncSubscriptions(),
    ]);
    // Persist lastSyncTimestamps to database
    await this.persistSyncState();
  }

  private async upsertCharge(charge: Stripe.Charge): Promise<void> {
    // Database upsert logic
  }

  private async upsertSubscription(sub: Stripe.Subscription): Promise<void> {
    // Database upsert logic
  }

  private async persistSyncState(): Promise<void> {
    // Save lastSyncTimestamps to database/file
  }
}
```

### Rate Limiting

Stripe's API has rate limits. Handle them gracefully:

```typescript
class RateLimitedStripeClient {
  private requestQueue: Array<() => Promise<unknown>> = [];
  private processing = false;
  private requestsPerSecond = 25; // Conservative limit (Stripe allows 100/s in live mode)

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    return new Promise((resolve, reject) => {
      this.requestQueue.push(async () => {
        try {
          const result = await fn();
          resolve(result);
        } catch (error: any) {
          if (error?.statusCode === 429) {
            // Rate limited -- wait and retry
            const retryAfter = parseInt(error.headers?.['retry-after'] || '1', 10);
            console.warn(`Rate limited. Retrying after ${retryAfter}s...`);
            await new Promise(r => setTimeout(r, retryAfter * 1000));
            try {
              const result = await fn();
              resolve(result);
            } catch (retryError) {
              reject(retryError);
            }
          } else {
            reject(error);
          }
        }
      });
      this.processQueue();
    });
  }

  private async processQueue(): Promise<void> {
    if (this.processing) return;
    this.processing = true;

    while (this.requestQueue.length > 0) {
      const fn = this.requestQueue.shift()!;
      await fn();
      await new Promise(r => setTimeout(r, 1000 / this.requestsPerSecond));
    }

    this.processing = false;
  }
}
```

---

## Building Reconciliation Systems

### Payout Reconciliation

Match payouts to your bank with their component Stripe transactions:

```typescript
interface PayoutReconciliation {
  payoutId: string;
  amount: number;
  arrivalDate: Date;
  transactions: Array<{
    id: string;
    type: string;
    amount: number;
    fee: number;
    net: number;
  }>;
  calculatedTotal: number;
  isBalanced: boolean;
}

async function reconcilePayout(payoutId: string): Promise<PayoutReconciliation> {
  const payout = await stripe.payouts.retrieve(payoutId);

  const transactions: PayoutReconciliation['transactions'] = [];
  let calculatedTotal = 0;

  for await (const bt of stripe.balanceTransactions.list({
    payout: payoutId,
    limit: 100,
  })) {
    transactions.push({
      id: bt.id,
      type: bt.reporting_category,
      amount: bt.amount,
      fee: bt.fee,
      net: bt.net,
    });
    calculatedTotal += bt.net;
  }

  return {
    payoutId: payout.id,
    amount: payout.amount,
    arrivalDate: new Date(payout.arrival_date * 1000),
    transactions,
    calculatedTotal,
    isBalanced: payout.amount === calculatedTotal,
  };
}

// Reconcile all payouts for a month
async function monthlyPayoutReconciliation(
  year: number,
  month: number,
): Promise<void> {
  const startDate = new Date(year, month - 1, 1);
  const endDate = new Date(year, month, 1);

  const discrepancies: PayoutReconciliation[] = [];

  for await (const payout of stripe.payouts.list({
    arrival_date: {
      gte: Math.floor(startDate.getTime() / 1000),
      lt: Math.floor(endDate.getTime() / 1000),
    },
    limit: 100,
  })) {
    const reconciliation = await reconcilePayout(payout.id);

    if (!reconciliation.isBalanced) {
      discrepancies.push(reconciliation);
      console.warn(
        `Discrepancy in payout ${payout.id}: ` +
        `Expected ${payout.amount}, calculated ${reconciliation.calculatedTotal}`
      );
    }
  }

  if (discrepancies.length === 0) {
    console.log('All payouts reconciled successfully');
  } else {
    console.warn(`${discrepancies.length} payouts have discrepancies`);
  }
}
```

### Invoice Reconciliation

Match invoices to their corresponding charges and payments:

```typescript
interface InvoiceReconciliation {
  invoiceId: string;
  amountDue: number;
  amountPaid: number;
  status: string;
  chargeId: string | null;
  paymentIntentId: string | null;
  isReconciled: boolean;
  discrepancy: number;
}

async function reconcileInvoices(
  startDate: Date,
  endDate: Date,
): Promise<InvoiceReconciliation[]> {
  const results: InvoiceReconciliation[] = [];

  for await (const invoice of stripe.invoices.list({
    created: {
      gte: Math.floor(startDate.getTime() / 1000),
      lte: Math.floor(endDate.getTime() / 1000),
    },
    status: 'paid',
    limit: 100,
  })) {
    let chargeAmount = 0;

    if (invoice.charge) {
      const chargeId = typeof invoice.charge === 'string'
        ? invoice.charge
        : invoice.charge.id;
      const charge = await stripe.charges.retrieve(chargeId);
      chargeAmount = charge.amount - charge.amount_refunded;
    }

    const discrepancy = invoice.amount_paid - chargeAmount;

    results.push({
      invoiceId: invoice.id,
      amountDue: invoice.amount_due,
      amountPaid: invoice.amount_paid,
      status: invoice.status!,
      chargeId: typeof invoice.charge === 'string' ? invoice.charge : invoice.charge?.id || null,
      paymentIntentId: typeof invoice.payment_intent === 'string'
        ? invoice.payment_intent
        : invoice.payment_intent?.id || null,
      isReconciled: discrepancy === 0,
      discrepancy,
    });
  }

  return results;
}
```

### Balance Reconciliation

Verify your Stripe balance matches expected values:

```typescript
async function reconcileBalance(date: Date): Promise<{
  expectedBalance: number;
  actualBalance: number;
  isBalanced: boolean;
}> {
  // Get current balance
  const balance = await stripe.balance.retrieve();
  const availableUSD = balance.available.find(b => b.currency === 'usd');
  const pendingUSD = balance.pending.find(b => b.currency === 'usd');
  const actualBalance = (availableUSD?.amount || 0) + (pendingUSD?.amount || 0);

  // Calculate expected balance from transactions
  let expectedBalance = 0;

  for await (const bt of stripe.balanceTransactions.list({
    created: { lte: Math.floor(date.getTime() / 1000) },
    limit: 100,
  })) {
    expectedBalance += bt.net;
  }

  return {
    expectedBalance,
    actualBalance,
    isBalanced: expectedBalance === actualBalance,
  };
}
```

---

## Audit Trail Patterns

### Event Logging

Build a complete audit trail of all Stripe activity:

```typescript
interface AuditEntry {
  eventId: string;
  eventType: string;
  objectId: string;
  objectType: string;
  timestamp: Date;
  data: Record<string, unknown>;
  previousAttributes: Record<string, unknown> | null;
}

async function logAuditEntry(event: Stripe.Event): Promise<void> {
  const entry: AuditEntry = {
    eventId: event.id,
    eventType: event.type,
    objectId: (event.data.object as any).id,
    objectType: (event.data.object as any).object,
    timestamp: new Date(event.created * 1000),
    data: event.data.object as Record<string, unknown>,
    previousAttributes: event.data.previous_attributes || null,
  };

  await db.query(`
    INSERT INTO stripe_audit_log (
      event_id, event_type, object_id, object_type,
      timestamp, data, previous_attributes
    ) VALUES ($1, $2, $3, $4, $5, $6, $7)
    ON CONFLICT (event_id) DO NOTHING
  `, [
    entry.eventId,
    entry.eventType,
    entry.objectId,
    entry.objectType,
    entry.timestamp,
    JSON.stringify(entry.data),
    entry.previousAttributes ? JSON.stringify(entry.previousAttributes) : null,
  ]);
}
```

### Change Tracking

Track specific field changes for compliance:

```typescript
async function trackChanges(event: Stripe.Event): Promise<void> {
  if (!event.data.previous_attributes) return;

  const changes = event.data.previous_attributes;
  const current = event.data.object as Record<string, unknown>;

  for (const [field, oldValue] of Object.entries(changes)) {
    const newValue = current[field];

    await db.query(`
      INSERT INTO stripe_change_log (
        event_id, object_id, object_type, field_name,
        old_value, new_value, changed_at
      ) VALUES ($1, $2, $3, $4, $5, $6, $7)
    `, [
      event.id,
      (current as any).id,
      (current as any).object,
      field,
      JSON.stringify(oldValue),
      JSON.stringify(newValue),
      new Date(event.created * 1000),
    ]);
  }
}
```

### Compliance Requirements

#### SOC 2 / PCI Compliance

```typescript
// Mask sensitive data before logging
function maskSensitiveData(data: Record<string, unknown>): Record<string, unknown> {
  const sensitiveFields = [
    'card', 'bank_account', 'source', 'payment_method',
    'tax_id', 'ssn_last_4',
  ];

  const masked = { ...data };
  for (const field of sensitiveFields) {
    if (masked[field]) {
      masked[field] = '[REDACTED]';
    }
  }
  return masked;
}

// Retention policy: purge old audit logs
async function purgeOldAuditLogs(retentionDays: number): Promise<number> {
  const cutoff = new Date();
  cutoff.setDate(cutoff.getDate() - retentionDays);

  const result = await db.query(`
    DELETE FROM stripe_audit_log
    WHERE timestamp < $1
    RETURNING event_id
  `, [cutoff]);

  return result.rowCount;
}
```

---

## Real-Time vs. Batch Processing

### When to Use Each

| Use Case | Approach | Why |
|----------|----------|-----|
| Dashboard metrics | Webhooks | Users expect real-time data |
| Dunning / payment failure alerts | Webhooks | Time-sensitive actions |
| Monthly financial close | Batch (Report Runs) | Accuracy over speed |
| Data warehouse analytics | Data Pipeline / Batch | Volume efficiency |
| Fraud detection | Webhooks | Immediate response needed |
| Tax filing | Batch (Report Runs) | Accuracy critical |
| Customer notifications | Webhooks | Timely communication |

### Hybrid Architecture

```typescript
// Best practice: use webhooks for real-time + nightly batch for consistency

// 1. Webhooks for real-time sync
app.post('/webhooks/stripe', async (req, res) => {
  // Real-time event processing
  await processWebhookEvent(event);
  res.json({ received: true });
});

// 2. Nightly batch job for consistency verification
async function nightlyReconciliation(): Promise<void> {
  const yesterday = new Date();
  yesterday.setDate(yesterday.getDate() - 1);
  yesterday.setHours(0, 0, 0, 0);

  const today = new Date();
  today.setHours(0, 0, 0, 0);

  // Re-fetch all charges from yesterday via API
  const apiCharges: Stripe.Charge[] = [];
  for await (const charge of stripe.charges.list({
    created: {
      gte: Math.floor(yesterday.getTime() / 1000),
      lt: Math.floor(today.getTime() / 1000),
    },
    limit: 100,
  })) {
    apiCharges.push(charge);
  }

  // Compare with what we have in our database from webhooks
  const dbCharges = await db.query(
    'SELECT id FROM charges WHERE created_at >= $1 AND created_at < $2',
    [yesterday, today],
  );

  const dbChargeIds = new Set(dbCharges.rows.map((r: any) => r.id));
  const missingCharges = apiCharges.filter(c => !dbChargeIds.has(c.id));

  if (missingCharges.length > 0) {
    console.warn(`Found ${missingCharges.length} charges missing from webhook sync`);
    for (const charge of missingCharges) {
      await upsertCharge(charge);
    }
  }
}
```

---

## Data Architecture Patterns

### Medallion Architecture (Bronze / Silver / Gold)

```
Bronze Layer (Raw):
  - Raw Stripe webhook events
  - Raw API responses
  - Unmodified Data Pipeline exports

Silver Layer (Cleaned):
  - Deduplicated records
  - Standardized timestamps and currencies
  - Resolved foreign keys
  - Enriched with metadata

Gold Layer (Business):
  - MRR calculations
  - Customer lifetime value
  - Revenue by product
  - Churn metrics
  - Cohort analysis
```

### Database Schema for Stripe Mirror

```sql
-- Core tables for mirroring Stripe data

CREATE TABLE stripe_customers (
  id TEXT PRIMARY KEY,
  email TEXT,
  name TEXT,
  currency TEXT,
  tax_exempt TEXT DEFAULT 'none',
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

CREATE TABLE stripe_subscriptions (
  id TEXT PRIMARY KEY,
  customer_id TEXT REFERENCES stripe_customers(id),
  status TEXT NOT NULL,
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  canceled_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  trial_start TIMESTAMPTZ,
  trial_end TIMESTAMPTZ,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stripe_charges (
  id TEXT PRIMARY KEY,
  customer_id TEXT REFERENCES stripe_customers(id),
  invoice_id TEXT,
  payment_intent_id TEXT,
  amount INTEGER NOT NULL,
  amount_refunded INTEGER DEFAULT 0,
  currency TEXT NOT NULL,
  status TEXT NOT NULL,
  failure_code TEXT,
  failure_message TEXT,
  refunded BOOLEAN DEFAULT FALSE,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stripe_invoices (
  id TEXT PRIMARY KEY,
  customer_id TEXT REFERENCES stripe_customers(id),
  subscription_id TEXT REFERENCES stripe_subscriptions(id),
  status TEXT,
  amount_due INTEGER,
  amount_paid INTEGER,
  amount_remaining INTEGER,
  total INTEGER,
  tax INTEGER,
  currency TEXT,
  period_start TIMESTAMPTZ,
  period_end TIMESTAMPTZ,
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stripe_balance_transactions (
  id TEXT PRIMARY KEY,
  source_id TEXT,
  amount INTEGER NOT NULL,
  fee INTEGER NOT NULL,
  net INTEGER NOT NULL,
  currency TEXT NOT NULL,
  type TEXT NOT NULL,
  reporting_category TEXT,
  description TEXT,
  created_at TIMESTAMPTZ NOT NULL
);

-- Indexes for common query patterns
CREATE INDEX idx_charges_customer ON stripe_charges(customer_id);
CREATE INDEX idx_charges_created ON stripe_charges(created_at);
CREATE INDEX idx_charges_status ON stripe_charges(status);
CREATE INDEX idx_subscriptions_customer ON stripe_subscriptions(customer_id);
CREATE INDEX idx_subscriptions_status ON stripe_subscriptions(status);
CREATE INDEX idx_invoices_subscription ON stripe_invoices(subscription_id);
CREATE INDEX idx_balance_txns_created ON stripe_balance_transactions(created_at);
CREATE INDEX idx_balance_txns_type ON stripe_balance_transactions(reporting_category);
```

---

## Common Pitfalls

### 1. Not Handling Webhook Event Ordering

**Problem**: Events can arrive out of order. A `charge.refunded` event might arrive before `charge.succeeded`.

**Fix**: Use `created` timestamps and implement upsert logic that handles any event order. Check the object's current state, not the event sequence.

```typescript
// Good: upsert based on current object state
async function handleChargeEvent(charge: Stripe.Charge): Promise<void> {
  await db.query(`
    INSERT INTO charges (id, amount, status, created_at)
    VALUES ($1, $2, $3, $4)
    ON CONFLICT (id) DO UPDATE SET
      status = EXCLUDED.status,
      amount_refunded = EXCLUDED.amount_refunded,
      updated_at = NOW()
  `, [charge.id, charge.amount, charge.status, new Date(charge.created * 1000)]);
}
```

### 2. Missing Events Due to Webhook Downtime

**Problem**: If your webhook endpoint is down, events are retried but may eventually be dropped after 72 hours.

**Fix**: Implement a nightly reconciliation job that fetches data directly from the API and fills in any gaps.

### 3. Not Implementing Idempotency

**Problem**: Processing the same webhook event multiple times (due to retries) causes duplicate records or incorrect totals.

**Fix**: Store processed event IDs and check before processing. Use database transactions for atomicity.

### 4. Hitting API Rate Limits During Backfills

**Problem**: Running a full data export hits Stripe's rate limit of 100 requests per second.

**Fix**: Add delays between requests, use `limit: 100` per page, and implement exponential backoff on 429 responses.

### 5. Not Verifying Webhook Signatures

**Problem**: Processing unverified webhooks allows attackers to send fake events to your endpoint.

**Fix**: Always verify the `stripe-signature` header using `stripe.webhooks.constructEvent()`. Never skip this step, even in development.

### 6. Storing Raw Amounts Without Currency Context

**Problem**: Storing `amount: 2900` without `currency: 'usd'` makes it impossible to know if this is $29.00 USD or 29.00 JPY (which uses zero-decimal amounts).

**Fix**: Always store and process the `currency` field alongside amounts. Be aware that some currencies (JPY, KRW) are zero-decimal.

```typescript
function formatAmount(amount: number, currency: string): number {
  const zeroDecimalCurrencies = ['jpy', 'krw', 'vnd', 'bif', 'clp', 'djf', 'gnf',
    'kmf', 'mga', 'pyg', 'rwf', 'ugx', 'vuv', 'xaf', 'xof', 'xpf'];

  if (zeroDecimalCurrencies.includes(currency.toLowerCase())) {
    return amount; // Already in the correct unit
  }
  return amount / 100;
}
```

### 7. Not Accounting for Pending Balance

**Problem**: Using only `balance.available` for reconciliation and ignoring `balance.pending`, leading to mismatches.

**Fix**: Always consider both `available` and `pending` amounts when reconciling the total Stripe balance.

### 8. Relying Solely on Webhooks Without Batch Verification

**Problem**: Assuming webhooks capture 100% of events. Network issues, bugs, and configuration changes can cause gaps.

**Fix**: Use a hybrid approach -- webhooks for real-time sync and nightly batch jobs for consistency verification. Never rely on a single data pipeline.
