---
title: Reconcile Payouts Against Component Transactions
impact: HIGH
impactDescription: Unreconciled payouts cause bank statement mismatches that compound over time
tags: reporting, payouts, reconciliation, accounting
---

## Reconcile Payouts Against Component Transactions

Each payout to your bank account contains multiple Stripe transactions (charges, refunds, fees, disputes). Use the payout reconciliation report or the Balance Transactions API filtered by payout ID to match each payout to its components. Run this weekly -- discrepancies compound and become harder to investigate over time.

**Incorrect:**
```typescript
// Just checking the payout amount matches the bank deposit
const payout = await stripe.payouts.retrieve('po_xxx');
console.log('Payout amount:', payout.amount);
// No breakdown of what is inside the payout
// Cannot explain differences to accounting
```

**Correct:**
```typescript
// Break down the payout into component transactions
const payout = await stripe.payouts.retrieve('po_xxx');
let calculatedTotal = 0;

for await (const bt of stripe.balanceTransactions.list({
  payout: payout.id,
  limit: 100,
})) {
  calculatedTotal += bt.net;
  console.log(`${bt.reporting_category}: ${bt.net / 100}`);
}

const isBalanced = payout.amount === calculatedTotal;
if (!isBalanced) {
  console.warn(
    `Discrepancy: payout=${payout.amount}, calculated=${calculatedTotal}`
  );
}
```

Reference: [Payout reconciliation](https://docs.stripe.com/reports/payout-reconciliation)
