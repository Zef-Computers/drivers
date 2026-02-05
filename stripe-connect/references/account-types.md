# Stripe Connect Account Types

> Standard vs Express vs Custom accounts: creation, capabilities, dashboard access, liability, when to use each, migration between types, and account object fields.

---

## Table of Contents

1. [Overview](#overview)
2. [Standard Accounts](#standard-accounts)
3. [Express Accounts](#express-accounts)
4. [Custom Accounts](#custom-accounts)
5. [Decision Matrix](#decision-matrix)
6. [Account Creation (TypeScript/Node.js)](#account-creation)
7. [Controller Properties (Accounts v2)](#controller-properties)
8. [Account Object Fields](#account-object-fields)
9. [Capabilities Management](#capabilities-management)
10. [Migration Between Types](#migration-between-types)
11. [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Connect offers three account types. **The choice is permanent** -- you cannot change an account's type after creation. Each type represents a different balance of integration effort, platform control, and liability.

The newer Accounts v2 API uses `controller` properties instead of explicit `type` values, but the underlying account behavior maps to the same three categories.

---

## Standard Accounts

Standard accounts maintain a direct relationship with Stripe and can access the full Stripe Dashboard independently.

### Characteristics

| Property | Value |
|----------|-------|
| Dashboard Access | Full Stripe Dashboard |
| Supported Charges | Direct charges only |
| Support Model | Shared (Platform + Stripe) |
| Integration Methods | API or OAuth |
| Fraud/Dispute Liability | Connected account |
| Additional Stripe Fees | None |
| Compliance Updates | Automatic |
| White-label | No |

### Pros

- Lowest integration effort of all account types
- Stripe manages onboarding and identity verification end-to-end
- Connected accounts can process charges autonomously
- Automatic compliance updates when requirements change
- Supports new countries without platform code changes
- Supports both OAuth and API integration methods
- No additional Stripe fees beyond standard processing

### Cons

- Connected account bears fraud and dispute liability for direct charges
- Less platform control over account interactions
- Country selection is permanent and cannot be modified
- Only supports direct charges (no destination charges or SCT)

### When to Use

- SaaS platforms where connected accounts are experienced online businesses
- Platforms where merchants manage their own Stripe experience (e.g., Shopify, Squarespace)
- When you want the lowest integration effort
- When connected accounts should handle their own disputes and fraud

### Creation

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Standard account via type property
const account = await stripe.accounts.create({
  type: 'standard',
  email: 'merchant@example.com',
});

// Standard account via OAuth (see oauth.md for full flow)
// Users connect their existing Stripe account
```

---

## Express Accounts

Express accounts offer a middle ground -- Stripe handles onboarding and compliance, but the platform retains control over charge types and payout settings.

### Characteristics

| Property | Value |
|----------|-------|
| Dashboard Access | Express Dashboard (lighter version) |
| Supported Charges | Direct, Destination, and SCT |
| Support Model | Shared (Platform + Stripe) |
| Integration Methods | API only |
| Fraud/Dispute Liability | Platform |
| Additional Stripe Fees | Yes |
| Compliance Updates | Automatic |
| White-label | Partial |

### Pros

- Quick implementation with Stripe-managed account setup
- Platform can specify multiple charge types programmatically
- Platform controls payout timing and settings
- Automatic compliance updates when regulations change
- Supports new countries without integration changes
- Connected accounts receive an Express Dashboard for basic management
- Widest range of supported charge flows

### Cons

- Platform assumes fraud and dispute liability
- Additional costs compared to Standard accounts
- Country selection is permanent
- No OAuth support -- API integration only

### When to Use

- Marketplaces (e.g., Airbnb, Lyft, DoorDash)
- Any platform architecture that needs destination charges or SCT
- When you want Stripe to handle onboarding but need charge flow flexibility
- When connected accounts need a simplified dashboard

### Creation

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  business_type: 'individual',
  business_profile: {
    product_description: 'Handmade jewelry',
    url: 'https://seller-site.com',
  },
});

console.log(account.id); // acct_xxx
```

---

## Custom Accounts

Custom accounts provide maximum flexibility with complete platform invisibility -- the account holder never interacts directly with Stripe.

### Characteristics

| Property | Value |
|----------|-------|
| Dashboard Access | None (platform-controlled) |
| Supported Charges | Direct, Destination, and SCT |
| Support Model | Platform only |
| Integration Methods | API only |
| Fraud/Dispute Liability | Platform |
| Additional Stripe Fees | Yes |
| Compliance Updates | Manual (platform responsibility) |
| White-label | Full |

### Pros

- Complete control over all customer interactions
- Programmable account settings and payout configurations
- Full white-label capability -- Stripe is invisible to the end user
- Platform determines all information collection methods

### Cons

- Significantly higher integration effort
- Platform bears all fraud and dispute responsibility
- Platform handles all support and communication
- No automatic compliance updates (manual updates required)
- Platform must build custom infrastructure for onboarding and dashboard
- Additional costs compared to Standard

### When to Use

- Platforms with significant engineering resources
- When you need a fully white-labeled experience
- When connected accounts should never see Stripe branding
- When you want complete control over every aspect of the account lifecycle

### Creation

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  email: 'user@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  business_type: 'company',
  business_profile: {
    mcc: '5734', // Computer Software Stores
    product_description: 'Custom software development services',
    url: 'https://business-site.com',
  },
  tos_acceptance: {
    date: Math.floor(Date.now() / 1000),
    ip: '127.0.0.1',
  },
});
```

---

## Decision Matrix

| Factor | Standard | Express | Custom |
|--------|----------|---------|--------|
| Integration Effort | Low | Medium | High |
| Platform Control | Low | Medium | Full |
| Fraud/Dispute Liability | Connected Account | Platform | Platform |
| Compliance Updates | Automatic | Automatic | Manual |
| Dashboard | Full | Express | None |
| Support Responsibility | Shared | Shared | Platform |
| Additional Stripe Fees | No | Yes | Yes |
| OAuth Support | Yes | No | No |
| White-label | No | Partial | Full |
| Charge Types | Direct only | All three | All three |
| Country Selection | Permanent | Permanent | Permanent |

### Quick Decision Guide

```
Do you need full white-label?
  YES -> Custom
  NO  -> Do your connected accounts need the full Stripe Dashboard?
           YES -> Standard
           NO  -> Express (covers most marketplace use cases)
```

---

## Account Creation

### Using Type Property (v1 Legacy)

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Minimal Standard account
const standard = await stripe.accounts.create({
  type: 'standard',
});

// Express with capabilities
const express = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});

// Custom with full details
const custom = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  email: 'user@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  business_type: 'individual',
  individual: {
    first_name: 'Jane',
    last_name: 'Doe',
    email: 'jane@example.com',
  },
  tos_acceptance: {
    date: Math.floor(Date.now() / 1000),
    ip: '127.0.0.1',
  },
});
```

---

## Controller Properties (Accounts v2)

The newer approach uses `controller` properties instead of explicit `type` values. This is the recommended approach for new integrations.

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Equivalent to Express account
const expressEquivalent = await stripe.accounts.create({
  controller: {
    fees: { payer: 'application' },          // Platform pays Stripe fees
    losses: { payments: 'application' },     // Platform bears dispute losses
    stripe_dashboard: { type: 'express' },   // Express Dashboard access
  },
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  country: 'US',
  email: 'seller@example.com',
});

// Equivalent to Custom account
const customEquivalent = await stripe.accounts.create({
  controller: {
    fees: { payer: 'application' },
    losses: { payments: 'application' },
    stripe_dashboard: { type: 'none' },      // No Dashboard access
  },
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
  country: 'US',
  email: 'user@example.com',
});

// Equivalent to Standard account
const standardEquivalent = await stripe.accounts.create({
  controller: {
    fees: { payer: 'account' },              // Account pays its own fees
    losses: { payments: 'stripe' },          // Stripe handles losses
    stripe_dashboard: { type: 'full' },      // Full Dashboard
  },
});
```

### Controller Property Mapping

| Controller Setting | Standard | Express | Custom |
|-------------------|----------|---------|--------|
| `fees.payer` | `account` | `application` | `application` |
| `losses.payments` | `stripe` | `application` | `application` |
| `stripe_dashboard.type` | `full` | `express` | `none` |

---

## Account Object Fields

The `Account` object returned by the API contains the following key fields:

```typescript
interface StripeAccount {
  id: string;                    // e.g., "acct_xxx"
  object: 'account';
  type: 'standard' | 'express' | 'custom';

  // Status booleans
  charges_enabled: boolean;      // Can the account accept charges?
  payouts_enabled: boolean;      // Can the account receive payouts?
  details_submitted: boolean;    // Has the account submitted onboarding info?

  // Business information
  business_type: 'individual' | 'company' | 'non_profit' | 'government_entity';
  business_profile: {
    mcc: string;                 // Merchant Category Code
    name: string;
    product_description: string;
    support_address: Stripe.Address;
    support_email: string;
    support_phone: string;
    support_url: string;
    url: string;
  };

  // Capabilities
  capabilities: {
    card_payments: 'active' | 'inactive' | 'pending';
    transfers: 'active' | 'inactive' | 'pending';
    // ... other capabilities
  };

  // Verification requirements
  requirements: {
    currently_due: string[];     // Must provide soon
    eventually_due: string[];    // Will be needed as volume grows
    past_due: string[];          // Overdue -- functionality may be disabled
    pending_verification: string[]; // Submitted but not yet verified
    current_deadline: number | null; // Unix timestamp
    disabled_reason: string | null;
    errors: Array<{
      code: string;
      reason: string;
      requirement: string;
    }>;
  };

  // Contact
  email: string;
  country: string;

  // Settings
  settings: {
    branding: {
      icon: string;
      logo: string;
      primary_color: string;
      secondary_color: string;
    };
    payouts: {
      schedule: {
        delay_days: number;
        interval: 'manual' | 'daily' | 'weekly' | 'monthly';
        weekly_anchor?: string;
        monthly_anchor?: number;
      };
    };
    payments: {
      statement_descriptor: string;
      statement_descriptor_prefix: string;
    };
  };

  // Controller (v2)
  controller: {
    fees: { payer: 'application' | 'account' };
    losses: { payments: 'application' | 'stripe' };
    stripe_dashboard: { type: 'full' | 'express' | 'none' };
    is_controller: boolean;
    type: 'application' | 'account';
  };

  // Metadata
  metadata: Record<string, string>;
  created: number;               // Unix timestamp
}
```

### Retrieving and Checking Account Status

```typescript
const account = await stripe.accounts.retrieve('acct_xxx');

// Check if the account is fully onboarded and operational
const isOperational =
  account.charges_enabled &&
  account.payouts_enabled &&
  (account.requirements?.currently_due?.length === 0);

// Check specific capability status
const canAcceptCards = account.capabilities?.card_payments === 'active';
const canReceiveTransfers = account.capabilities?.transfers === 'active';

// Check what info is still needed
if (account.requirements?.currently_due?.length > 0) {
  console.log('Missing requirements:', account.requirements.currently_due);
  // e.g., ['individual.verification.document', 'external_account']
}

// Check for verification errors
if (account.requirements?.errors?.length > 0) {
  for (const error of account.requirements.errors) {
    console.log(`Error on ${error.requirement}: ${error.reason} (${error.code})`);
  }
}
```

### Updating Account Information

```typescript
// Update business profile
await stripe.accounts.update('acct_xxx', {
  business_profile: {
    url: 'https://updated-site.com',
    product_description: 'Updated product description',
  },
});

// Update statement descriptor
await stripe.accounts.update('acct_xxx', {
  settings: {
    payments: {
      statement_descriptor: 'MYPLATFORM*SELLER',
    },
  },
});

// Update branding
await stripe.accounts.update('acct_xxx', {
  settings: {
    branding: {
      primary_color: '#663399',
      secondary_color: '#4BB543',
    },
  },
});

// Store custom metadata
await stripe.accounts.update('acct_xxx', {
  metadata: {
    platform_user_id: 'usr_12345',
    tier: 'premium',
  },
});
```

---

## Capabilities Management

### Requesting Capabilities at Creation

```typescript
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
    us_bank_account_ach_payments: { requested: true },
  },
});
```

### Adding Capabilities to Existing Account

```typescript
// Request a new capability
await stripe.accounts.updateCapability(
  'acct_xxx',
  'us_bank_account_ach_payments',
  { requested: true }
);

// List all capabilities
const capabilities = await stripe.accounts.listCapabilities('acct_xxx');
for (const cap of capabilities.data) {
  console.log(`${cap.id}: ${cap.status}`);
  // e.g., "card_payments: active", "transfers: pending"
}
```

### Key Capability Rules

1. **Always request `card_payments` and `transfers` together** -- if either becomes inactive, both are disabled.
2. **Some capabilities are permanent** and cannot be removed after activation.
3. **Test mode may not enforce capability requirements** -- always test in production before launch.
4. **Request only necessary capabilities** to reduce onboarding friction (fewer requirements to collect).
5. **40+ payment method capabilities** are available (e.g., `sepa_debit_payments`, `klarna_payments`, `us_bank_account_ach_payments`).

### Primary Capabilities

| Capability | Purpose |
|-----------|---------|
| `transfers` | Receive funds from platform |
| `card_payments` | Process card and ACH transactions directly |
| `tax_reporting_us_1099_misc` | 1099-MISC tax reporting |
| `tax_reporting_us_1099_k` | 1099-K tax reporting |
| `us_bank_account_ach_payments` | ACH Direct Debit |
| `sepa_debit_payments` | SEPA Direct Debit |
| `klarna_payments` | Klarna payments |

---

## Migration Between Types

### Type Immutability

**Account type cannot be changed after creation.** If you need to change a connected account's type, you must:

1. Create a new account with the desired type
2. Migrate any relevant data (customers, subscriptions) to the new account
3. Update your platform's references to point to the new account ID
4. Deauthorize or delete the old account

### v1 to Controller Properties Migration

Existing platforms can migrate to the controller properties model without disrupting existing accounts:

```typescript
// Existing accounts continue to work as-is
// New accounts can use controller properties
const newAccount = await stripe.accounts.create({
  controller: {
    fees: { payer: 'application' },
    losses: { payments: 'application' },
    stripe_dashboard: { type: 'express' },
  },
  // ...
});
```

### Standard to Express/Custom

There is no direct migration path. If connected accounts are on Standard and you need Express/Custom features:

1. New accounts are created as Express/Custom
2. Existing Standard accounts remain as-is (they continue to work)
3. You can encourage existing users to reconnect under a new account type

---

## Common Pitfalls

### 1. Choosing the Wrong Type

**Problem:** Account type cannot be changed after creation. Choosing wrong locks you in.

**Solution:** Default to Express for most marketplace scenarios. Only use Standard if connected accounts are sophisticated merchants, and Custom only if you have significant engineering resources for a white-label experience.

### 2. Not Requesting Both card_payments and transfers

**Problem:** Requesting one without the other causes both to be disabled when either becomes inactive.

**Solution:** Always request both together:

```typescript
capabilities: {
  card_payments: { requested: true },
  transfers: { requested: true },
}
```

### 3. Assuming Country Can Change

**Problem:** Country selection is permanent at account creation.

**Solution:** Confirm the connected account's country before creating the account. Do not default to your platform's country.

### 4. Over-Requesting Capabilities

**Problem:** More capabilities means more verification requirements, leading to higher onboarding friction and drop-off.

**Solution:** Request only the capabilities you actually need. Add more later as needed via `updateCapability`.

### 5. Ignoring the Controller Properties Model

**Problem:** Using the legacy `type` property when the `controller` model offers more flexibility.

**Solution:** For new integrations, prefer the `controller` properties approach. It provides clearer semantics about fee payer, loss liability, and dashboard access.

### 6. Not Handling Deauthorization

**Problem:** Standard accounts can disconnect from your platform at any time via their Stripe Dashboard.

**Solution:** Listen for the `account.application.deauthorized` webhook and clean up local references:

```typescript
// In your webhook handler
case 'account.application.deauthorized': {
  const accountId = event.account;
  await removeConnectedAccountFromPlatform(accountId);
  break;
}
```

### 7. Test Mode Capability Differences

**Problem:** Test mode may not enforce capability requirements, leading to a false sense of security.

**Solution:** Always do a full onboarding test in live mode before launching. Some verification steps only trigger in live mode.
