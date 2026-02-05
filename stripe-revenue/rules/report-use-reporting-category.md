---
title: Use reporting_category Instead of type for Financial Grouping
impact: MEDIUM
impactDescription: The raw type field has inconsistent groupings that produce incorrect financial summaries
tags: reporting, balance-transactions, categorization, accounting
---

## Use reporting_category Instead of type for Financial Grouping

The `reporting_category` field on Balance Transactions provides standardized financial categorization (charge, refund, dispute, payout). The raw `type` field has inconsistent groupings -- card charges and alternative payment method charges have different type values but the same reporting category. Always group by `reporting_category` for financial reports.

**Incorrect:**
```typescript
// Using raw 'type' field -- different types for the same financial category
const transactions = await stripe.balanceTransactions.list({ limit: 100 });
const summary: Record<string, number> = {};
for (const bt of transactions.data) {
  // 'charge', 'payment', 'payment_refund', 'refund' are separate types
  // but 'charge' and 'payment' are both payments received
  summary[bt.type] = (summary[bt.type] || 0) + bt.amount;
}
```

**Correct:**
```typescript
const transactions = await stripe.balanceTransactions.list({ limit: 100 });
const summary: Record<string, { count: number; amount: number }> = {};
for (const bt of transactions.data) {
  const cat = bt.reporting_category;
  if (!summary[cat]) summary[cat] = { count: 0, amount: 0 };
  summary[cat].count++;
  summary[cat].amount += bt.amount;
}
// 'charge' = all payments, 'refund' = all refunds, 'dispute' = all disputes
```

Reference: [Reporting categories](https://docs.stripe.com/reports/reporting-categories)
