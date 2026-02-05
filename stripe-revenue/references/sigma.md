# Stripe Sigma

Comprehensive guide to custom SQL analytics on Stripe data using Sigma.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Data Schema Overview](#data-schema-overview)
- [Core Tables](#core-tables)
- [Writing Queries](#writing-queries)
- [Common Query Patterns](#common-query-patterns)
  - [Monthly Recurring Revenue (MRR)](#monthly-recurring-revenue-mrr)
  - [Churn Analysis](#churn-analysis)
  - [Cohort Analysis](#cohort-analysis)
  - [Revenue by Product](#revenue-by-product)
  - [Customer Lifetime Value](#customer-lifetime-value)
  - [Payment Success Rates](#payment-success-rates)
  - [Refund Analysis](#refund-analysis)
  - [Dispute Tracking](#dispute-tracking)
- [Joining Tables](#joining-tables)
- [Scheduled Reports](#scheduled-reports)
- [Sigma API](#sigma-api)
- [Performance Optimization](#performance-optimization)
- [LLM Query Assistant](#llm-query-assistant)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Sigma provides an interactive SQL environment directly in the Stripe Dashboard for querying your transactional data. It uses standard ANSI SQL syntax and supports:

- Custom reports for charges, refunds, disputes, subscriptions, and more
- CSV export for integration with external tools
- Scheduled query execution (daily, weekly, monthly)
- Saved and shared queries across your team
- A built-in LLM assistant for natural language to SQL conversion
- Cross-organization data querying

---

## Getting Started

1. Navigate to **Dashboard -> Sigma** (requires Sigma subscription)
2. Use the **Query Editor** to write SQL
3. Browse the **Schema Navigator** on the left panel to explore tables
4. Use **Templates** for common query patterns

```sql
-- Your first Sigma query: total charges by month
SELECT
  date_format(created, '%Y-%m') AS month,
  count(*) AS charge_count,
  sum(amount) / 100.0 AS total_revenue
FROM charges
WHERE status = 'succeeded'
GROUP BY 1
ORDER BY 1 DESC
LIMIT 12;
```

---

## Data Schema Overview

Sigma provides access to the following table groups:

| Table Group | Key Tables | Description |
|------------|------------|-------------|
| **Payments** | `charges`, `payment_intents`, `refunds` | Payment lifecycle data |
| **Billing** | `subscriptions`, `invoices`, `invoice_line_items`, `plans`, `prices` | Recurring billing |
| **Customers** | `customers`, `cards`, `payment_methods` | Customer profiles |
| **Balance** | `balance_transactions`, `payouts` | Money movement |
| **Products** | `products`, `prices`, `coupons` | Catalog data |
| **Disputes** | `disputes` | Chargeback data |
| **Connect** | `transfers`, `accounts` | Platform/marketplace data |
| **Tax** | `tax_transactions` | Tax collection data |

---

## Core Tables

### charges

| Column | Type | Description |
|--------|------|-------------|
| `id` | string | Charge ID (ch_xxx) |
| `amount` | integer | Amount in smallest currency unit |
| `currency` | string | Three-letter ISO code |
| `status` | string | succeeded, pending, failed |
| `created` | timestamp | Creation time |
| `customer_id` | string | Associated customer |
| `invoice_id` | string | Associated invoice (if any) |
| `payment_intent_id` | string | Associated PaymentIntent |
| `refunded` | boolean | Whether fully refunded |
| `amount_refunded` | integer | Amount refunded |
| `metadata` | map | Custom key-value pairs |
| `description` | string | Charge description |

### subscriptions

| Column | Type | Description |
|--------|------|-------------|
| `id` | string | Subscription ID (sub_xxx) |
| `customer_id` | string | Customer ID |
| `status` | string | active, past_due, canceled, etc. |
| `created` | timestamp | Creation time |
| `current_period_start` | timestamp | Current billing period start |
| `current_period_end` | timestamp | Current billing period end |
| `cancel_at_period_end` | boolean | Scheduled for cancellation |
| `canceled_at` | timestamp | When canceled (null if active) |
| `ended_at` | timestamp | When subscription ended |
| `trial_start` | timestamp | Trial start (null if no trial) |
| `trial_end` | timestamp | Trial end |
| `metadata` | map | Custom key-value pairs |

### balance_transactions

| Column | Type | Description |
|--------|------|-------------|
| `id` | string | Balance transaction ID |
| `amount` | integer | Net amount |
| `fee` | integer | Stripe fees |
| `net` | integer | Amount after fees |
| `currency` | string | Currency code |
| `type` | string | charge, refund, payout, etc. |
| `reporting_category` | string | Financial reporting category |
| `created` | timestamp | Creation time |
| `source_id` | string | Source object ID |
| `description` | string | Description |

### invoices

| Column | Type | Description |
|--------|------|-------------|
| `id` | string | Invoice ID (in_xxx) |
| `customer_id` | string | Customer ID |
| `subscription_id` | string | Subscription ID (if recurring) |
| `status` | string | draft, open, paid, void, uncollectible |
| `amount_due` | integer | Amount to collect |
| `amount_paid` | integer | Amount collected |
| `total` | integer | Total after discounts and tax |
| `tax` | integer | Tax amount |
| `created` | timestamp | Creation time |
| `period_start` | timestamp | Billing period start |
| `period_end` | timestamp | Billing period end |

---

## Writing Queries

### SQL Syntax

Sigma supports standard ANSI SQL including:
- `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, `HAVING`, `LIMIT`
- `JOIN` (INNER, LEFT, RIGHT, FULL)
- Subqueries and CTEs (`WITH` clauses)
- Aggregate functions: `count()`, `sum()`, `avg()`, `min()`, `max()`
- Window functions: `row_number()`, `rank()`, `lag()`, `lead()`, `sum() OVER()`

### Date Functions

```sql
-- Format dates
SELECT date_format(created, '%Y-%m') AS month FROM charges;

-- Truncate to intervals
SELECT date_trunc('month', created) AS month FROM charges;
SELECT date_trunc('week', created) AS week FROM charges;

-- Date arithmetic
SELECT
  created,
  created + interval '30' day AS thirty_days_later,
  created - interval '1' hour AS one_hour_before
FROM charges;

-- Current time
SELECT
  current_date,
  current_timestamp,
  date_trunc('month', current_date) AS current_month_start;
```

### Working with Metadata

```sql
-- Access metadata fields
SELECT
  id,
  metadata['plan_type'] AS plan_type,
  metadata['source'] AS acquisition_source
FROM customers
WHERE metadata['plan_type'] = 'enterprise';
```

### Result Limits

The query editor displays a maximum of 1,000 rows. CSV downloads include all results.

---

## Common Query Patterns

### Monthly Recurring Revenue (MRR)

```sql
-- Current MRR from active subscriptions
WITH active_subs AS (
  SELECT
    s.id AS subscription_id,
    s.customer_id,
    p.id AS price_id,
    p.unit_amount,
    p.currency,
    p.recurring_interval,
    si.quantity
  FROM subscriptions s
  JOIN subscription_items si ON si.subscription_id = s.id
  JOIN prices p ON p.id = si.price_id
  WHERE s.status = 'active'
)
SELECT
  currency,
  sum(CASE
    WHEN recurring_interval = 'month' THEN unit_amount * quantity
    WHEN recurring_interval = 'year' THEN (unit_amount * quantity) / 12
    WHEN recurring_interval = 'week' THEN (unit_amount * quantity) * 4.33
    ELSE 0
  END) / 100.0 AS mrr
FROM active_subs
GROUP BY currency;
```

```sql
-- MRR trend over time (month by month)
SELECT
  date_format(i.period_start, '%Y-%m') AS month,
  sum(i.amount_paid) / 100.0 AS mrr
FROM invoices i
WHERE i.status = 'paid'
  AND i.subscription_id IS NOT NULL
GROUP BY 1
ORDER BY 1;
```

### Churn Analysis

```sql
-- Monthly subscription churn rate
WITH monthly_counts AS (
  SELECT
    date_format(date_trunc('month', s.created), '%Y-%m') AS cohort_month,
    count(DISTINCT s.id) AS total_subscriptions
  FROM subscriptions s
  GROUP BY 1
),
monthly_cancellations AS (
  SELECT
    date_format(date_trunc('month', s.canceled_at), '%Y-%m') AS cancel_month,
    count(DISTINCT s.id) AS canceled_subscriptions
  FROM subscriptions s
  WHERE s.canceled_at IS NOT NULL
  GROUP BY 1
),
active_start AS (
  SELECT
    date_format(date_trunc('month', current_date - interval '1' month), '%Y-%m') AS month,
    count(DISTINCT id) AS active_at_start
  FROM subscriptions
  WHERE status IN ('active', 'past_due')
    OR (canceled_at >= date_trunc('month', current_date))
  GROUP BY 1
)
SELECT
  mc.cancel_month AS month,
  mc.canceled_subscriptions,
  ast.active_at_start,
  round(mc.canceled_subscriptions * 100.0 / ast.active_at_start, 2) AS churn_rate_pct
FROM monthly_cancellations mc
LEFT JOIN active_start ast ON ast.month = mc.cancel_month
ORDER BY mc.cancel_month DESC
LIMIT 12;
```

```sql
-- Cancellation reasons (if using cancellation_details)
SELECT
  metadata['cancellation_reason'] AS reason,
  count(*) AS count,
  round(count(*) * 100.0 / sum(count(*)) OVER(), 1) AS pct
FROM subscriptions
WHERE canceled_at IS NOT NULL
  AND canceled_at >= current_date - interval '90' day
GROUP BY 1
ORDER BY 2 DESC;
```

### Cohort Analysis

```sql
-- Revenue retention cohort analysis
WITH customer_cohorts AS (
  SELECT
    c.id AS customer_id,
    date_format(date_trunc('month', c.created), '%Y-%m') AS cohort_month
  FROM customers c
),
monthly_revenue AS (
  SELECT
    ch.customer_id,
    date_format(date_trunc('month', ch.created), '%Y-%m') AS revenue_month,
    sum(ch.amount) / 100.0 AS revenue
  FROM charges ch
  WHERE ch.status = 'succeeded'
  GROUP BY 1, 2
)
SELECT
  cc.cohort_month,
  mr.revenue_month,
  -- Months since cohort start
  (YEAR(date(mr.revenue_month || '-01')) - YEAR(date(cc.cohort_month || '-01'))) * 12
    + MONTH(date(mr.revenue_month || '-01')) - MONTH(date(cc.cohort_month || '-01'))
    AS months_since_signup,
  count(DISTINCT cc.customer_id) AS active_customers,
  sum(mr.revenue) AS cohort_revenue
FROM customer_cohorts cc
JOIN monthly_revenue mr ON mr.customer_id = cc.customer_id
GROUP BY 1, 2
ORDER BY 1, 2;
```

### Revenue by Product

```sql
-- Revenue breakdown by product
SELECT
  p.name AS product_name,
  p.id AS product_id,
  count(DISTINCT ch.id) AS charge_count,
  count(DISTINCT ch.customer_id) AS unique_customers,
  sum(ch.amount) / 100.0 AS gross_revenue,
  sum(ch.amount_refunded) / 100.0 AS refunded,
  (sum(ch.amount) - sum(ch.amount_refunded)) / 100.0 AS net_revenue
FROM charges ch
JOIN invoice_line_items ili ON ili.invoice_id = ch.invoice_id
JOIN prices pr ON pr.id = ili.price_id
JOIN products p ON p.id = pr.product_id
WHERE ch.status = 'succeeded'
  AND ch.created >= date_trunc('month', current_date - interval '12' month)
GROUP BY 1, 2
ORDER BY net_revenue DESC;
```

```sql
-- Revenue by product, by month
SELECT
  date_format(ch.created, '%Y-%m') AS month,
  p.name AS product_name,
  sum(ch.amount) / 100.0 AS revenue
FROM charges ch
JOIN invoice_line_items ili ON ili.invoice_id = ch.invoice_id
JOIN prices pr ON pr.id = ili.price_id
JOIN products p ON p.id = pr.product_id
WHERE ch.status = 'succeeded'
GROUP BY 1, 2
ORDER BY 1 DESC, 3 DESC;
```

### Customer Lifetime Value

```sql
-- Average customer lifetime value
WITH customer_revenue AS (
  SELECT
    customer_id,
    min(created) AS first_charge,
    max(created) AS last_charge,
    count(*) AS total_charges,
    sum(amount) / 100.0 AS total_revenue,
    sum(amount_refunded) / 100.0 AS total_refunded
  FROM charges
  WHERE status = 'succeeded'
  GROUP BY customer_id
)
SELECT
  count(*) AS total_customers,
  round(avg(total_revenue - total_refunded), 2) AS avg_ltv,
  round(avg(total_charges), 1) AS avg_charges,
  round(avg(
    (YEAR(last_charge) - YEAR(first_charge)) * 12
    + MONTH(last_charge) - MONTH(first_charge)
  ), 1) AS avg_lifetime_months,
  round(percentile_approx(total_revenue - total_refunded, 0.5), 2) AS median_ltv,
  round(percentile_approx(total_revenue - total_refunded, 0.9), 2) AS p90_ltv
FROM customer_revenue;
```

```sql
-- LTV by acquisition cohort
WITH customer_cohorts AS (
  SELECT
    id AS customer_id,
    date_format(date_trunc('quarter', created), '%Y-Q') AS cohort_quarter
  FROM customers
),
customer_revenue AS (
  SELECT
    customer_id,
    sum(amount - amount_refunded) / 100.0 AS net_revenue
  FROM charges
  WHERE status = 'succeeded'
  GROUP BY customer_id
)
SELECT
  cc.cohort_quarter,
  count(DISTINCT cc.customer_id) AS customers,
  round(avg(COALESCE(cr.net_revenue, 0)), 2) AS avg_ltv,
  round(sum(COALESCE(cr.net_revenue, 0)), 2) AS total_ltv
FROM customer_cohorts cc
LEFT JOIN customer_revenue cr ON cr.customer_id = cc.customer_id
GROUP BY 1
ORDER BY 1;
```

### Payment Success Rates

```sql
-- Payment success rate by month
SELECT
  date_format(created, '%Y-%m') AS month,
  count(*) AS total_attempts,
  sum(CASE WHEN status = 'succeeded' THEN 1 ELSE 0 END) AS succeeded,
  sum(CASE WHEN status = 'failed' THEN 1 ELSE 0 END) AS failed,
  round(
    sum(CASE WHEN status = 'succeeded' THEN 1 ELSE 0 END) * 100.0 / count(*),
    2
  ) AS success_rate_pct
FROM charges
GROUP BY 1
ORDER BY 1 DESC
LIMIT 12;
```

```sql
-- Failure reasons breakdown
SELECT
  failure_code,
  failure_message,
  count(*) AS count,
  sum(amount) / 100.0 AS total_amount_lost
FROM charges
WHERE status = 'failed'
  AND created >= current_date - interval '30' day
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 20;
```

### Refund Analysis

```sql
-- Refund rate and volume by month
SELECT
  date_format(r.created, '%Y-%m') AS month,
  count(*) AS refund_count,
  sum(r.amount) / 100.0 AS refund_volume,
  round(
    sum(r.amount) * 100.0 /
    (SELECT sum(amount) FROM charges ch
     WHERE ch.status = 'succeeded'
       AND date_format(ch.created, '%Y-%m') = date_format(r.created, '%Y-%m')),
    2
  ) AS refund_rate_pct
FROM refunds r
WHERE r.status = 'succeeded'
GROUP BY 1
ORDER BY 1 DESC
LIMIT 12;
```

### Dispute Tracking

```sql
-- Dispute volume and win rate
SELECT
  date_format(d.created, '%Y-%m') AS month,
  count(*) AS total_disputes,
  sum(CASE WHEN d.status = 'won' THEN 1 ELSE 0 END) AS won,
  sum(CASE WHEN d.status = 'lost' THEN 1 ELSE 0 END) AS lost,
  sum(CASE WHEN d.status IN ('needs_response', 'under_review') THEN 1 ELSE 0 END) AS pending,
  sum(d.amount) / 100.0 AS total_disputed_amount,
  round(
    sum(CASE WHEN d.status = 'won' THEN 1 ELSE 0 END) * 100.0 /
    NULLIF(sum(CASE WHEN d.status IN ('won', 'lost') THEN 1 ELSE 0 END), 0),
    1
  ) AS win_rate_pct
FROM disputes d
GROUP BY 1
ORDER BY 1 DESC
LIMIT 12;
```

---

## Joining Tables

### Common Join Patterns

```sql
-- Charges -> Customers
SELECT c.id, c.amount, cust.email, cust.name
FROM charges c
JOIN customers cust ON cust.id = c.customer_id;

-- Charges -> Invoices -> Subscriptions
SELECT
  c.id AS charge_id,
  i.id AS invoice_id,
  s.id AS subscription_id,
  s.status AS sub_status
FROM charges c
JOIN invoices i ON i.id = c.invoice_id
JOIN subscriptions s ON s.id = i.subscription_id;

-- Balance Transactions -> Refunds
SELECT
  bt.id AS bt_id,
  bt.amount AS bt_amount,
  r.id AS refund_id,
  r.charge_id
FROM balance_transactions bt
JOIN refunds r ON r.id = bt.source_id
WHERE bt.type = 'refund';

-- Charges -> Products (through invoice line items)
SELECT
  c.id AS charge_id,
  p.name AS product_name,
  pr.unit_amount AS price_amount
FROM charges c
JOIN invoice_line_items ili ON ili.invoice_id = c.invoice_id
JOIN prices pr ON pr.id = ili.price_id
JOIN products p ON p.id = pr.product_id;
```

### Join Reference Table

| From Table | To Table | Join Key |
|-----------|----------|----------|
| `charges` | `customers` | `charges.customer_id = customers.id` |
| `charges` | `invoices` | `charges.invoice_id = invoices.id` |
| `charges` | `payment_intents` | `charges.payment_intent_id = payment_intents.id` |
| `invoices` | `subscriptions` | `invoices.subscription_id = subscriptions.id` |
| `invoice_line_items` | `invoices` | `invoice_line_items.invoice_id = invoices.id` |
| `invoice_line_items` | `prices` | `invoice_line_items.price_id = prices.id` |
| `prices` | `products` | `prices.product_id = products.id` |
| `balance_transactions` | `charges` | `balance_transactions.source_id = charges.id` |
| `balance_transactions` | `refunds` | `balance_transactions.source_id = refunds.id` |
| `balance_transactions` | `payouts` | `balance_transactions.source_id = payouts.id` |
| `refunds` | `charges` | `refunds.charge_id = charges.id` |
| `disputes` | `charges` | `disputes.charge_id = charges.id` |
| `subscription_items` | `subscriptions` | `subscription_items.subscription_id = subscriptions.id` |
| `subscription_items` | `prices` | `subscription_items.price_id = prices.id` |

---

## Scheduled Reports

### Creating Scheduled Queries

1. Write and test your query in the Sigma editor
2. Click **Schedule** in the toolbar
3. Configure:
   - **Frequency**: Daily, weekly, or monthly
   - **Day/time**: When to run
   - **Recipients**: Email addresses to receive the CSV
   - **Format**: CSV attachment

### Programmatic Scheduling via API

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Create a scheduled query run
const scheduledQuery = await stripe.sigma.scheduledQueryRuns.list({
  limit: 10,
});

// List existing scheduled queries
for (const query of scheduledQuery.data) {
  console.log({
    id: query.id,
    title: query.title,
    sql: query.sql,
    status: query.status,
    created: query.created,
    result_available_until: query.result_available_until,
  });
}
```

### Downloading Scheduled Query Results

```typescript
// Retrieve a specific scheduled query run
const queryRun = await stripe.sigma.scheduledQueryRuns.retrieve('sqr_xxx');

if (queryRun.status === 'completed') {
  // The file object contains the CSV download URL
  const fileId = queryRun.file?.id;
  if (fileId) {
    const file = await stripe.files.retrieve(fileId);
    console.log('Download URL:', file.url);

    // Download the file
    const response = await fetch(file.url!, {
      headers: {
        Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}`,
      },
    });
    const csv = await response.text();
    console.log('CSV data:', csv);
  }
}
```

---

## Sigma API

### Running Queries Programmatically

While Sigma's primary interface is the Dashboard, you can interact with scheduled queries through the API:

```typescript
// List all scheduled query runs
const runs = await stripe.sigma.scheduledQueryRuns.list({
  limit: 20,
});

for (const run of runs.data) {
  console.log({
    id: run.id,
    title: run.title,
    status: run.status,  // 'completed', 'canceled', 'failed', 'timed_out'
    data_load_time: run.data_load_time,  // When data was last loaded
    error: run.error,
  });
}
```

### Data Freshness

- Sigma data is typically refreshed daily
- `data_load_time` on query runs indicates when the underlying data was last updated
- Near-real-time data is not available -- for that, use webhooks or the API directly

---

## Performance Optimization

### Use Time Filters

Always filter by date to avoid scanning the entire dataset:

```sql
-- Good: scoped to recent data
SELECT count(*), sum(amount) / 100.0
FROM charges
WHERE created >= current_date - interval '30' day
  AND status = 'succeeded';

-- Bad: scans all historical data
SELECT count(*), sum(amount) / 100.0
FROM charges
WHERE status = 'succeeded';
```

### Limit Result Sets

```sql
-- Use LIMIT for exploratory queries
SELECT * FROM charges ORDER BY created DESC LIMIT 100;

-- Use aggregations instead of returning raw rows
SELECT date_format(created, '%Y-%m'), count(*)
FROM charges
GROUP BY 1;
```

### Avoid SELECT *

```sql
-- Bad: retrieves all columns
SELECT * FROM charges WHERE status = 'succeeded';

-- Good: only the columns you need
SELECT id, amount, currency, created, customer_id
FROM charges
WHERE status = 'succeeded';
```

### Use CTEs for Complex Queries

```sql
-- Structure complex logic with CTEs
WITH monthly_charges AS (
  SELECT
    date_trunc('month', created) AS month,
    customer_id,
    sum(amount) AS total_amount
  FROM charges
  WHERE status = 'succeeded'
    AND created >= current_date - interval '12' month
  GROUP BY 1, 2
),
customer_segments AS (
  SELECT
    customer_id,
    avg(total_amount) AS avg_monthly_spend,
    CASE
      WHEN avg(total_amount) > 100000 THEN 'enterprise'
      WHEN avg(total_amount) > 10000 THEN 'mid-market'
      ELSE 'smb'
    END AS segment
  FROM monthly_charges
  GROUP BY 1
)
SELECT
  segment,
  count(*) AS customer_count,
  sum(avg_monthly_spend) / 100.0 AS total_monthly_revenue
FROM customer_segments
GROUP BY 1
ORDER BY 3 DESC;
```

### Minimize Joins

Join only the tables you need. Each additional join increases query time.

---

## LLM Query Assistant

Sigma includes a built-in LLM assistant that converts natural language to SQL:

### Generate Mode

Type a plain English description and the assistant generates SQL:

```
Prompt: "Show me monthly recurring revenue for the last 12 months"
-> Generates appropriate SQL with correct table joins and date logic
```

### Edit Mode

Provide an existing query and ask for modifications:

```
Prompt: "Add a breakdown by product to this query"
-> Modifies the SQL to include product joins and grouping
```

### Best Practices for the Assistant

- Be specific about time ranges ("last 12 months", "Q1 2025")
- Mention "connected accounts" explicitly if querying platform data
- Use the chat history to refine results iteratively
- Always review generated SQL before running -- the assistant may not know your custom metadata schema

---

## Common Pitfalls

### 1. Forgetting Currency Units

**Problem**: Amounts in Stripe are in the smallest currency unit (cents for USD). Displaying raw amounts looks wrong.

**Fix**: Always divide by 100 (or the appropriate factor for the currency):

```sql
-- Wrong: shows 2900 instead of $29.00
SELECT amount FROM charges;

-- Correct
SELECT amount / 100.0 AS amount_dollars FROM charges;
```

### 2. Not Filtering by Charge Status

**Problem**: Including failed or pending charges in revenue calculations inflates numbers.

**Fix**: Always filter `WHERE status = 'succeeded'` for revenue queries.

### 3. Double-Counting with Joins

**Problem**: Joining charges to invoice_line_items creates duplicate rows when an invoice has multiple line items.

**Fix**: Use `DISTINCT` or aggregate properly:

```sql
-- Wrong: double-counts charge amount for each line item
SELECT sum(c.amount) FROM charges c
JOIN invoice_line_items ili ON ili.invoice_id = c.invoice_id;

-- Correct: use the line item amounts instead
SELECT sum(ili.amount) FROM invoice_line_items ili
JOIN charges c ON c.invoice_id = ili.invoice_id
WHERE c.status = 'succeeded';
```

### 4. Ignoring Refunds in Revenue Calculations

**Problem**: Counting gross charges without subtracting refunds overstates revenue.

**Fix**: Always account for refunds:

```sql
SELECT
  sum(amount - amount_refunded) / 100.0 AS net_revenue
FROM charges
WHERE status = 'succeeded';
```

### 5. Assuming Real-Time Data

**Problem**: Making time-sensitive decisions based on Sigma data that may be hours old.

**Fix**: Check `data_load_time` and understand that Sigma data has a delay. For real-time data, use the Stripe API or webhooks.

### 6. Query Timeout on Large Datasets

**Problem**: Queries scanning years of data time out or run slowly.

**Fix**: Always add time filters, reduce column selection, and use aggregations instead of returning raw rows.

### 7. Not Using the Schema Navigator

**Problem**: Guessing column names leads to errors and wasted time.

**Fix**: Use the Schema Navigator panel in the Sigma editor to browse available tables and columns before writing queries.

### 8. Mixing Currencies Without Conversion

**Problem**: Summing amounts across different currencies produces meaningless totals.

**Fix**: Always group by currency or convert to a single reporting currency:

```sql
-- Group by currency
SELECT currency, sum(amount) / 100.0 AS total
FROM charges
WHERE status = 'succeeded'
GROUP BY currency;

-- Or filter to single currency
SELECT sum(amount) / 100.0 AS total_usd
FROM charges
WHERE status = 'succeeded' AND currency = 'usd';
```
