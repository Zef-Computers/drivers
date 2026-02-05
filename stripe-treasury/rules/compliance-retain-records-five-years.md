---
title: Retain Transaction and KYC Records for 5 Years
impact: HIGH
impactDescription: Insufficient record retention violates regulatory requirements and can trigger enforcement action
tags: compliance, record-keeping, retention
---

## Retain Transaction and KYC Records for 5 Years

Platforms must maintain records for 5 years, including account opening documentation, transaction records, customer complaints, KYC documentation, communications, and fee disclosures. Configure your database retention policies before going live.

**Incorrect (no retention policy):**
```typescript
// Records deleted after 90 days -- violates 5-year requirement
await database.transactions.deleteMany({
  createdAt: { $lt: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000) },
});
```

**Correct (5-year retention with expiry tracking):**
```typescript
async function archiveTransaction(
  transaction: Stripe.Treasury.Transaction,
  connectedAccountId: string
): Promise<void> {
  const record = {
    stripeTransactionId: transaction.id,
    financialAccountId: transaction.financial_account,
    connectedAccountId,
    amount: transaction.amount,
    currency: transaction.currency,
    type: transaction.flow_type,
    status: transaction.status,
    createdAt: new Date(transaction.created * 1000),
    // 5-year retention policy
    retentionExpiresAt: new Date(
      (transaction.created + 5 * 365 * 24 * 60 * 60) * 1000
    ),
  };

  await database.transactionRecords.insert(record);
}
```

Reference: [Treasury record keeping](https://docs.stripe.com/treasury/compliance#record-keeping)
