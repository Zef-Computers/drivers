---
title: Implement Daily Balance Reconciliation
impact: MEDIUM
impactDescription: Without reconciliation, accounting discrepancies accumulate silently and become difficult to trace after weeks or months
tags: balance, reconciliation, accounting, reporting
---

## Implement Daily Balance Reconciliation

Reconcile your Stripe balance transactions daily by fetching all transactions for the period, summing by type, and comparing against your internal records. Use the `net` field (not `amount`) for revenue calculations since it accounts for fees. Always paginate, as the API returns a maximum of 100 transactions per call.

**Incorrect (manual spot-check reconciliation):**
```typescript
// Occasional manual checks in the Dashboard
// No automated reconciliation
// Discrepancies found weeks later are nearly impossible to trace
const balance = await stripe.balance.retrieve();
console.log('Current balance:', balance.available);
// This tells you nothing about whether yesterday's transactions match your records
```

**Correct (automated daily reconciliation with pagination):**
```typescript
async function reconcileDay(date: string) {
  const startOfDay = Math.floor(new Date(`${date}T00:00:00Z`).getTime() / 1000);
  const endOfDay = Math.floor(new Date(`${date}T23:59:59Z`).getTime() / 1000);

  let allTransactions: Stripe.BalanceTransaction[] = [];
  let hasMore = true;
  let startingAfter: string | undefined;

  // Paginate to get ALL transactions (API max 100 per call)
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

  // Summarize by type using NET (amount minus fees)
  const summary: Record<string, { count: number; net: number }> = {};
  for (const txn of allTransactions) {
    if (!summary[txn.type]) summary[txn.type] = { count: 0, net: 0 };
    summary[txn.type].count++;
    summary[txn.type].net += txn.net;
  }

  // Compare against your internal records
  await compareWithInternalRecords(date, summary);
}
```

Reference: [Balance transactions](https://docs.stripe.com/reports/balance)
