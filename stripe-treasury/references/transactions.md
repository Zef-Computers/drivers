# Transactions

Comprehensive reference for Treasury Transaction and TransactionEntry objects, flow types, reconciliation patterns, and balance reporting.

---

## Table of Contents

- [Overview](#overview)
- [Transaction Object](#transaction-object)
- [TransactionEntry Object](#transactionentry-object)
- [Flow Types](#flow-types)
- [Transaction Lifecycle](#transaction-lifecycle)
- [Querying Transactions](#querying-transactions)
- [Reconciliation Patterns](#reconciliation-patterns)
- [Balance Reporting](#balance-reporting)
- [Building a Transaction History UI](#building-a-transaction-history-ui)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Every money movement in a Treasury financial account is recorded as a `Transaction` object. Transactions serve as the ledger for the financial account, tracking all balance changes.

Each Transaction contains one or more `TransactionEntry` objects that represent individual balance impacts. Think of Transactions as journal entries and TransactionEntries as the line items within each entry.

**Key relationship:**
```
FinancialAccount
  └─ Transaction (represents a money movement event)
       ├─ TransactionEntry (cash balance change)
       ├─ TransactionEntry (inbound_pending change)
       └─ TransactionEntry (outbound_pending change)
```

---

## Transaction Object

### Key Fields

```typescript
interface TreasuryTransaction {
  id: string;                    // 'trxn_xxx'
  object: 'treasury.transaction';
  amount: number;                // Net amount in cents (positive=credit, negative=debit)
  currency: string;              // 'usd'
  description: string;           // Human-readable description
  financial_account: string;     // 'fa_xxx'
  flow: string | null;           // ID of the source object (e.g., 'obp_xxx')
  flow_type: FlowType;          // Type of money movement
  status: 'open' | 'posted' | 'void';
  status_transitions: {
    posted_at: number | null;
    void_at: number | null;
  };
  balance_impact: {
    cash: number;
    inbound_pending: number;
    outbound_pending: number;
  };
  entries: {
    data: TreasuryTransactionEntry[];
    has_more: boolean;
  };
  created: number;               // Unix timestamp
  livemode: boolean;
  metadata: Record<string, string>;
}
```

### Flow Types

```typescript
type FlowType =
  | 'inbound_transfer'      // Pull from external bank via ACH
  | 'outbound_payment'      // Send to third-party bank account
  | 'outbound_transfer'     // Send to own bank account
  | 'received_credit'       // Incoming push from external source
  | 'received_debit'        // External debit from account
  | 'credit_reversal'       // Return of received credit
  | 'debit_reversal'        // Return of received debit
  | 'issuing_authorization' // Card authorization hold
  | 'other';                // Other (e.g., Stripe fee)
```

---

## TransactionEntry Object

TransactionEntries are the individual line items within a Transaction. Each entry impacts exactly one balance type.

### Key Fields

```typescript
interface TreasuryTransactionEntry {
  id: string;                     // 'trxne_xxx'
  object: 'treasury.transaction_entry';
  transaction: string;            // Parent transaction ID
  financial_account: string;      // 'fa_xxx'
  flow: string | null;            // Source object ID
  flow_type: FlowType;
  type: TransactionEntryType;     // Specific entry type
  balance_impact: {
    cash: number;
    inbound_pending: number;
    outbound_pending: number;
  };
  currency: string;
  effective_at: number;           // When balance was actually impacted
  created: number;
  livemode: boolean;
}
```

### Entry Types

| Type | Flow Type | Balance Impact |
|------|-----------|---------------|
| `inbound_transfer` | `inbound_transfer` | +inbound_pending |
| `inbound_transfer_return` | `inbound_transfer` | -cash (returned after success) |
| `outbound_payment` | `outbound_payment` | -cash, +outbound_pending |
| `outbound_payment_cancellation` | `outbound_payment` | +cash, -outbound_pending |
| `outbound_payment_failure` | `outbound_payment` | +cash, -outbound_pending |
| `outbound_payment_posting` | `outbound_payment` | -outbound_pending |
| `outbound_payment_return` | `outbound_payment` | +cash |
| `outbound_transfer` | `outbound_transfer` | -cash, +outbound_pending |
| `outbound_transfer_cancellation` | `outbound_transfer` | +cash, -outbound_pending |
| `outbound_transfer_failure` | `outbound_transfer` | +cash, -outbound_pending |
| `outbound_transfer_posting` | `outbound_transfer` | -outbound_pending |
| `outbound_transfer_return` | `outbound_transfer` | +cash |
| `received_credit` | `received_credit` | +cash |
| `received_debit` | `received_debit` | -cash |
| `credit_reversal` | `credit_reversal` | -cash |
| `credit_reversal_posting` | `credit_reversal` | (posting phase) |
| `debit_reversal` | `debit_reversal` | +cash |
| `issuing_authorization_hold` | `issuing_authorization` | -cash |
| `issuing_authorization_release` | `issuing_authorization` | +cash |
| `other` | `other` | varies |

---

## Flow Types

### How Flows Map to Transactions

Each money movement type creates transactions at specific lifecycle stages:

#### InboundTransfer

```
Created:    Transaction (open)    → +inbound_pending
Succeeded:  Transaction (posted)  → +cash, -inbound_pending
Failed:     Transaction (void)    → -inbound_pending
Returned:   New Transaction       → -cash
```

#### OutboundPayment

```
Created:    Transaction (open)    → -cash (hold), +outbound_pending
Posted:     Transaction (posted)  → -outbound_pending
Canceled:   Transaction (void)    → +cash (release), -outbound_pending
Failed:     Transaction (void)    → +cash (release), -outbound_pending
Returned:   New Transaction       → +cash (refund)
```

#### OutboundTransfer

```
Created:    Transaction (open)    → -cash (hold), +outbound_pending
Posted:     Transaction (posted)  → -outbound_pending
Canceled:   Transaction (void)    → +cash, -outbound_pending
Failed:     Transaction (void)    → +cash, -outbound_pending
Returned:   New Transaction       → +cash
```

#### ReceivedCredit

```
Succeeded:  Transaction (posted)  → +cash
Failed:     No transaction created
```

#### ReceivedDebit

```
Succeeded:  Transaction (posted)  → -cash
Failed:     No transaction created
```

#### Issuing Authorization

```
Authorized: Transaction (open)    → -cash (hold)
Captured:   Transaction (posted)  → (hold becomes permanent)
Reversed:   Transaction (void)    → +cash (release hold)
```

---

## Transaction Lifecycle

### Transaction Statuses

| Status | Description |
|--------|-------------|
| `open` | Transaction is pending; balance impact is tentative (e.g., authorization hold, pending outbound) |
| `posted` | Transaction is final; balance impact is permanent |
| `void` | Transaction canceled or failed; balance impact reversed |

### Status Transitions

```
┌──────┐     ┌────────┐
│ open │────▶│ posted │  (final)
└──────┘     └────────┘
    │
    └───────▶ void      (canceled/failed)
```

---

## Querying Transactions

### List Transactions for a Financial Account

```typescript
const transactions = await stripe.treasury.transactions.list(
  {
    financial_account: 'fa_xxx',
    limit: 50,
    order_by: 'created',       // 'created' | 'posted_at'
    status: 'posted',          // optional: 'open' | 'posted' | 'void'
    created: {
      gte: Math.floor(Date.now() / 1000) - 30 * 24 * 60 * 60, // last 30 days
    },
  },
  { stripeAccount: 'acct_xxx' }
);

for (const txn of transactions.data) {
  console.log({
    id: txn.id,
    amount: txn.amount,
    flowType: txn.flow_type,
    status: txn.status,
    description: txn.description,
    created: new Date(txn.created * 1000),
    balanceImpact: txn.balance_impact,
  });
}
```

### Filter by Flow Type

```typescript
// Get only outbound payments
const outboundPayments = await stripe.treasury.transactions.list(
  {
    financial_account: 'fa_xxx',
    flow_type: 'outbound_payment',
    status: 'posted',
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Retrieve a Single Transaction

```typescript
const transaction = await stripe.treasury.transactions.retrieve(
  'trxn_xxx',
  {
    expand: ['entries.data', 'flow'],
  },
  { stripeAccount: 'acct_xxx' }
);

// Access the underlying flow object
if (transaction.flow_type === 'outbound_payment') {
  const payment = transaction.flow as Stripe.Treasury.OutboundPayment;
  console.log('Payment to:', payment.destination_payment_method);
}
```

### List TransactionEntries

```typescript
const entries = await stripe.treasury.transactionEntries.list(
  {
    financial_account: 'fa_xxx',
    transaction: 'trxn_xxx',   // optional: filter by parent transaction
    order_by: 'created',
    effective_at: {
      gte: startTimestamp,
      lte: endTimestamp,
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Paginate Through All Transactions

```typescript
async function getAllTransactions(
  financialAccountId: string,
  stripeAccountId: string,
  since?: number
): Promise<Stripe.Treasury.Transaction[]> {
  const allTransactions: Stripe.Treasury.Transaction[] = [];
  let hasMore = true;
  let startingAfter: string | undefined;

  while (hasMore) {
    const page = await stripe.treasury.transactions.list(
      {
        financial_account: financialAccountId,
        limit: 100,
        ...(startingAfter && { starting_after: startingAfter }),
        ...(since && { created: { gte: since } }),
      },
      { stripeAccount: stripeAccountId }
    );

    allTransactions.push(...page.data);
    hasMore = page.has_more;

    if (page.data.length > 0) {
      startingAfter = page.data[page.data.length - 1].id;
    }
  }

  return allTransactions;
}
```

---

## Reconciliation Patterns

### Daily Reconciliation

```typescript
async function dailyReconciliation(
  financialAccountId: string,
  stripeAccountId: string,
  date: Date
) {
  const startOfDay = Math.floor(new Date(date.setHours(0, 0, 0, 0)).getTime() / 1000);
  const endOfDay = Math.floor(new Date(date.setHours(23, 59, 59, 999)).getTime() / 1000);

  // 1. Get all posted transactions for the day
  const transactions = await getAllTransactions(financialAccountId, stripeAccountId);
  const dailyTransactions = transactions.filter(
    (txn) =>
      txn.status === 'posted' &&
      txn.status_transitions.posted_at &&
      txn.status_transitions.posted_at >= startOfDay &&
      txn.status_transitions.posted_at <= endOfDay
  );

  // 2. Calculate totals by flow type
  const summary: Record<string, { count: number; total: number }> = {};

  for (const txn of dailyTransactions) {
    if (!summary[txn.flow_type]) {
      summary[txn.flow_type] = { count: 0, total: 0 };
    }
    summary[txn.flow_type].count++;
    summary[txn.flow_type].total += txn.amount;
  }

  // 3. Get current balance from Stripe
  const fa = await stripe.treasury.financialAccounts.retrieve(
    financialAccountId,
    {},
    { stripeAccount: stripeAccountId }
  );

  // 4. Compare with your internal ledger
  const internalBalance = await getInternalBalance(financialAccountId);
  const stripeBalance = fa.balance.cash.usd;

  const reconciled = internalBalance === stripeBalance;

  return {
    date: date.toISOString().split('T')[0],
    transactionCount: dailyTransactions.length,
    summary,
    stripeBalance,
    internalBalance,
    reconciled,
    discrepancy: reconciled ? 0 : stripeBalance - internalBalance,
  };
}
```

### Transaction Entry Reconciliation

For more granular reconciliation, use TransactionEntries:

```typescript
async function reconcileByEntries(
  financialAccountId: string,
  stripeAccountId: string,
  startDate: number,
  endDate: number
) {
  const entries = await stripe.treasury.transactionEntries.list(
    {
      financial_account: financialAccountId,
      effective_at: {
        gte: startDate,
        lte: endDate,
      },
      limit: 100,
    },
    { stripeAccount: stripeAccountId }
  );

  let cashDelta = 0;
  let inboundPendingDelta = 0;
  let outboundPendingDelta = 0;

  for (const entry of entries.data) {
    cashDelta += entry.balance_impact.cash;
    inboundPendingDelta += entry.balance_impact.inbound_pending;
    outboundPendingDelta += entry.balance_impact.outbound_pending;
  }

  return {
    period: { start: startDate, end: endDate },
    entryCount: entries.data.length,
    cashDelta,            // Net change to cash balance
    inboundPendingDelta,  // Net change to inbound_pending
    outboundPendingDelta, // Net change to outbound_pending
  };
}
```

### Matching Transactions to Source Objects

```typescript
async function enrichTransactionWithSource(
  transaction: Stripe.Treasury.Transaction,
  stripeAccountId: string
) {
  const flowId = transaction.flow;
  if (!flowId) return { ...transaction, sourceDetails: null };

  let sourceDetails: any = null;

  switch (transaction.flow_type) {
    case 'outbound_payment':
      sourceDetails = await stripe.treasury.outboundPayments.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    case 'outbound_transfer':
      sourceDetails = await stripe.treasury.outboundTransfers.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    case 'inbound_transfer':
      sourceDetails = await stripe.treasury.inboundTransfers.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    case 'received_credit':
      sourceDetails = await stripe.treasury.receivedCredits.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    case 'received_debit':
      sourceDetails = await stripe.treasury.receivedDebits.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    case 'issuing_authorization':
      sourceDetails = await stripe.issuing.authorizations.retrieve(
        flowId,
        {},
        { stripeAccount: stripeAccountId }
      );
      break;

    default:
      break;
  }

  return { ...transaction, sourceDetails };
}
```

---

## Balance Reporting

### Current Balance Snapshot

```typescript
async function getBalanceSnapshot(
  financialAccountId: string,
  stripeAccountId: string
) {
  const fa = await stripe.treasury.financialAccounts.retrieve(
    financialAccountId,
    {},
    { stripeAccount: stripeAccountId }
  );

  return {
    timestamp: new Date().toISOString(),
    cash: fa.balance.cash.usd,
    inboundPending: fa.balance.inbound_pending.usd,
    outboundPending: fa.balance.outbound_pending.usd,
    totalBalance:
      fa.balance.cash.usd +
      fa.balance.inbound_pending.usd -
      fa.balance.outbound_pending.usd,
    availableForSpending: fa.balance.cash.usd,
  };
}
```

### Historical Balance Calculation

Stripe does not provide a historical balance API. Calculate it from transactions:

```typescript
async function calculateHistoricalBalance(
  financialAccountId: string,
  stripeAccountId: string,
  asOfTimestamp: number
): Promise<{ cash: number; inbound_pending: number; outbound_pending: number }> {
  // Start with current balance
  const fa = await stripe.treasury.financialAccounts.retrieve(
    financialAccountId,
    {},
    { stripeAccount: stripeAccountId }
  );

  let cash = fa.balance.cash.usd;
  let inboundPending = fa.balance.inbound_pending.usd;
  let outboundPending = fa.balance.outbound_pending.usd;

  // Subtract all transaction entries that happened AFTER the target timestamp
  // to "rewind" the balance
  const entries = await stripe.treasury.transactionEntries.list(
    {
      financial_account: financialAccountId,
      effective_at: {
        gt: asOfTimestamp,
      },
      limit: 100,
      order_by: 'created',
    },
    { stripeAccount: stripeAccountId }
  );

  // Note: paginate if has_more is true

  for (const entry of entries.data) {
    cash -= entry.balance_impact.cash;
    inboundPending -= entry.balance_impact.inbound_pending;
    outboundPending -= entry.balance_impact.outbound_pending;
  }

  return { cash, inbound_pending: inboundPending, outbound_pending: outboundPending };
}
```

### Monthly Summary Report

```typescript
interface MonthlySummary {
  month: string;
  openingBalance: number;
  closingBalance: number;
  totalInflows: number;
  totalOutflows: number;
  transactionsByType: Record<string, { count: number; amount: number }>;
}

async function generateMonthlySummary(
  financialAccountId: string,
  stripeAccountId: string,
  year: number,
  month: number
): Promise<MonthlySummary> {
  const startOfMonth = Math.floor(new Date(year, month - 1, 1).getTime() / 1000);
  const endOfMonth = Math.floor(new Date(year, month, 0, 23, 59, 59).getTime() / 1000);

  const transactions = await getAllTransactions(
    financialAccountId,
    stripeAccountId,
    startOfMonth
  );

  const monthTransactions = transactions.filter(
    (txn) => txn.created >= startOfMonth && txn.created <= endOfMonth && txn.status === 'posted'
  );

  let totalInflows = 0;
  let totalOutflows = 0;
  const byType: Record<string, { count: number; amount: number }> = {};

  for (const txn of monthTransactions) {
    if (txn.amount > 0) totalInflows += txn.amount;
    if (txn.amount < 0) totalOutflows += Math.abs(txn.amount);

    if (!byType[txn.flow_type]) {
      byType[txn.flow_type] = { count: 0, amount: 0 };
    }
    byType[txn.flow_type].count++;
    byType[txn.flow_type].amount += txn.amount;
  }

  const openingBalance = await calculateHistoricalBalance(
    financialAccountId,
    stripeAccountId,
    startOfMonth
  );

  const closingBalance = await calculateHistoricalBalance(
    financialAccountId,
    stripeAccountId,
    endOfMonth
  );

  return {
    month: `${year}-${String(month).padStart(2, '0')}`,
    openingBalance: openingBalance.cash,
    closingBalance: closingBalance.cash,
    totalInflows,
    totalOutflows,
    transactionsByType: byType,
  };
}
```

---

## Building a Transaction History UI

### Format Transactions for Display

```typescript
interface DisplayTransaction {
  id: string;
  date: string;
  description: string;
  amount: string;         // formatted currency string
  type: 'credit' | 'debit';
  status: string;
  category: string;       // human-readable flow type
  counterparty?: string;
}

function formatTransaction(txn: Stripe.Treasury.Transaction): DisplayTransaction {
  const isCredit = txn.amount > 0;

  return {
    id: txn.id,
    date: new Date(txn.created * 1000).toLocaleDateString(),
    description: txn.description || getDefaultDescription(txn.flow_type),
    amount: formatCurrency(Math.abs(txn.amount)),
    type: isCredit ? 'credit' : 'debit',
    status: txn.status,
    category: getFlowTypeLabel(txn.flow_type),
  };
}

function getFlowTypeLabel(flowType: string): string {
  const labels: Record<string, string> = {
    inbound_transfer: 'Bank Transfer In',
    outbound_payment: 'Payment Sent',
    outbound_transfer: 'Transfer Out',
    received_credit: 'Funds Received',
    received_debit: 'Debit',
    credit_reversal: 'Credit Returned',
    debit_reversal: 'Debit Reversed',
    issuing_authorization: 'Card Purchase',
    other: 'Other',
  };
  return labels[flowType] || flowType;
}

function getDefaultDescription(flowType: string): string {
  const descriptions: Record<string, string> = {
    inbound_transfer: 'Transfer from external bank account',
    outbound_payment: 'Payment to external recipient',
    outbound_transfer: 'Transfer to external bank account',
    received_credit: 'Incoming funds',
    received_debit: 'External debit',
    credit_reversal: 'Returned incoming funds',
    debit_reversal: 'Reversed debit',
    issuing_authorization: 'Card transaction',
    other: 'Account activity',
  };
  return descriptions[flowType] || 'Transaction';
}

function formatCurrency(amountInCents: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
  }).format(amountInCents / 100);
}
```

### React Transaction List

```tsx
interface TransactionListProps {
  financialAccountId: string;
  stripeAccountId: string;
}

function TransactionList({ financialAccountId, stripeAccountId }: TransactionListProps) {
  const [transactions, setTransactions] = useState<DisplayTransaction[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchTransactions(financialAccountId, stripeAccountId)
      .then((txns) => setTransactions(txns.map(formatTransaction)))
      .finally(() => setLoading(false));
  }, [financialAccountId, stripeAccountId]);

  if (loading) return <div>Loading transactions...</div>;

  return (
    <div className="transaction-list">
      {transactions.map((txn) => (
        <div key={txn.id} className="transaction-row">
          <div className="transaction-info">
            <span className="category">{txn.category}</span>
            <span className="description">{txn.description}</span>
            <span className="date">{txn.date}</span>
          </div>
          <div className={`amount ${txn.type}`}>
            {txn.type === 'credit' ? '+' : '-'}{txn.amount}
          </div>
          <div className={`status status-${txn.status}`}>
            {txn.status}
          </div>
        </div>
      ))}
    </div>
  );
}
```

---

## Common Pitfalls

1. **Transactions are not instant.** A Transaction starts as `open` for holds and pending movements. Only `posted` transactions represent final balance changes. Do not use `open` transactions for final accounting.

2. **Use `effective_at` not `created` for reconciliation.** TransactionEntries have both `created` (when the entry object was created) and `effective_at` (when the balance was actually impacted). For accurate reconciliation, filter by `effective_at`.

3. **Void transactions still appear in listings.** Voided transactions (canceled/failed) are not deleted. They remain in the transaction list with `status: 'void'`. Filter them out for balance calculations.

4. **Returns create new transactions.** When an OutboundPayment is returned, a new Transaction is created (it does not modify the original). Your reconciliation logic must handle both the original debit transaction and the return credit transaction.

5. **Pagination is required for complete data.** Transaction list endpoints return a maximum of 100 items per page. Always check `has_more` and paginate for complete reconciliation.

6. **No historical balance API.** Stripe does not offer a "balance at point in time" endpoint. You must calculate historical balances by starting with the current balance and subtracting subsequent TransactionEntry balance impacts.

7. **Flow expansion has limits.** When expanding `flow` on a Transaction, the expanded object type depends on `flow_type`. Your code must handle all possible flow types or it will break on unexpected types.

8. **TransactionEntry types are more granular than flow types.** A single flow (e.g., OutboundPayment) can generate multiple TransactionEntry types (`outbound_payment`, `outbound_payment_posting`, `outbound_payment_return`). Map entry types carefully for accurate categorization.

9. **Issuing authorization amounts are not final.** Card authorization holds (flow_type `issuing_authorization`) may differ from the final captured amount. The `open` transaction may be voided and replaced with a `posted` transaction at a different amount.

10. **Amounts use cents.** All amounts in Transaction and TransactionEntry objects are in the smallest currency unit (cents for USD). Divide by 100 for display. Do not mix cents and dollars in calculations.

11. **Balance impact signs are relative.** In `balance_impact`, positive numbers increase a balance bucket and negative numbers decrease it. For `outbound_pending`, a positive value means more funds are pending outbound (which is actually money leaving). Understand the direction of each bucket.

12. **Order by `posted_at` for settlement-based reporting.** If you need transactions ordered by when they settled (not when they were initiated), use `order_by: 'posted_at'` instead of `order_by: 'created'`. This is important for daily settlement reports.
