# Financial Accounts

Comprehensive reference for creating and managing Treasury FinancialAccount objects, feature activation, balance types, and account lifecycle.

---

## Table of Contents

- [Overview](#overview)
- [Creating a Financial Account](#creating-a-financial-account)
- [Features](#features)
- [Feature Activation Lifecycle](#feature-activation-lifecycle)
- [Balance Types](#balance-types)
- [Retrieving and Listing Accounts](#retrieving-and-listing-accounts)
- [Updating Features](#updating-features)
- [Closing a Financial Account](#closing-a-financial-account)
- [Platform Restrictions](#platform-restrictions)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

A `FinancialAccount` is a stored-value account that holds funds in USD. It belongs to a connected account and is the core object in Stripe Treasury. Financial accounts can:

- Hold balances
- Receive funds via ACH, wire, or internal Stripe transfers
- Send funds via ACH, wire, or internal Stripe transfers
- Fund issued cards via Stripe Issuing
- Be eligible for FDIC pass-through deposit insurance

Treasury requires **Stripe Connect**. Financial accounts are always created on behalf of connected accounts.

---

## Creating a Financial Account

### Prerequisites

1. A Connect platform approved for Treasury
2. A connected account with `treasury` capability requested

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Step 1: Create connected account with treasury capability
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  capabilities: {
    treasury: { requested: true },
    card_issuing: { requested: true }, // optional, for issuing cards
  },
  business_type: 'company',
  company: {
    name: 'Acme Corp',
  },
});

// Step 2: Create the financial account
const financialAccount = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      card_issuing: { requested: true },
      deposit_insurance: { requested: true },
      financial_addresses: {
        aba: { requested: true },
      },
      inbound_transfers: {
        ach: { requested: true },
      },
      intra_stripe_flows: { requested: true },
      outbound_payments: {
        ach: { requested: true },
        us_domestic_wire: { requested: true },
      },
      outbound_transfers: {
        ach: { requested: true },
        us_domestic_wire: { requested: true },
      },
    },
  },
  { stripeAccount: account.id }
);

console.log(financialAccount.id); // fa_xxx
```

### Minimal Account (No Features)

```typescript
const minimalAccount = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {},
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Features

Features control what capabilities a financial account has. Each feature must be explicitly requested and goes through an activation process.

### Available Features

| Feature | Key | Description |
|---------|-----|-------------|
| **Card Issuing** | `card_issuing` | Fund Stripe Issuing cards from this account |
| **Deposit Insurance** | `deposit_insurance` | FDIC pass-through insurance eligibility |
| **Financial Addresses (ABA)** | `financial_addresses.aba` | Get a routing + account number for receiving ACH/wire |
| **Inbound Transfers (ACH)** | `inbound_transfers.ach` | Pull funds from external bank accounts via ACH |
| **IntraStripe Flows** | `intra_stripe_flows` | Move funds between Stripe balances and financial accounts |
| **Outbound Payments (ACH)** | `outbound_payments.ach` | Send payments to external bank accounts via ACH |
| **Outbound Payments (Wire)** | `outbound_payments.us_domestic_wire` | Send payments via domestic wire |
| **Outbound Transfers (ACH)** | `outbound_transfers.ach` | Transfer funds to external bank accounts via ACH |
| **Outbound Transfers (Wire)** | `outbound_transfers.us_domestic_wire` | Transfer funds via domestic wire |

### Feature Object Structure

Each feature has a `status` and optionally a `status_details` array:

```typescript
// Example feature status in a FinancialAccount object
{
  features: {
    card_issuing: {
      requested: true,
      status: 'active', // 'active' | 'pending' | 'restricted'
      status_details: []
    },
    financial_addresses: {
      aba: {
        requested: true,
        status: 'pending',
        status_details: [
          {
            code: 'activating',
            resolution: 'contact_stripe'
          }
        ]
      }
    }
  }
}
```

---

## Feature Activation Lifecycle

Features progress through these statuses after being requested:

```
requested: true
    │
    ▼
┌─────────┐     ┌──────────┐     ┌────────────┐
│ pending  │────▶│  active   │────▶│ restricted │
└─────────┘     └──────────┘     └────────────┘
    │                                    │
    └────────────────────────────────────┘
         (can oscillate based on
          connected account status)
```

### Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Feature requested but not yet activated. Usually waiting for connected account onboarding completion. |
| `active` | Feature fully operational. The financial account can use this capability. |
| `restricted` | Feature temporarily disabled. Check `status_details` for resolution steps. |

### Status Detail Codes

| Code | Resolution | Description |
|------|------------|-------------|
| `activating` | `contact_stripe` | Feature is being activated by Stripe |
| `capability_not_requested` | `provide_information` | Connected account needs the matching capability |
| `financial_account_closed` | `contact_stripe` | Account is closed |
| `rejected_other` | `contact_stripe` | Rejected for compliance or other reasons |
| `rejected_unsupported_business` | `contact_stripe` | Business type not supported |
| `requirements_past_due` | `provide_information` | Connected account has past-due requirements |
| `requirements_pending_verification` | `contact_stripe` | Verification in progress |
| `restricted_by_platform` | `contact_stripe` | Platform restricted the feature |
| `restricted_other` | `contact_stripe` | Other restriction |

### Monitoring Feature Activation

```typescript
// Poll for feature status
async function waitForFeatureActivation(
  faId: string,
  feature: string,
  stripeAccount: string,
  maxAttempts = 30,
  intervalMs = 2000
): Promise<boolean> {
  for (let i = 0; i < maxAttempts; i++) {
    const fa = await stripe.treasury.financialAccounts.retrieve(
      faId,
      { expand: ['features'] },
      { stripeAccount }
    );

    const featureStatus = getNestedFeatureStatus(fa.features, feature);
    if (featureStatus === 'active') return true;
    if (featureStatus === 'restricted') return false;

    await new Promise(resolve => setTimeout(resolve, intervalMs));
  }
  return false;
}

// Better approach: use webhooks
// Listen for treasury.financial_account.features_status_updated
```

```typescript
// Webhook handler for feature status changes
import { type Request, type Response } from 'express';

app.post('/webhooks/treasury', async (req: Request, res: Response) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.TREASURY_WEBHOOK_SECRET!
  );

  if (event.type === 'treasury.financial_account.features_status_updated') {
    const fa = event.data.object as Stripe.Treasury.FinancialAccount;

    // Check each feature status
    if (fa.features?.financial_addresses?.aba?.status === 'active') {
      // Financial address is now available
      // Retrieve the account to get the ABA details
      const fullFa = await stripe.treasury.financialAccounts.retrieve(
        fa.id,
        { expand: ['financial_addresses'] },
        { stripeAccount: fa.livemode ? fa.id : undefined }
      );
      console.log('ABA address active:', fullFa.financial_addresses);
    }
  }

  res.json({ received: true });
});
```

---

## Balance Types

A financial account tracks three balance categories, each broken down by funding type:

```typescript
interface FinancialAccountBalance {
  // Funds available for use
  cash: { usd: number };

  // Funds expected to arrive (e.g., pending ACH inbound)
  inbound_pending: { usd: number };

  // Funds committed to outbound transfers not yet posted
  outbound_pending: { usd: number };
}
```

### Balance Categories

| Balance | Description | Available for Spending? |
|---------|-------------|------------------------|
| `cash` | Settled, available funds | Yes |
| `inbound_pending` | Funds in transit to the account (ACH transfers in processing) | No |
| `outbound_pending` | Funds held for pending outbound payments/transfers | No |

### Reading Balances

```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

console.log('Available cash:', fa.balance.cash.usd);         // e.g., 500000 ($5,000.00)
console.log('Inbound pending:', fa.balance.inbound_pending.usd); // e.g., 100000
console.log('Outbound pending:', fa.balance.outbound_pending.usd); // e.g., 25000
```

### Balance Changes

Balances update automatically based on money movement:

| Event | cash | inbound_pending | outbound_pending |
|-------|------|-----------------|------------------|
| InboundTransfer created | — | +amount | — |
| InboundTransfer succeeded | +amount | -amount | — |
| InboundTransfer failed | — | -amount | — |
| OutboundPayment created | — | — | +amount |
| OutboundPayment posted | -amount | — | -amount |
| OutboundPayment failed | — | — | -amount |
| ReceivedCredit succeeded | +amount | — | — |
| Issuing authorization | -amount (hold) | — | — |

---

## Retrieving and Listing Accounts

### Retrieve a Single Account

```typescript
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  {
    expand: [
      'features',
      'financial_addresses',
    ],
  },
  { stripeAccount: 'acct_xxx' }
);
```

### List All Accounts for a Connected Account

```typescript
const financialAccounts = await stripe.treasury.financialAccounts.list(
  {},
  { stripeAccount: 'acct_xxx' }
);

for (const fa of financialAccounts.data) {
  console.log(`${fa.id}: cash=${fa.balance.cash.usd}`);
}
```

---

## Updating Features

You can request additional features or disable existing ones after account creation:

```typescript
// Enable wire outbound payments on an existing account
const updated = await stripe.treasury.financialAccounts.updateFeatures(
  'fa_xxx',
  {
    outbound_payments: {
      us_domestic_wire: { requested: true },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

```typescript
// Disable a feature
const updated = await stripe.treasury.financialAccounts.updateFeatures(
  'fa_xxx',
  {
    outbound_transfers: {
      ach: { requested: false },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Closing a Financial Account

To close a financial account, the balance must be zero across all categories.

```typescript
// Step 1: Ensure zero balance by transferring remaining funds out
const fa = await stripe.treasury.financialAccounts.retrieve(
  'fa_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

if (fa.balance.cash.usd > 0) {
  // Transfer remaining funds to platform or external account
  await stripe.treasury.outboundTransfers.create(
    {
      financial_account: 'fa_xxx',
      amount: fa.balance.cash.usd,
      currency: 'usd',
      destination_payment_method: 'pm_xxx', // external bank account
    },
    { stripeAccount: 'acct_xxx' }
  );
}

// Step 2: Close the account (after balance reaches zero)
const closed = await stripe.treasury.financialAccounts.update(
  'fa_xxx',
  {
    platform_restrictions: {
      inbound_flows: 'restricted',
      outbound_flows: 'restricted',
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

> **Note:** Closing is a multi-step process. First restrict all flows, then wait for pending transactions to settle, then contact Stripe to fully close the account.

---

## Platform Restrictions

Platforms can restrict financial account capabilities independently of feature status:

```typescript
// Restrict a financial account from receiving funds
await stripe.treasury.financialAccounts.update(
  'fa_xxx',
  {
    platform_restrictions: {
      inbound_flows: 'restricted',  // 'restricted' | 'unrestricted'
      outbound_flows: 'unrestricted',
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

| Restriction | Effect |
|-------------|--------|
| `inbound_flows: 'restricted'` | Blocks all incoming money (ACH, wire, received credits) |
| `outbound_flows: 'restricted'` | Blocks all outgoing money (payments, transfers) |

---

## Webhooks

| Event | Description |
|-------|-------------|
| `treasury.financial_account.created` | New financial account created |
| `treasury.financial_account.closed` | Account has been closed |
| `treasury.financial_account.features_status_updated` | Feature status changed (pending/active/restricted) |

---

## Common Pitfalls

1. **Features are not instant.** After requesting a feature, it enters `pending` status. The connected account may need to complete onboarding requirements (KYC, business verification) before features activate. Always listen for the `features_status_updated` webhook.

2. **Only USD is supported.** Treasury financial accounts only support `usd` currency. Passing other currencies will fail.

3. **Connected account capabilities must match.** If you request `card_issuing` on the financial account, the connected account must also have `card_issuing` capability requested. Mismatches cause the feature to remain in `pending` with `capability_not_requested` status detail.

4. **Balance must be zero to close.** You cannot close an account with any balance (including `inbound_pending` and `outbound_pending`). Wait for all pending transactions to settle first.

5. **Financial accounts belong to connected accounts.** Always pass `{ stripeAccount: 'acct_xxx' }` when making API calls. Forgetting this results in the account being created on the platform, not the connected account.

6. **Feature status can regress.** An `active` feature can become `restricted` if the connected account's verification lapses or requirements become past due. Monitor the webhook continuously.

7. **One financial account per connected account (typical).** While the API allows multiple, most implementations create one financial account per connected account. Multiple accounts add complexity without clear benefit for most use cases.

8. **Expand `features` explicitly.** The features object is not included by default in retrieve calls. Always use `expand: ['features']` when you need to check feature statuses.
