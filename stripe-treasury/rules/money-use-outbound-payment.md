---
title: Use OutboundPayment for External, OutboundTransfer for Self-Transfers
impact: HIGH
impactDescription: Using the wrong object type causes compliance issues and missing metadata for regulatory reporting
tags: money-movement, outbound-payment, outbound-transfer
---

## Use OutboundPayment for External, OutboundTransfer for Self-Transfers

`OutboundPayment` sends funds to a third party (vendor, customer) and supports attaching a `customer` and `description` for compliance. `OutboundTransfer` moves funds to an account owned by the same entity. Using the wrong one creates compliance tracking issues.

**Incorrect (using OutboundTransfer to pay a vendor):**
```typescript
// Wrong: OutboundTransfer is for self-transfers, not vendor payments
const transfer = await stripe.treasury.outboundTransfers.create(
  {
    financial_account: 'fa_xxx',
    amount: 50000,
    currency: 'usd',
    destination_payment_method: 'pm_xxx', // vendor's bank account
  },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (use OutboundPayment for third-party payments):**
```typescript
const payment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 50000,
    currency: 'usd',
    destination_payment_method: 'pm_xxx',
    description: 'Invoice #1234 payment',
    statement_descriptor: 'ACME PAY',
    end_user_details: {
      present: true,
      ip_address: '192.168.1.1',
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [OutboundPayment vs OutboundTransfer](https://docs.stripe.com/treasury/money-movement/financial-accounts/out-of/outbound-payments)
