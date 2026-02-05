# Stripe Connect Payouts

> Connected account payout schedules, instant payouts, manual payouts, payout speed, cross-border payouts, and payout failures.

---

## Table of Contents

1. [Overview](#overview)
2. [Automatic Payouts](#automatic-payouts)
3. [Manual Payouts](#manual-payouts)
4. [Instant Payouts](#instant-payouts)
5. [Payout Schedules](#payout-schedules)
6. [Cross-Border Payouts](#cross-border-payouts)
7. [Payout Failures](#payout-failures)
8. [External Account Management](#external-account-management)
9. [Monitoring Payouts](#monitoring-payouts)
10. [Payout Object Reference](#payout-object-reference)
11. [Common Pitfalls](#common-pitfalls)

---

## Overview

Payouts move funds from a connected account's Stripe balance to their external bank account or debit card. Platforms can configure payout behavior based on the account type and business requirements.

### Payout Methods

| Method | Description | Speed | Fee |
|--------|-------------|-------|-----|
| Automatic | Scheduled frequency (daily, weekly, monthly) | 1-7+ business days | None |
| Manual | Platform-initiated via API | 1-7+ business days | None |
| Instant | Immediate settlement to debit card or bank | ~30 minutes | 1% of payout amount |

### Configuration by Account Type

| Dashboard Access | External Account | Payout Scheduling |
|-----------------|------------------|-------------------|
| Full (Standard) | Account holder manages | Account holder manages |
| Express | Account holder manages | Platform configures via Platform Controls |
| None (Custom) | Platform manages | Platform manages |

---

## Automatic Payouts

By default, Stripe automatically pays out connected account balances on a daily rolling basis.

### Configure Automatic Payouts

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Daily payouts with 7-day delay
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'daily',
        delay_days: 7,
      },
    },
  },
});

// Weekly payouts on Fridays
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'weekly',
        weekly_anchor: 'friday',
        delay_days: 7,
      },
    },
  },
});

// Monthly payouts on the 1st
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'monthly',
        monthly_anchor: 1,
        delay_days: 7,
      },
    },
  },
});
```

### Using Balance Settings API (Newer Approach)

```typescript
const balanceSettings = await stripe.balanceSettings.update(
  {
    payments: {
      payouts: {
        schedule: {
          interval: 'daily',
          delay_days: 7,
        },
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Manual Payouts

Disable automatic payouts and control exactly when connected accounts receive funds.

### Enable Manual Payouts

```typescript
// Disable automatic payouts
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'manual',
      },
    },
  },
});

// Or via Balance Settings API
const balanceSettings = await stripe.balanceSettings.update(
  {
    payments: {
      payouts: {
        schedule: { interval: 'manual' },
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Create a Manual Payout

```typescript
// Check available balance first
const balance = await stripe.balance.retrieve({
  stripeAccount: 'acct_xxx',
});

const availableAmount = balance.available[0]?.amount || 0;
console.log(`Available balance: ${availableAmount} ${balance.available[0]?.currency}`);

// Create manual payout
if (availableAmount > 0) {
  const payout = await stripe.payouts.create(
    {
      amount: availableAmount,  // Payout full available balance
      currency: 'usd',
    },
    { stripeAccount: 'acct_xxx' }
  );

  console.log(`Payout ${payout.id}: ${payout.amount} ${payout.currency}`);
  console.log(`Status: ${payout.status}`);
  console.log(`Arrival date: ${new Date(payout.arrival_date * 1000)}`);
}
```

### Payout by Source Type

```typescript
// Pay out only funds from bank account sources
const payout = await stripe.payouts.create(
  {
    amount: 24784,
    currency: 'usd',
    source_type: 'bank_account',  // 'card' | 'bank_account' | 'fpx'
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Holding Period Requirements

Funds can be held in a connected account's balance before payout. Maximum holding periods vary by country:

| Country | Maximum Hold |
|---------|-------------|
| United States | 2 years |
| Thailand | 10 days |
| All other countries | 90 days |

---

## Instant Payouts

Offer connected accounts immediate access to their funds. Most transfers reach bank accounts within 30 minutes.

### Availability

Instant Payouts are available in: AE, AU, CA, EU, GB, MY, NO, NZ, SG, and US.

### Eligibility Requirements

- Both platform and connected account must be in supported countries
- Connected account must use full terms of service onboarding
- Payouts must be in the account's local currency
- External account must support instant payouts

### Check Eligibility

```typescript
// Check if external account supports instant payouts
const externalAccounts = await stripe.accounts.listExternalAccounts(
  'acct_xxx',
  { object: 'bank_account' }
);

for (const account of externalAccounts.data) {
  const bankAccount = account as Stripe.BankAccount;
  if (bankAccount.available_payout_methods?.includes('instant')) {
    console.log(`${bankAccount.id} supports instant payouts`);
  }
}
```

### Create Instant Payout

```typescript
// Step 1: Check available balance for instant payouts
const balance = await stripe.balance.retrieve(
  { expand: ['instant_available.net_available'] },
  { stripeAccount: 'acct_xxx' }
);

const instantAvailable = balance.instant_available?.[0]?.amount || 0;
console.log(`Instant available: ${instantAvailable}`);

// Step 2: Create instant payout
if (instantAvailable > 0) {
  const payout = await stripe.payouts.create(
    {
      amount: instantAvailable,
      currency: 'usd',
      method: 'instant',                    // Key: specify instant method
      destination: 'ba_xxx',                // Specific external account
    },
    { stripeAccount: 'acct_xxx' }
  );

  console.log(`Instant payout ${payout.id}: ${payout.status}`);
}
```

### Instant Payout Fees

Stripe charges platforms a **1% fee** for all Instant Payouts.

### Transaction Limits

| Currency | Minimum | Maximum |
|----------|---------|---------|
| USD | $0.50 | $9,999 |
| EUR | 0.40 | 9,999 |
| GBP | 0.40 | 9,999 |
| CAD | $0.60 | $9,999 CAD |

Other supported currencies (CZK, DKK, HUF, NOK, PLN, RON, SEK, NZD, MYR, AED) have corresponding limits with $9,999 maximums.

### Monetizing Instant Payouts

#### Application Fee Method (Recommended)

```typescript
// Configure via Platform Pricing Tool in Stripe Dashboard
// Then create instant payout -- fee is automatically applied

const balance = await stripe.balance.retrieve(
  { expand: ['instant_available.net_available'] },
  { stripeAccount: 'acct_xxx' }
);

// net_available already accounts for platform application fees
const netAvailable = balance.instant_available?.[0]?.net_available?.[0]?.amount || 0;

const payout = await stripe.payouts.create(
  {
    amount: netAvailable,    // Use net amount (after platform fee)
    currency: 'usd',
    method: 'instant',
  },
  { stripeAccount: 'acct_xxx' }
);
```

#### Account Debit Method

```typescript
// Transfer fee from connected account to platform
const transfer = await stripe.transfers.create({
  amount: 100,  // $1.00 instant payout fee
  currency: 'usd',
  destination: 'acct_platform',  // Your platform account
  source_transaction: undefined,
});
// Note: Requires legal consent from connected account
// Both accounts must be in same region
```

### Embedded Components for Instant Payouts

```typescript
// Server: Create Account Session with instant payouts enabled
const accountSession = await stripe.accountSessions.create({
  account: 'acct_xxx',
  components: {
    payouts: {
      enabled: true,
      features: {
        instant_payouts: true,
      },
    },
    balances: {
      enabled: true,
      features: {
        instant_payouts: true,
      },
    },
  },
});
```

### Daily Volume Limits

Each platform has a daily maximum across all connected accounts. Limits reset at midnight US Central Time. If the limit is reached, new instant payouts are blocked until the next reset.

---

## Payout Schedules

### Schedule Options

| Interval | Description | Additional Parameters |
|----------|-------------|----------------------|
| `manual` | No automatic payouts; use Payouts API | None |
| `daily` | Automatic payout N days after charge | `delay_days` |
| `weekly` | At least once weekly | `weekly_anchor` (e.g., `monday`) |
| `monthly` | At least once monthly | `monthly_anchor` (1-31) |

### Delay Days

```typescript
// Standard delay
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'daily',
        delay_days: 7,     // 7 days after charge
      },
    },
  },
});

// Override delay (up to 31 days)
// Only available for platforms owning fraud and dispute liability
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      schedule: {
        interval: 'daily',
        delay_days: 14,
      },
    },
  },
});
```

**Notes on delay_days:**
- Editable only for platforms owning fraud and dispute liability (Express/Custom)
- Can override up to 31 days
- Calculation varies by country (business days vs. calendar days)

### Minimum Balance Threshold

```typescript
// Only pay out when balance exceeds threshold
// Use the minimum_balance_by_currency setting
await stripe.accounts.update('acct_xxx', {
  settings: {
    payouts: {
      // Hold a minimum balance before triggering payouts
      // Implementation depends on platform controls
    },
  },
});
```

---

## Cross-Border Payouts

### Supported Regions

Cross-border payouts are supported between:
- United States
- United Kingdom
- EEA (European Economic Area)
- Canada
- Switzerland

A platform in one region can transfer funds to connected accounts in any of the other supported regions.

### Pricing

- **0.25% fee** per cross-border payout for regulatory and processing costs
- **Fee waived** for transfers between UK and EEA, or within EEA

### Requirements

- Connected accounts must use the **Full service agreement**
- Supported fund flows:
  - Separate charges and transfers (without `on_behalf_of`)
  - Top-ups and transfers
  - Destination charges (without `on_behalf_of`)

### Configuration

```typescript
// Create connected account in a different country
const account = await stripe.accounts.create({
  type: 'express',
  country: 'GB',                              // UK-based connected account
  email: 'uk-seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});

// Transfer from US platform to UK connected account
const transfer = await stripe.transfers.create({
  amount: 5000,
  currency: 'gbp',
  destination: account.id,
  transfer_group: 'ORDER_CROSS_BORDER',
});
// 0.25% cross-border fee applies
```

### Multi-Currency Settlement

Connected accounts can settle funds and pay out to banks in certain non-primary currencies. Stripe may charge additional fees for multi-currency settlement.

---

## Payout Failures

### Why Payouts Fail

Common reasons include:
- Invalid bank account details (wrong routing/account number)
- Closed bank account
- Insufficient balance (rare -- Stripe prevents this)
- Bank rejection (compliance, fraud concerns)
- Currency mismatch

### Handling Failures

```typescript
// Webhook handler for payout failures
app.post('/webhooks/connect', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'] as string,
    process.env.CONNECT_WEBHOOK_SECRET!,
  );

  if (event.type === 'payout.failed') {
    const payout = event.data.object as Stripe.Payout;
    const connectedAccountId = event.account;

    console.log(`Payout ${payout.id} failed for ${connectedAccountId}`);
    console.log(`Failure code: ${payout.failure_code}`);
    console.log(`Failure message: ${payout.failure_message}`);

    // The external account is automatically disabled
    // Prompt the connected account to update their bank information
    await notifyPayoutFailure(connectedAccountId!, payout);
  }

  res.json({ received: true });
});
```

### Payout Failure Codes

| Code | Description |
|------|-------------|
| `account_closed` | Bank account has been closed |
| `account_frozen` | Bank account has been frozen |
| `bank_account_restricted` | Bank account has restrictions |
| `bank_ownership_changed` | Bank account ownership has changed |
| `could_not_process` | Bank could not process the payout |
| `debit_not_authorized` | Debit not authorized by account holder |
| `declined` | Payout was declined by the bank |
| `incorrect_account_holder_name` | Account holder name doesn't match |
| `insufficient_funds` | Insufficient funds in the Stripe balance |
| `invalid_account_number` | Invalid bank account number |
| `invalid_currency` | Currency not supported by the bank account |
| `no_account` | Bank account does not exist |
| `unsupported_card` | Card doesn't support this type of payout |

### Recovery After Failure

```typescript
async function handlePayoutFailure(
  connectedAccountId: string,
  failedPayout: Stripe.Payout,
) {
  // 1. Log the failure
  console.log(`Payout failed: ${failedPayout.failure_code}`);

  // 2. The external account is automatically disabled
  // List external accounts to find the disabled one
  const externalAccounts = await stripe.accounts.listExternalAccounts(
    connectedAccountId,
    { object: 'bank_account' }
  );

  // 3. Notify user to update their bank information
  // Generate onboarding link for updating bank info
  const accountLink = await stripe.accountLinks.create({
    account: connectedAccountId,
    refresh_url: `https://platform.example.com/update-bank/refresh?account=${connectedAccountId}`,
    return_url: `https://platform.example.com/update-bank/complete?account=${connectedAccountId}`,
    type: 'account_update',
  });

  // 4. Send notification with link
  await sendNotification(connectedAccountId, {
    type: 'payout_failure',
    failureCode: failedPayout.failure_code,
    updateUrl: accountLink.url,
  });

  // 5. After user updates bank info, retry payout
  // Stripe will automatically retry on the next scheduled payout
  // Or manually trigger:
  // await stripe.payouts.create(
  //   { amount: failedPayout.amount, currency: failedPayout.currency },
  //   { stripeAccount: connectedAccountId }
  // );
}
```

---

## External Account Management

### Add Bank Account

```typescript
// Add a bank account to a connected account
const bankAccount = await stripe.accounts.createExternalAccount(
  'acct_xxx',
  {
    external_account: {
      object: 'bank_account',
      country: 'US',
      currency: 'usd',
      routing_number: '110000000',
      account_number: '000123456789',
      account_holder_name: 'Jane Doe',
      account_holder_type: 'individual',
    },
  }
);
```

### Add Debit Card (for Instant Payouts)

```typescript
// Add a debit card for instant payouts
const card = await stripe.accounts.createExternalAccount(
  'acct_xxx',
  {
    external_account: 'tok_visa_debit',  // Token from Stripe.js
  }
);
```

### List External Accounts

```typescript
const bankAccounts = await stripe.accounts.listExternalAccounts(
  'acct_xxx',
  { object: 'bank_account', limit: 10 }
);

for (const ba of bankAccounts.data) {
  const bankAccount = ba as Stripe.BankAccount;
  console.log(`${bankAccount.id}: ${bankAccount.bank_name} ****${bankAccount.last4}`);
  console.log(`  Status: ${bankAccount.status}`);
  console.log(`  Default: ${bankAccount.default_for_currency}`);
  console.log(`  Instant: ${bankAccount.available_payout_methods?.includes('instant')}`);
}
```

### Set Default External Account

```typescript
// Make a specific bank account the default for payouts
await stripe.accounts.updateExternalAccount(
  'acct_xxx',
  'ba_xxx',
  { default_for_currency: true }
);
```

---

## Monitoring Payouts

### Webhook Events

| Event | Description |
|-------|-------------|
| `payout.created` | Payout initiated |
| `payout.updated` | Payout status changed |
| `payout.paid` | Payout delivered to bank account |
| `payout.failed` | Payout failed (check `failure_code`) |
| `payout.canceled` | Payout was canceled |
| `payout.reconciliation_completed` | Payout reconciliation finished |

### Complete Webhook Handler

```typescript
switch (event.type) {
  case 'payout.created': {
    const payout = event.data.object as Stripe.Payout;
    console.log(`Payout ${payout.id} created for ${event.account}`);
    console.log(`  Amount: ${payout.amount} ${payout.currency}`);
    console.log(`  Method: ${payout.method}`);
    console.log(`  Expected arrival: ${new Date(payout.arrival_date * 1000)}`);
    break;
  }

  case 'payout.paid': {
    const payout = event.data.object as Stripe.Payout;
    console.log(`Payout ${payout.id} delivered to ${event.account}`);
    await markPayoutDelivered(event.account!, payout.id);
    break;
  }

  case 'payout.failed': {
    const payout = event.data.object as Stripe.Payout;
    console.log(`Payout ${payout.id} failed: ${payout.failure_code}`);
    await handlePayoutFailure(event.account!, payout);
    break;
  }

  case 'payout.canceled': {
    const payout = event.data.object as Stripe.Payout;
    console.log(`Payout ${payout.id} canceled for ${event.account}`);
    break;
  }
}
```

### List Payouts Programmatically

```typescript
// List recent payouts for a connected account
const payouts = await stripe.payouts.list(
  {
    limit: 25,
    status: 'paid',
    created: {
      gte: Math.floor(new Date('2026-01-01').getTime() / 1000),
    },
  },
  { stripeAccount: 'acct_xxx' }
);

for (const payout of payouts.data) {
  console.log(`${payout.id}: ${payout.amount} ${payout.currency}`);
  console.log(`  Status: ${payout.status}`);
  console.log(`  Method: ${payout.method}`);
  console.log(`  Arrival: ${new Date(payout.arrival_date * 1000)}`);
}
```

---

## Payout Object Reference

```typescript
interface StripePayout {
  id: string;                     // "po_xxx"
  object: 'payout';
  amount: number;                 // Amount in smallest currency unit
  arrival_date: number;           // Unix timestamp of expected arrival
  automatic: boolean;             // Whether auto-triggered
  balance_transaction: string;    // Balance transaction ID
  created: number;                // Unix timestamp
  currency: string;               // Three-letter ISO code
  description: string;            // Auto-generated description
  destination: string;            // External account ID
  failure_balance_transaction: string | null;
  failure_code: string | null;    // Reason for failure
  failure_message: string | null; // Human-readable failure message
  livemode: boolean;
  method: 'standard' | 'instant';
  original_payout: string | null; // For reversed payouts
  reconciliation_status: 'completed' | 'in_progress' | 'not_applicable';
  reversed_by: string | null;     // Reversal payout ID
  source_type: 'card' | 'bank_account' | 'fpx';
  statement_descriptor: string;
  status: 'paid' | 'pending' | 'in_transit' | 'canceled' | 'failed';
  type: 'bank_account' | 'card';
}
```

---

## Common Pitfalls

### 1. Not Handling Payout Failures

**Problem:** Payout fails silently, the external account is disabled, and no one is notified.

**Solution:** Always listen for `payout.failed` webhooks and implement a recovery flow that notifies the connected account and provides a way to update their bank information.

### 2. Forgetting Holding Period Limits

**Problem:** Holding funds too long violates country-specific regulations.

**Solution:** Be aware of maximum holding periods:
- US: 2 years
- Thailand: 10 days
- Most other countries: 90 days

### 3. Instant Payout Eligibility Assumptions

**Problem:** Assuming all connected accounts and external accounts support instant payouts.

**Solution:** Always check `available_payout_methods` on the external account before attempting an instant payout:

```typescript
if (!bankAccount.available_payout_methods?.includes('instant')) {
  console.log('This account does not support instant payouts');
}
```

### 4. Not Checking Balance Before Manual Payout

**Problem:** Creating a manual payout for more than the available balance.

**Solution:** Always retrieve the balance first:

```typescript
const balance = await stripe.balance.retrieve({ stripeAccount: 'acct_xxx' });
const available = balance.available[0]?.amount || 0;
```

### 5. Cross-Border Fee Surprises

**Problem:** Not accounting for the 0.25% cross-border payout fee.

**Solution:** Factor in cross-border fees when calculating connected account payouts. UK-to-EEA and intra-EEA transfers are exempt.

### 6. Payout Speed Expectations

**Problem:** Telling users payouts arrive immediately when they actually take 1-7 business days.

**Solution:** Set accurate expectations. Standard payouts take 1-7+ business days depending on the country. Instant payouts typically arrive within 30 minutes but can occasionally take longer.

### 7. External Account Disabled After Failure

**Problem:** After a payout failure, the external account is automatically disabled. Future payouts fail until the account is updated.

**Solution:** Detect disabled external accounts and prompt users to update or add new banking information:

```typescript
const externalAccounts = await stripe.accounts.listExternalAccounts(
  'acct_xxx',
  { object: 'bank_account' }
);

for (const ea of externalAccounts.data) {
  if ((ea as Stripe.BankAccount).status === 'errored') {
    // Prompt user to update this account
  }
}
```
