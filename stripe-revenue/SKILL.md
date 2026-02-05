---
name: stripe-revenue
description: "Implement Stripe Revenue Recognition, Tax, and Reporting for financial compliance and analytics. Use when: (1) Setting up revenue recognition rules (ASC 606, IFRS 15), (2) Configuring Stripe Tax for automatic tax calculation, (3) Building financial reports and reconciliation, (4) Using Sigma for custom SQL analytics, (5) Managing tax registrations and rates, (6) Generating revenue waterfall reports, (7) Tracking deferred revenue, (8) Exporting financial data. Triggers on: revenue recognition, ASC 606, IFRS 15, deferred revenue, stripe tax, tax calculation, tax registration, sigma, SQL reporting, financial reports, revenue waterfall, reconciliation, data export."
---

# Stripe Revenue

Revenue recognition, tax automation, financial reporting, and data pipelines for compliance and analytics.

## Integration Decision Tree

```
What financial need are you addressing?
|
+-- Revenue recognition (ASC 606 / IFRS 15)?
|   -> references/revenue-recognition.md
|
+-- Automatic tax calculation on payments?
|   -> references/tax.md
|
+-- Custom analytics / SQL queries on Stripe data?
|   -> references/sigma.md
|
+-- Financial reports and reconciliation?
|   -> references/reporting.md
|
+-- Data export and pipeline?
    -> references/data-pipeline.md
```

## Rule Priority Table

| Priority | Rule | Impact | Section |
|----------|------|--------|---------|
| 1 | [tax-enable-automatic](rules/tax-enable-automatic.md) | HIGH | Tax |
| 2 | [tax-set-product-tax-codes](rules/tax-set-product-tax-codes.md) | HIGH | Tax |
| 3 | [tax-collect-address](rules/tax-collect-address.md) | HIGH | Tax |
| 4 | [tax-register-jurisdictions](rules/tax-register-jurisdictions.md) | HIGH | Tax |
| 5 | [tax-create-transactions-custom-flows](rules/tax-create-transactions-custom-flows.md) | HIGH | Tax |
| 6 | [rev-configure-before-going-live](rules/rev-configure-before-going-live.md) | HIGH | Revenue Recognition |
| 7 | [rev-use-service-periods](rules/rev-use-service-periods.md) | HIGH | Revenue Recognition |
| 8 | [rev-close-periods-promptly](rules/rev-close-periods-promptly.md) | MEDIUM | Revenue Recognition |
| 9 | [report-use-api-for-automation](rules/report-use-api-for-automation.md) | MEDIUM | Reporting |
| 10 | [report-reconcile-payouts](rules/report-reconcile-payouts.md) | HIGH | Reporting |
| 11 | [report-use-reporting-category](rules/report-use-reporting-category.md) | MEDIUM | Reporting |
| 12 | [sigma-filter-by-time](rules/sigma-filter-by-time.md) | MEDIUM | Sigma |
| 13 | [sigma-use-ctes](rules/sigma-use-ctes.md) | MEDIUM | Sigma |
| 14 | [sigma-account-for-refunds](rules/sigma-account-for-refunds.md) | HIGH | Sigma |
| 15 | [pipeline-process-webhooks-idempotently](rules/pipeline-process-webhooks-idempotently.md) | HIGH | Data Pipeline |
| 16 | [pipeline-verify-webhook-signatures](rules/pipeline-verify-webhook-signatures.md) | HIGH | Data Pipeline |
| 17 | [pipeline-run-nightly-reconciliation](rules/pipeline-run-nightly-reconciliation.md) | HIGH | Data Pipeline |

## Quick Start: Stripe Tax

```typescript
// Enable automatic tax on a Checkout Session
const session = await stripe.checkout.sessions.create({
  line_items: [{
    price_data: {
      currency: 'usd',
      product_data: { name: 'Pro Plan', tax_code: 'txcd_10103001' }, // SaaS
      unit_amount: 2900,
      recurring: { interval: 'month' },
    },
    quantity: 1,
  }],
  mode: 'subscription',
  automatic_tax: { enabled: true },
  customer_update: { address: 'auto' }, // collect address for tax
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Tax on Payment Intents
```typescript
const calculation = await stripe.tax.calculations.create({
  currency: 'usd',
  line_items: [{
    amount: 2900,
    reference: 'pro_plan',
    tax_code: 'txcd_10103001',
  }],
  customer_details: {
    address: { country: 'US', state: 'CA', postal_code: '94111' },
    address_source: 'billing',
  },
});
// Use calculation.tax_amount_exclusive to add tax to payment
```

## Quick Reference: Key Tax Codes

| Product Type | Tax Code | Description |
|-------------|----------|-------------|
| SaaS | `txcd_10103001` | Software as a service |
| Digital goods | `txcd_10401100` | Digital products |
| Physical goods | `txcd_99999999` | General tangible goods |
| Services | `txcd_20030000` | General services |
| E-books | `txcd_10202000` | Electronic publications |
| Nontaxable | `txcd_00000000` | Zero tax in all jurisdictions |

## Quick Reference: Revenue Recognition

Revenue Recognition automates accounting under ASC 606 / IFRS 15:
- **Revenue schedules** - when to recognize revenue over time
- **Revenue waterfall** - monthly recognition projections
- **Deferred revenue** - track unearned revenue
- **Journal entries** - export to accounting systems

Enable in Dashboard -> Settings -> Revenue Recognition.

## Quick Reference: Report Types

| Report Type ID | Description |
|---------------|-------------|
| `balance.summary.1` | Balance summary (like a bank statement) |
| `payout_reconciliation.itemized.5` | Detailed payout reconciliation |
| `revenue_recognition.deferred_revenue_summary.1` | Deferred revenue balances |
| `revenue_recognition.revenue_waterfall.1` | Revenue waterfall projections |
| `revenue_recognition.journal_entries.1` | Exportable journal entries |
| `tax.transactions.1` | Tax transaction details |

## Critical Webhooks

| Event | Action |
|-------|--------|
| `tax.settings.updated` | Verify tax config changes |
| `reporting.report_run.succeeded` | Download generated report |
| `reporting.report_run.failed` | Alert team of report failure |
| `customer.tax_id.updated` | Check tax ID verification status |

## References

- **references/revenue-recognition.md** - ASC 606, IFRS 15, schedules, waterfall, deferred revenue, journal entries
- **references/tax.md** - Tax calculation, registrations, tax codes, exemptions, reverse charge, Connect
- **references/sigma.md** - Custom SQL queries, MRR, churn, cohort analysis, scheduled reports
- **references/reporting.md** - Balance reports, payout reconciliation, Report Runs API, accounting integrations
- **references/data-pipeline.md** - Data Pipeline product, webhook sync, API pagination, reconciliation systems
