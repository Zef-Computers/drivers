# Compliance

Comprehensive reference for Treasury compliance requirements: KYC, FDIC deposit insurance, regulatory obligations, platform responsibilities, and prohibited use cases.

---

## Table of Contents

- [Overview](#overview)
- [KYC Requirements](#kyc-requirements)
- [FDIC Deposit Insurance](#fdic-deposit-insurance)
- [Platform Obligations](#platform-obligations)
- [Marketing and Disclosure Requirements](#marketing-and-disclosure-requirements)
- [Prohibited Use Cases](#prohibited-use-cases)
- [Customer Service Requirements](#customer-service-requirements)
- [Record Keeping](#record-keeping)
- [Legal Agreements](#legal-agreements)
- [Implementing Compliance in Code](#implementing-compliance-in-code)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Treasury operates under a bank partnership model. Your platform is not a bank -- it is a technology provider that offers financial services through Stripe's licensed money transmission and bank partner relationships. This creates specific compliance obligations at three levels:

1. **Bank partners** -- provide the underlying banking infrastructure and FDIC insurance
2. **Stripe** -- acts as licensed money transmitter and technology provider
3. **Your platform** -- responsible for KYC collection, compliance disclosures, marketing rules, and customer service

---

## KYC Requirements

### What KYC Information to Collect

Treasury requires collecting Know Your Customer (KYC) information as part of your application flow. Connected accounts must complete identity verification before a financial account can become fully operational.

```typescript
// Create connected account with required KYC fields
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  capabilities: {
    treasury: { requested: true },
  },
  business_type: 'individual', // or 'company'

  // Individual KYC
  individual: {
    first_name: 'Jenny',
    last_name: 'Rosen',
    email: 'jenny@example.com',
    phone: '+14155551234',
    dob: {
      day: 1,
      month: 11,
      year: 1981,
    },
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
    ssn_last_4: '1234', // or full SSN depending on requirements
    id_number: '123456789', // full SSN if required
  },

  // Company KYC (if business_type is 'company')
  company: {
    name: 'Acme Corp',
    tax_id: '123456789',
    address: {
      line1: '456 Market St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94105',
      country: 'US',
    },
    phone: '+14155551234',
  },

  // Terms of service acceptance
  tos_acceptance: {
    date: Math.floor(Date.now() / 1000),
    ip: '192.168.1.1',
  },
});
```

### Monitoring KYC Status

```typescript
// Check for outstanding requirements
const account = await stripe.accounts.retrieve('acct_xxx');

const currentlyDue = account.requirements?.currently_due ?? [];
const eventuallyDue = account.requirements?.eventually_due ?? [];
const pastDue = account.requirements?.past_due ?? [];
const errors = account.requirements?.errors ?? [];

if (pastDue.length > 0) {
  console.warn('Account has past-due requirements:', pastDue);
  // Financial account features may become restricted
}

if (currentlyDue.length > 0) {
  console.log('Requirements needed now:', currentlyDue);
  // Prompt user to provide missing information
}

// Listen for requirement changes
// Event: account.updated
```

### KYC Verification Webhooks

```typescript
app.post('/webhooks/connect', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.CONNECT_WEBHOOK_SECRET!
  );

  if (event.type === 'account.updated') {
    const account = event.data.object as Stripe.Account;

    // Check if Treasury capability is active
    const treasuryCapability = account.capabilities?.treasury;
    if (treasuryCapability === 'active') {
      console.log('Treasury capability active for:', account.id);
    } else if (treasuryCapability === 'inactive') {
      console.log('Treasury capability inactive, check requirements');
      console.log('Past due:', account.requirements?.past_due);
    }
  }

  res.json({ received: true });
});
```

### Stripe Compliance Review

Your platform's KYC application flow must be reviewed and approved by Stripe Compliance before launch. This includes:
- The onboarding UI/UX
- What information you collect and when
- How you present terms and disclosures
- Your identity verification process

---

## FDIC Deposit Insurance

Treasury financial account balances are eligible for FDIC pass-through deposit insurance through Stripe's bank partners, up to the standard maximum of $250,000 per depositor, per insured bank.

### Approved Terminology

When marketing or displaying deposit insurance information, you **must** use approved language:

```typescript
// CORRECT - approved phrases
const approvedDisclosures = [
  'Eligible for FDIC pass-through insurance',
  'Eligible for FDIC pass-through insurance up to $250K',
  'Funds held at [Bank Partner Name], Member FDIC. Eligible for FDIC pass-through insurance.',
];

// WRONG - prohibited phrases
const prohibitedDisclosures = [
  'FDIC insured',                         // implies direct insurance
  'FDIC pass-through insurance guaranteed', // no guarantees
  'Your deposits are FDIC protected',      // too strong
  'Bank account with FDIC coverage',       // not a bank account
  'Fully insured by FDIC',                 // misleading
];
```

### Display Requirements

```tsx
function DepositInsuranceDisclosure() {
  return (
    <div className="disclosure">
      <p>
        Funds held in your account are eligible for FDIC pass-through insurance
        up to $250,000, held at {bankPartnerName}, Member FDIC.
      </p>
      <p className="text-sm text-muted">
        {platformName} is not a bank. Banking services provided by {bankPartnerName},
        Member FDIC. Stripe provides money transmission services.
      </p>
    </div>
  );
}
```

### Enabling Deposit Insurance

```typescript
// Request deposit_insurance feature on financial account
const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      deposit_insurance: { requested: true },
    },
  },
  { stripeAccount: 'acct_xxx' }
);

// Verify it's active
const fullFa = await stripe.treasury.financialAccounts.retrieve(
  fa.id,
  { expand: ['features'] },
  { stripeAccount: 'acct_xxx' }
);

const insuranceStatus = fullFa.features?.deposit_insurance?.status;
console.log('Deposit insurance:', insuranceStatus); // 'active' | 'pending' | 'restricted'
```

---

## Platform Obligations

### Required Disclosures

Your platform must clearly disclose:

1. **You are not a bank** -- your platform is a technology provider
2. **You are not a money transmitter** -- Stripe holds the money transmission licenses
3. **Bank partner identification** -- name the bank(s) holding funds
4. **Stripe's role** -- identify Stripe as the payment processor

### Disclosure Implementation

```tsx
function PlatformDisclosures() {
  return (
    <footer className="legal-disclosures">
      <p>
        {platformName} is a technology company, not a bank or money transmitter.
        Banking services are provided by {bankPartnerName}, Member FDIC.
        Money transmission services are provided by Stripe, Inc., a licensed
        money transmitter.
      </p>
      <p>
        Funds held in your {platformName} account are eligible for FDIC
        pass-through insurance up to $250,000.
      </p>
    </footer>
  );
}
```

### Fee Structure Disclosure

If your platform charges fees for Treasury services, you must:
- Clearly disclose all fees before the user opens an account
- Submit fee structures to Stripe Compliance for pre-approval
- Include fee disclosures in account statements

```typescript
interface FeeSchedule {
  monthlyAccountFee: number;
  achOutboundFee: number;
  wireOutboundFee: number;
  cardTransactionFee: number;
}

function displayFeeSchedule(fees: FeeSchedule) {
  return {
    'Monthly account fee': formatCurrency(fees.monthlyAccountFee),
    'ACH outbound transfer': formatCurrency(fees.achOutboundFee),
    'Wire outbound transfer': formatCurrency(fees.wireOutboundFee),
    'Card transaction': formatCurrency(fees.cardTransactionFee),
  };
}
```

---

## Marketing and Disclosure Requirements

### Prohibited Marketing Language

| Do NOT Say | Why |
|------------|-----|
| "Bank account" | Treasury accounts are not bank accounts |
| "Deposit account" | Implies direct banking relationship |
| "Savings account" | Implies savings product with interest |
| "Your bank" | Platform is not a bank |
| "FDIC insured" | Must say "eligible for pass-through insurance" |
| "Guaranteed returns" | No return guarantees |

### Required Marketing Elements

All marketing materials for Treasury features must include:
1. Bank partner name and "Member FDIC" designation
2. Platform's role as technology provider (not a bank)
3. Stripe's role as licensed money transmitter
4. Accurate FDIC insurance language (if mentioned)

### Pre-Approval Requirement

All marketing materials that reference Treasury, financial accounts, or banking features must be submitted to Stripe Compliance for pre-approval before publication. This includes:
- Website pages
- Mobile app screens
- Email campaigns
- Social media posts
- Print materials
- In-app notifications

### Geographic Restrictions

- Treasury is available for **US domestic use only**
- Do not market Treasury features internationally
- Connected accounts must be US-based entities

---

## Prohibited Use Cases

The following activities are not permitted with Treasury:

1. **Representing yourself as a bank** -- platforms cannot hold themselves out as banks or depository institutions
2. **International money transmission** -- Treasury is domestic US only
3. **Cryptocurrency custody** -- financial accounts cannot hold cryptocurrency
4. **Lending from financial accounts** -- cannot use financial account balances as lending pools
5. **Deceptive marketing** -- false claims, omitted material terms, or misleading descriptions
6. **Commercial email violations** -- deceptive subject lines or non-compliant commercial emails
7. **Disparaging financial products** -- cannot disparage competing bank products in marketing

---

## Customer Service Requirements

### Required Infrastructure

Platforms must implement:

1. **Complaints handling** -- a process for receiving and resolving customer complaints
2. **Dispute reporting** -- immediate reporting of disputed transactions
3. **Customer support channels** -- phone, email, or chat support for financial account issues
4. **Escalation procedures** -- ability to escalate issues to Stripe when needed

### Implementation Example

```typescript
// Track and handle customer complaints
interface TreasuryComplaint {
  id: string;
  accountId: string;
  financialAccountId: string;
  type: 'unauthorized_transaction' | 'fee_dispute' | 'access_issue' | 'other';
  description: string;
  status: 'open' | 'investigating' | 'resolved' | 'escalated';
  createdAt: Date;
  resolvedAt?: Date;
  resolution?: string;
}

async function handleComplaint(complaint: TreasuryComplaint) {
  // 1. Log the complaint
  await logComplaint(complaint);

  // 2. Acknowledge receipt (required within reasonable timeframe)
  await sendAcknowledgment(complaint.accountId, complaint.id);

  // 3. Investigate
  if (complaint.type === 'unauthorized_transaction') {
    // Immediately restrict the card if applicable
    // Report to Stripe
    await reportDisputeToStripe(complaint);
  }

  // 4. Resolve or escalate
  // ...
}
```

### Account Statements

Platforms should provide optional account statements containing:
- Transaction history
- Fee disclosures
- Beginning and ending balances
- Account holder information

```typescript
async function generateStatement(
  financialAccountId: string,
  stripeAccountId: string,
  startDate: number,
  endDate: number
) {
  // Fetch transactions for the period
  const transactions = await stripe.treasury.transactions.list(
    {
      financial_account: financialAccountId,
      created: {
        gte: startDate,
        lte: endDate,
      },
      limit: 100,
    },
    { stripeAccount: stripeAccountId }
  );

  // Fetch opening and closing balances
  const openingBalance = await getBalanceAtDate(financialAccountId, startDate);
  const closingBalance = await getBalanceAtDate(financialAccountId, endDate);

  return {
    period: { start: startDate, end: endDate },
    openingBalance,
    closingBalance,
    transactions: transactions.data,
    totalCredits: sumCredits(transactions.data),
    totalDebits: sumDebits(transactions.data),
    fees: calculateFees(transactions.data),
  };
}
```

---

## Record Keeping

### Retention Requirements

Platforms must maintain records for **5 years**, including:
- Account opening documentation
- Transaction records
- Customer complaints and resolutions
- KYC documentation
- Communication records
- Fee disclosures

### Implementation

```typescript
// Ensure transaction records are retained
interface TransactionRecord {
  stripeTransactionId: string;
  financialAccountId: string;
  connectedAccountId: string;
  amount: number;
  currency: string;
  type: string;
  status: string;
  createdAt: Date;
  description?: string;
  counterparty?: string;

  // Compliance metadata
  regulatoryReceiptUrl?: string;
  retentionExpiresAt: Date; // createdAt + 5 years
}

async function archiveTransaction(
  transaction: Stripe.Treasury.Transaction,
  connectedAccountId: string
): Promise<void> {
  const record: TransactionRecord = {
    stripeTransactionId: transaction.id,
    financialAccountId: transaction.financial_account,
    connectedAccountId,
    amount: transaction.amount,
    currency: transaction.currency,
    type: transaction.flow_type,
    status: transaction.status,
    createdAt: new Date(transaction.created * 1000),
    description: transaction.description ?? undefined,
    retentionExpiresAt: new Date(
      (transaction.created + 5 * 365 * 24 * 60 * 60) * 1000
    ),
  };

  await database.transactionRecords.insert(record);
}
```

---

## Legal Agreements

### Required Agreements

Connected accounts must accept the following legal agreements, presented **separately** (not bundled):

1. **Stripe Connected Account Agreement** -- standard Connect terms
2. **Treasury Terms of Service** -- specific to financial account features
3. **Issuing Terms** -- if using card issuing (separate from Treasury)

### Presenting Agreements

```typescript
// Track agreement acceptance
interface AgreementAcceptance {
  accountId: string;
  agreementType: 'connected_account' | 'treasury_tos' | 'issuing_tos';
  acceptedAt: number; // Unix timestamp
  ipAddress: string;
  userAgent: string;
}

async function recordAgreementAcceptance(
  acceptance: AgreementAcceptance
): Promise<void> {
  // Store locally for your records
  await database.agreements.insert(acceptance);

  // Update Stripe account
  await stripe.accounts.update(acceptance.accountId, {
    tos_acceptance: {
      date: acceptance.acceptedAt,
      ip: acceptance.ipAddress,
      user_agent: acceptance.userAgent,
    },
  });
}
```

### Money Transmission Receipts

For regulated transactions, provide money transmission receipts:

```typescript
// ReceivedCredits and OutboundPayments include receipt URLs
async function getTransactionReceipt(
  transactionType: 'outbound_payment' | 'received_credit' | 'inbound_transfer',
  transactionId: string,
  stripeAccountId: string
): Promise<string | null> {
  let receiptUrl: string | null = null;

  switch (transactionType) {
    case 'outbound_payment': {
      const payment = await stripe.treasury.outboundPayments.retrieve(
        transactionId,
        {},
        { stripeAccount: stripeAccountId }
      );
      receiptUrl = payment.hosted_regulatory_receipt_url ?? null;
      break;
    }
    case 'received_credit': {
      const credit = await stripe.treasury.receivedCredits.retrieve(
        transactionId,
        {},
        { stripeAccount: stripeAccountId }
      );
      receiptUrl = credit.hosted_regulatory_receipt_url ?? null;
      break;
    }
    case 'inbound_transfer': {
      const transfer = await stripe.treasury.inboundTransfers.retrieve(
        transactionId,
        {},
        { stripeAccount: stripeAccountId }
      );
      receiptUrl = transfer.hosted_regulatory_receipt_url ?? null;
      break;
    }
  }

  return receiptUrl;
}
```

---

## Implementing Compliance in Code

### Compliance Checklist Helper

```typescript
interface ComplianceStatus {
  kycComplete: boolean;
  treasuryTosAccepted: boolean;
  issuingTosAccepted: boolean;
  bankPartnerDisclosed: boolean;
  fdicLanguageApproved: boolean;
  feeScheduleDisclosed: boolean;
  complaintProcessReady: boolean;
  recordRetentionConfigured: boolean;
}

async function checkComplianceStatus(
  accountId: string
): Promise<ComplianceStatus> {
  const account = await stripe.accounts.retrieve(accountId);

  const kycComplete =
    (account.requirements?.currently_due?.length ?? 0) === 0 &&
    (account.requirements?.past_due?.length ?? 0) === 0;

  const treasuryActive = account.capabilities?.treasury === 'active';

  return {
    kycComplete,
    treasuryTosAccepted: !!account.tos_acceptance?.date,
    issuingTosAccepted: account.capabilities?.card_issuing === 'active',
    bankPartnerDisclosed: true, // verify in your UI
    fdicLanguageApproved: true, // verify with Stripe Compliance
    feeScheduleDisclosed: true, // verify in your UI
    complaintProcessReady: true, // verify infrastructure exists
    recordRetentionConfigured: true, // verify database retention policies
  };
}
```

---

## Common Pitfalls

1. **Calling your product a "bank account."** This is the most common compliance violation. Treasury financial accounts are stored-value accounts provided through a bank partner, not bank accounts. Always use approved terminology.

2. **Bundling legal agreements.** Treasury Terms of Service must be presented separately from your platform's general terms. Users must have the opportunity to review and accept each agreement individually.

3. **Incorrect FDIC language.** Saying "FDIC insured" without the "eligible for pass-through" qualifier violates disclosure requirements. Use the exact approved language provided by Stripe.

4. **Missing bank partner disclosure.** All marketing and product pages must identify the bank partner by name. Hiding this information or replacing it with your platform name violates compliance rules.

5. **No complaint handling process.** Launching without a complaints process is a regulatory violation. Implement complaint intake, tracking, and resolution before going live.

6. **Insufficient record retention.** A 5-year retention policy is required. Ensure your database and archival systems can maintain transaction records, KYC data, and communications for the full period.

7. **Marketing without pre-approval.** All materials referencing Treasury features must be approved by Stripe Compliance before publication. Publishing unapproved marketing can result in platform suspension.

8. **International marketing.** Treasury is US domestic only. Do not market financial account features to users outside the US or imply international availability.

9. **Skipping KYC before account creation.** While you can create a financial account before KYC is complete, features will remain in `pending` status. Ensure your UX guides users through KYC completion before they expect to use financial account features.

10. **Not monitoring for requirement changes.** Connected account requirements can change after initial onboarding (e.g., additional verification needed). Monitor `account.updated` webhooks and prompt users to provide updated information.

11. **Fee changes without notice.** If you change your fee schedule, existing users must be notified before the new fees take effect. Implement a fee change notification system with appropriate notice periods.

12. **Employee training gap.** Compliance requires that your customer-facing employees understand Treasury regulations. Document and maintain training materials, especially for support staff handling financial account inquiries.
