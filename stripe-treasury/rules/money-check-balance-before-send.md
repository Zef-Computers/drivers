---
title: Verify Sufficient Cash Balance Before Outbound Operations
impact: HIGH
impactDescription: Outbound operations fail immediately if cash balance is insufficient, leaving users confused
tags: money-movement, balance, validation
---

## Verify Sufficient Cash Balance Before Outbound Operations

Only the `cash` balance is available for spending. The `inbound_pending` balance represents funds in transit and cannot be used. Always check `balance.cash.usd` before creating outbound payments or transfers.

**Incorrect (check total balance or skip check):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx', {}, { stripeAccount: 'acct_xxx' }
);

// Wrong: inbound_pending funds are not available for spending
const totalBalance = fa.balance.cash.usd + fa.balance.inbound_pending.usd;

await stripe.treasury.outboundPayments.create(
  { financial_account: 'fa_xxx', amount: totalBalance, currency: 'usd', destination_payment_method: 'pm_xxx' },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (check only cash balance):**
```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx', {}, { stripeAccount: 'acct_xxx' }
);

const requestedAmount = 50000;

if (fa.balance.cash.usd >= requestedAmount) {
  await stripe.treasury.outboundPayments.create(
    { financial_account: 'fa_xxx', amount: requestedAmount, currency: 'usd', destination_payment_method: 'pm_xxx' },
    { stripeAccount: 'acct_xxx' }
  );
} else {
  throw new Error(`Insufficient cash balance: ${fa.balance.cash.usd} < ${requestedAmount}`);
}
```

Reference: [Balance types](https://docs.stripe.com/treasury/financial-accounts#balance)
