# Stripe Connect Compliance

> KYC requirements by country, identity verification, 1099 tax reporting, cross-border considerations, and required fields by capability.

---

## Table of Contents

1. [Overview](#overview)
2. [KYC Requirements](#kyc-requirements)
3. [Identity Verification](#identity-verification)
4. [Verification Requirements by Country](#verification-requirements-by-country)
5. [Required Fields by Capability](#required-fields-by-capability)
6. [Requirements Object Reference](#requirements-object-reference)
7. [1099 Tax Reporting (US)](#1099-tax-reporting-us)
8. [Cross-Border Considerations](#cross-border-considerations)
9. [Document Upload API](#document-upload-api)
10. [Handling Verification Failures](#handling-verification-failures)
11. [Monitoring Compliance Status](#monitoring-compliance-status)
12. [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Connect platforms must ensure connected accounts comply with Know Your Customer (KYC) regulations, tax reporting requirements, and cross-border rules. The level of compliance responsibility depends on the account type:

| Responsibility | Standard | Express | Custom |
|---------------|----------|---------|--------|
| KYC collection | Stripe | Stripe | Platform or Stripe (with hosted/embedded) |
| Compliance updates | Automatic | Automatic | **Manual** (platform responsibility) |
| Tax form filing | Stripe (if applicable) | Platform or Stripe | Platform |
| Identity verification | Stripe | Stripe | Platform or Stripe |
| Support for requirements | Stripe | Shared | Platform |

**Critical:** Platforms should not rely solely on Stripe's verification to meet independent legal KYC obligations. Stripe's verification satisfies Stripe's requirements, but platforms may have additional regulatory obligations.

---

## KYC Requirements

### What Is KYC?

Know Your Customer (KYC) is the process of verifying the identity and legitimacy of connected accounts. It includes:

1. **Identity verification** -- Confirming the person is who they claim to be
2. **Business verification** -- Confirming the business is legitimate
3. **Beneficial owner verification** -- Identifying individuals who own 25%+ of the business
4. **Address verification** -- Confirming physical location
5. **Tax information** -- Collecting tax IDs for reporting

### Requirement Tiers

Stripe uses a progressive verification approach:

| Tier | Field | Description |
|------|-------|-------------|
| `eventually_due` | Forward-looking | Will be needed as volume grows or regulations require |
| `currently_due` | Urgent | Must be provided soon; deadline in `current_deadline` |
| `past_due` | Overdue | Functionality may be disabled until provided |
| `pending_verification` | Submitted | Provided but not yet verified by Stripe |

### Checking Requirements

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

async function checkRequirements(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);
  const reqs = account.requirements;

  if (!reqs) {
    console.log('No requirements object -- account may be Standard');
    return;
  }

  console.log('=== Requirement Status ===');
  console.log(`Currently due: ${reqs.currently_due?.length || 0} items`);
  reqs.currently_due?.forEach((r) => console.log(`  - ${r}`));

  console.log(`Eventually due: ${reqs.eventually_due?.length || 0} items`);
  reqs.eventually_due?.forEach((r) => console.log(`  - ${r}`));

  console.log(`Past due: ${reqs.past_due?.length || 0} items`);
  reqs.past_due?.forEach((r) => console.log(`  - ${r}`));

  console.log(`Pending verification: ${reqs.pending_verification?.length || 0} items`);
  reqs.pending_verification?.forEach((r) => console.log(`  - ${r}`));

  if (reqs.current_deadline) {
    console.log(`Deadline: ${new Date(reqs.current_deadline * 1000).toISOString()}`);
  }

  if (reqs.disabled_reason) {
    console.log(`Disabled reason: ${reqs.disabled_reason}`);
  }

  if (reqs.errors?.length) {
    console.log('Verification errors:');
    reqs.errors.forEach((e) => {
      console.log(`  - ${e.requirement}: ${e.reason} (${e.code})`);
    });
  }

  return {
    isFullyVerified:
      (reqs.currently_due?.length === 0) &&
      (reqs.past_due?.length === 0) &&
      (reqs.pending_verification?.length === 0),
    needsAction: (reqs.currently_due?.length || 0) > 0 || (reqs.past_due?.length || 0) > 0,
  };
}
```

---

## Identity Verification

### How Stripe Verifies Identities

1. **Data matching** -- Stripe attempts to verify keyed-in information (name, DOB, address, ID number) against external databases
2. **Document verification** -- If data matching fails, Stripe requests a government-issued ID
3. **Proof of liveness** -- In some regions (e.g., Canada), Stripe may request a selfie via Stripe Identity
4. **Address verification** -- A proof of address document may be required

### Verification Document Types

| Type | Examples |
|------|---------|
| Government-issued ID | Passport, driver's license, national ID card |
| Proof of address | Utility bill, bank statement, government correspondence |
| Business registration | Articles of incorporation, business license, trade license |
| Tax document | EIN letter, VAT registration certificate |

### Up-Front vs. Incremental Verification

```typescript
// Up-front: Collect all requirements immediately
// Longer initial onboarding, no future interruption
const accountLink = await stripe.accountLinks.create({
  account: 'acct_xxx',
  refresh_url: 'https://example.com/refresh',
  return_url: 'https://example.com/return',
  type: 'account_onboarding',
  collection_options: {
    fields: 'eventually_due',
  },
});

// Incremental: Collect minimum initially
// Shorter onboarding, possible future requirements
const accountLink2 = await stripe.accountLinks.create({
  account: 'acct_xxx',
  refresh_url: 'https://example.com/refresh',
  return_url: 'https://example.com/return',
  type: 'account_onboarding',
  collection_options: {
    fields: 'currently_due',
  },
});
```

### Including Future Requirements

```typescript
// Embedded onboarding: also collect upcoming regulation changes
const accountSession = await stripe.accountSessions.create({
  account: 'acct_xxx',
  components: {
    account_onboarding: {
      enabled: true,
      features: {
        // future_requirements collection
      },
    },
  },
});
```

---

## Verification Requirements by Country

Requirements vary significantly by country. Below are key patterns.

### United States

**Individual Business:**

| Field | When Required |
|-------|--------------|
| `individual.first_name` | Always |
| `individual.last_name` | Always |
| `individual.dob.day/month/year` | Always |
| `individual.address.line1/city/state/postal_code` | Always |
| `individual.ssn_last_4` | At low volume |
| `individual.id_number` (full SSN) | At higher volume thresholds |
| `individual.email` | Always |
| `individual.phone` | Always |
| `external_account` (bank account) | For payouts |
| `business_profile.url` or `business_profile.product_description` | Always |

**Company Business:**

| Field | When Required |
|-------|--------------|
| `company.name` | Always |
| `company.tax_id` (EIN) | Always |
| `company.address.line1/city/state/postal_code` | Always |
| `company.phone` | Always |
| Representative: `person.first_name/last_name/dob/address/ssn_last_4` | Always |
| Beneficial owners (25%+ ownership) | Always for corporations |
| `company.owners_provided` = true | After submitting all owners |
| `company.executives_provided` = true | After submitting all executives |

### Canada

**Key Differences:**
- When Stripe cannot verify representatives, "proof of liveness" is required via Stripe Identity (selfie + government ID)
- Directors required for corporations (verified against business registry)
- Beneficial owner data verified against National Registry of Businesses (NRB)
- If not found in NRB, attestation with date, IP address, and user agent required

### European Economic Area (EEA)

**Key Differences:**
- VAT ID may be required depending on the country
- IBAN for bank account (not routing number)
- Directors required for companies
- Stricter beneficial ownership requirements
- Country-specific ID formats accepted

### United Kingdom

**Key Differences:**
- Companies House registration verification
- Sort code + account number for bank accounts
- Directors verified against Companies House records

### Japan

**Key Differences:**
- Both kana and kanji variations required for names, addresses, and company names
- Stripe cannot verify until both language variations are received
- Postal code mandatory for all addresses
- Statement descriptors must be set in kanji, kana, and Latin characters
- Gender field required (male/female)

### UAE (United Arab Emirates)

**Key Differences:**
- Company accounts only (no individual accounts)
- Business types: `sole_establishment`, `free_zone_establishment`, `llc`, `free_zone_llc`
- Trade License required
- Memorandum of Association required for LLC types
- Emirates ID for nationals/residents; passport + residence visa for foreign nationals
- Documents must be renewed within 28 days of expiration or capabilities are disabled
- 5% VAT on Stripe fees unless valid VAT ID is provided

### Providing Information via API (Custom Accounts)

```typescript
// US Individual
await stripe.accounts.update('acct_xxx', {
  business_type: 'individual',
  individual: {
    first_name: 'Jane',
    last_name: 'Doe',
    email: 'jane@example.com',
    phone: '+14155551234',
    dob: { day: 15, month: 6, year: 1990 },
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
    ssn_last_4: '1234',
  },
  business_profile: {
    url: 'https://janes-shop.com',
    mcc: '5947',
  },
});

// US Company with persons
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  business_type: 'company',
  company: {
    name: 'Acme Corp',
    tax_id: '12-3456789',
    address: {
      line1: '456 Market St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94105',
      country: 'US',
    },
    phone: '+14155559876',
  },
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});

// Add representative person
const representative = await stripe.accounts.createPerson(account.id, {
  first_name: 'John',
  last_name: 'Smith',
  email: 'john@acme.com',
  phone: '+14155551111',
  dob: { day: 1, month: 3, year: 1985 },
  address: {
    line1: '456 Market St',
    city: 'San Francisco',
    state: 'CA',
    postal_code: '94105',
    country: 'US',
  },
  ssn_last_4: '5678',
  relationship: {
    representative: true,
    title: 'CEO',
    percent_ownership: 60,
  },
});

// Add beneficial owner (25%+ ownership)
const owner = await stripe.accounts.createPerson(account.id, {
  first_name: 'Alice',
  last_name: 'Johnson',
  email: 'alice@acme.com',
  dob: { day: 22, month: 11, year: 1988 },
  address: {
    line1: '789 Oak St',
    city: 'San Francisco',
    state: 'CA',
    postal_code: '94110',
    country: 'US',
  },
  ssn_last_4: '9012',
  relationship: {
    owner: true,
    percent_ownership: 40,
  },
});

// Mark owners and executives as provided
await stripe.accounts.update(account.id, {
  company: {
    owners_provided: true,
    executives_provided: true,
  },
});
```

---

## Required Fields by Capability

### card_payments Capability

Requires `transfers` to also be requested. Common fields:

| Region | Required Fields |
|--------|----------------|
| US | Name, DOB, Address, SSN (last 4 or full), business profile |
| EU | Name, DOB, Address, bank account (IBAN), business profile |
| UK | Name, DOB, Address, bank details, business profile |
| CA | Name, DOB, Address, SIN (last 3 digits), business profile |

### transfers Capability

Enables receiving funds from the platform. Typically lighter requirements than `card_payments`.

| Region | Required Fields |
|--------|----------------|
| US | Name, DOB, Address, bank account, tax info (at thresholds) |
| EU | Name, DOB, Address, bank account (IBAN) |

### tax_reporting_us_1099_misc Capability

Additional fields for 1099-MISC tax reporting:

| Field | Required |
|-------|----------|
| `individual.ssn_last_4` or `company.tax_id` | Yes |
| `individual.first_name` / `individual.last_name` | Yes (individual) |
| `company.name` | Yes (company) |
| Address (full US address) | Yes |

### tax_reporting_us_1099_k Capability

Additional fields for 1099-K tax reporting:

| Field | Required |
|-------|----------|
| Tax ID (SSN, EIN, or ITIN) | Yes |
| Legal name | Yes |
| Address | Yes |

### Payment Method Capabilities

Most payment method capabilities (e.g., `us_bank_account_ach_payments`, `sepa_debit_payments`) inherit the base requirements of `card_payments` and may add additional fields specific to the payment method.

---

## Requirements Object Reference

```typescript
interface AccountRequirements {
  // Requirements that must be collected now
  currently_due: string[];

  // Requirements that will be needed eventually
  eventually_due: string[];

  // Overdue requirements (may disable functionality)
  past_due: string[];

  // Submitted but not yet verified
  pending_verification: string[];

  // Unix timestamp: when currently_due becomes past_due
  current_deadline: number | null;

  // Why the account is disabled (null if not disabled)
  disabled_reason: string | null;
  // Possible values:
  // 'requirements.past_due'
  // 'requirements.pending_verification'
  // 'listed'
  // 'platform_paused'
  // 'rejected.fraud'
  // 'rejected.listed'
  // 'rejected.terms_of_service'
  // 'rejected.other'
  // 'under_review'
  // 'other'

  // Verification errors
  errors: Array<{
    code: string;
    reason: string;
    requirement: string;  // The field that has the error
  }>;

  // Future requirements (upcoming regulation changes)
  alternatives: Array<{
    alternative_fields_due: string[];
    original_fields_due: string[];
  }>;
}
```

### Common Requirement Field Names

```
individual.first_name
individual.last_name
individual.dob.day
individual.dob.month
individual.dob.year
individual.address.line1
individual.address.city
individual.address.state
individual.address.postal_code
individual.address.country
individual.email
individual.phone
individual.ssn_last_4
individual.id_number                    # Full SSN/SIN/tax ID
individual.verification.document        # Government ID upload
individual.verification.additional_document  # Proof of address

company.name
company.tax_id
company.address.line1
company.address.city
company.address.state
company.address.postal_code
company.phone
company.owners_provided
company.executives_provided
company.verification.document           # Business registration document

external_account                        # Bank account or debit card

business_profile.url
business_profile.product_description
business_profile.mcc

tos_acceptance.date
tos_acceptance.ip

person_xxx.first_name                   # Person-specific requirements
person_xxx.verification.document
```

---

## 1099 Tax Reporting (US)

### When 1099s Are Required

US platforms must file 1099 forms for connected accounts that meet certain thresholds.

### 1099 Form Types

| Form | Purpose | Threshold |
|------|---------|-----------|
| **1099-K** | Payment card transactions | $20,000+ gross volume AND 200+ transactions |
| **1099-MISC** | Miscellaneous payments | $600+ in payments OR $10+ in royalties |
| **1099-NEC** | Non-employee compensation | $600+ in payments |

### Who Files?

| Scenario | Who Files 1099-K? |
|----------|-------------------|
| `controller.fees.payer = 'account'` | **Stripe** files 1099-K |
| `controller.fees.payer = 'application'` | **Platform** is responsible |
| Standard accounts (account pays fees) | **Stripe** files 1099-K |
| Express/Custom (platform pays fees) | **Platform** is responsible |

### Collecting Tax Information

```typescript
// Request tax reporting capability
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
    tax_reporting_us_1099_k: { requested: true },    // For 1099-K
    // OR
    tax_reporting_us_1099_misc: { requested: true },  // For 1099-MISC
  },
});
```

### Required Information for 1099

| Field | Individual | Company |
|-------|-----------|---------|
| Legal name | First + Last name | Company name |
| Tax ID | SSN or ITIN | EIN |
| Address | Full US address | Full US address |
| Business type | N/A | Corporation, LLC, etc. |

### Checking Tax Information Status

```typescript
async function checkTaxInfoStatus(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);
  const requirements = account.requirements;

  // Check if tax-related fields are needed
  const taxFields = (requirements?.currently_due || []).filter((field) =>
    field.includes('tax_id') ||
    field.includes('ssn') ||
    field.includes('id_number')
  );

  if (taxFields.length > 0) {
    console.log('Tax information needed:', taxFields);
  }

  // Check tax reporting capability status
  const capabilities = await stripe.accounts.listCapabilities(accountId);
  const taxCap = capabilities.data.find(
    (c) => c.id === 'tax_reporting_us_1099_k' || c.id === 'tax_reporting_us_1099_misc'
  );

  if (taxCap) {
    console.log(`Tax reporting capability: ${taxCap.status}`);
  }
}
```

---

## Cross-Border Considerations

### Supported Cross-Border Regions

| Platform Region | Can Pay Connected Accounts In |
|----------------|------------------------------|
| United States | US, CA, UK, EEA, CH |
| Canada | US, CA, UK, EEA, CH |
| United Kingdom | US, CA, UK, EEA, CH |
| EEA | US, CA, UK, EEA, CH |
| Switzerland | US, CA, UK, EEA, CH |
| Other regions | Same region only (unless using `on_behalf_of`) |

### Cross-Border Payout Fees

- **0.25% per payout** covers regulatory and processing costs
- **Fee waived** for UK-to-EEA and intra-EEA transfers

### Requirements for Cross-Border

1. **Full service agreement** required for connected accounts
2. **Supported fund flows only**:
   - Separate charges and transfers (without `on_behalf_of`)
   - Top-ups and transfers
   - Destination charges (without `on_behalf_of`)

### Using on_behalf_of for Cross-Region

When `on_behalf_of` is used, the connected account becomes the settlement merchant:

```typescript
// US platform, UK connected account
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'gbp',
  on_behalf_of: 'acct_uk_seller',
  transfer_data: {
    destination: 'acct_uk_seller',
  },
  application_fee_amount: 200,
});
```

This minimizes currency conversions and applies the connected account's local fee structure.

### Currency Considerations

```typescript
// Multi-currency settlement
// Connected accounts can settle in non-primary currencies
// Check supported settlement currencies for each country

const account = await stripe.accounts.retrieve('acct_xxx');
console.log(`Country: ${account.country}`);

// External accounts determine available currencies
const bankAccounts = await stripe.accounts.listExternalAccounts(
  'acct_xxx',
  { object: 'bank_account' }
);

for (const ba of bankAccounts.data) {
  const bankAccount = ba as Stripe.BankAccount;
  console.log(`${bankAccount.currency}: ${bankAccount.bank_name}`);
}
```

---

## Document Upload API

### Upload a Document

```typescript
import Stripe from 'stripe';
import fs from 'fs';
const stripe = new Stripe('sk_test_...');

// Upload identity document
const frontFile = await stripe.files.create({
  purpose: 'identity_document',
  file: {
    data: fs.readFileSync('/path/to/front.jpg'),
    name: 'front.jpg',
    type: 'application/octet-stream',
  },
});

const backFile = await stripe.files.create({
  purpose: 'identity_document',
  file: {
    data: fs.readFileSync('/path/to/back.jpg'),
    name: 'back.jpg',
    type: 'application/octet-stream',
  },
});

// Attach to individual verification
await stripe.accounts.update('acct_xxx', {
  individual: {
    verification: {
      document: {
        front: frontFile.id,
        back: backFile.id,
      },
    },
  },
});
```

### Upload Additional Document (Proof of Address)

```typescript
const addressDoc = await stripe.files.create({
  purpose: 'additional_verification',
  file: {
    data: fs.readFileSync('/path/to/utility-bill.pdf'),
    name: 'utility-bill.pdf',
    type: 'application/octet-stream',
  },
});

await stripe.accounts.update('acct_xxx', {
  individual: {
    verification: {
      additional_document: {
        front: addressDoc.id,
      },
    },
  },
});
```

### Upload Company Document

```typescript
const companyDoc = await stripe.files.create({
  purpose: 'company_registration',
  file: {
    data: fs.readFileSync('/path/to/registration.pdf'),
    name: 'registration.pdf',
    type: 'application/octet-stream',
  },
});

await stripe.accounts.update('acct_xxx', {
  company: {
    verification: {
      document: {
        front: companyDoc.id,
      },
    },
  },
});
```

### File Purpose Values

| Purpose | Description |
|---------|-------------|
| `identity_document` | Government-issued ID (passport, driver's license) |
| `additional_verification` | Proof of address (utility bill, bank statement) |
| `company_registration` | Business registration document |
| `company_license` | Business license |
| `company_memorandum_of_association` | Company formation document |
| `company_tax_id_verification` | Tax ID verification document |

---

## Handling Verification Failures

### Detecting Failures

```typescript
async function handleAccountUpdate(account: Stripe.Account) {
  const errors = account.requirements?.errors || [];

  for (const error of errors) {
    switch (error.code) {
      // Document issues
      case 'verification_document_corrupt':
        console.log(`${error.requirement}: File was corrupted`);
        break;
      case 'verification_document_expired':
        console.log(`${error.requirement}: Document has expired`);
        break;
      case 'verification_document_not_readable':
        console.log(`${error.requirement}: Document not readable`);
        break;
      case 'verification_document_type_not_supported':
        console.log(`${error.requirement}: Wrong document type`);
        break;
      case 'verification_document_name_mismatch':
        console.log(`${error.requirement}: Name on document doesn't match`);
        break;
      case 'verification_document_address_mismatch':
        console.log(`${error.requirement}: Address on document doesn't match`);
        break;
      case 'verification_document_dob_mismatch':
        console.log(`${error.requirement}: DOB on document doesn't match`);
        break;

      // Data issues
      case 'verification_failed_keyed_identity':
        console.log(`${error.requirement}: Could not verify identity with provided info`);
        break;
      case 'verification_failed_keyed_match':
        console.log(`${error.requirement}: Provided info doesn't match records`);
        break;

      // General
      case 'verification_failed_other':
        console.log(`${error.requirement}: General verification failure`);
        break;

      default:
        console.log(`${error.requirement}: ${error.code} - ${error.reason}`);
    }
  }

  // Provide a way for the user to re-submit
  if (errors.length > 0) {
    const accountLink = await stripe.accountLinks.create({
      account: account.id,
      refresh_url: `https://example.com/reverify/refresh?account=${account.id}`,
      return_url: `https://example.com/reverify/complete?account=${account.id}`,
      type: 'account_onboarding',
    });

    return { needsResubmission: true, onboardingUrl: accountLink.url, errors };
  }

  return { needsResubmission: false };
}
```

### Paused Functionality

When requirements are past due, Stripe may pause charges or payouts:

```typescript
async function checkFunctionalityStatus(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);

  const status = {
    chargesEnabled: account.charges_enabled,
    payoutsEnabled: account.payouts_enabled,
    disabledReason: account.requirements?.disabled_reason || null,
    pastDueFields: account.requirements?.past_due || [],
  };

  if (!status.chargesEnabled || !status.payoutsEnabled) {
    console.log(`Account ${accountId} has restricted functionality`);
    console.log(`Disabled reason: ${status.disabledReason}`);
    console.log(`Past due: ${status.pastDueFields.join(', ')}`);
  }

  return status;
}
```

---

## Monitoring Compliance Status

### Webhook-Based Monitoring

```typescript
import express from 'express';
import Stripe from 'stripe';

const stripe = new Stripe('sk_test_...');

app.post('/webhooks/connect', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'] as string,
    process.env.CONNECT_WEBHOOK_SECRET!,
  );

  const connectedAccountId = event.account;

  switch (event.type) {
    case 'account.updated': {
      const account = event.data.object as Stripe.Account;

      // New requirements appeared
      if (account.requirements?.currently_due?.length) {
        await handleNewRequirements(connectedAccountId!, account.requirements.currently_due);
      }

      // Verification errors
      if (account.requirements?.errors?.length) {
        await handleVerificationErrors(connectedAccountId!, account.requirements.errors);
      }

      // Approaching deadline
      if (account.requirements?.current_deadline) {
        const deadline = new Date(account.requirements.current_deadline * 1000);
        const daysUntil = Math.ceil((deadline.getTime() - Date.now()) / (1000 * 60 * 60 * 24));

        if (daysUntil <= 7) {
          await sendUrgentReminder(connectedAccountId!, deadline, account.requirements.currently_due!);
        }
      }

      // Functionality disabled
      if (!account.charges_enabled || !account.payouts_enabled) {
        await handleDisabledAccount(connectedAccountId!, account.requirements?.disabled_reason || 'unknown');
      }

      // Fully verified
      if (
        account.charges_enabled &&
        account.payouts_enabled &&
        (account.requirements?.currently_due?.length === 0) &&
        (account.requirements?.past_due?.length === 0)
      ) {
        await markFullyVerified(connectedAccountId!);
      }
      break;
    }

    case 'person.updated': {
      const person = event.data.object as Stripe.Person;
      // Check person verification status
      if (person.verification?.status === 'verified') {
        console.log(`Person ${person.id} verified for ${connectedAccountId}`);
      } else if (person.verification?.status === 'unverified') {
        console.log(`Person ${person.id} verification failed for ${connectedAccountId}`);
        // Check person.requirements for specific fields needed
      }
      break;
    }

    case 'capability.updated': {
      const capability = event.data.object as Stripe.Capability;
      console.log(`Capability ${capability.id}: ${capability.status} for ${connectedAccountId}`);

      if (capability.status === 'inactive') {
        await handleCapabilityDisabled(connectedAccountId!, capability.id);
      }
      break;
    }
  }

  res.json({ received: true });
});
```

### Batch Compliance Check

```typescript
async function runComplianceAudit() {
  let hasMore = true;
  let startingAfter: string | undefined;
  const issues: Array<{ accountId: string; type: string; details: string[] }> = [];

  while (hasMore) {
    const params: Stripe.AccountListParams = { limit: 100 };
    if (startingAfter) params.starting_after = startingAfter;

    const accounts = await stripe.accounts.list(params);

    for (const account of accounts.data) {
      // Check for past due requirements
      if (account.requirements?.past_due?.length) {
        issues.push({
          accountId: account.id,
          type: 'past_due',
          details: account.requirements.past_due,
        });
      }

      // Check for disabled accounts
      if (!account.charges_enabled || !account.payouts_enabled) {
        issues.push({
          accountId: account.id,
          type: 'disabled',
          details: [account.requirements?.disabled_reason || 'unknown'],
        });
      }

      // Check for verification errors
      if (account.requirements?.errors?.length) {
        issues.push({
          accountId: account.id,
          type: 'verification_error',
          details: account.requirements.errors.map((e) => `${e.requirement}: ${e.code}`),
        });
      }

      // Check for upcoming deadlines
      if (account.requirements?.current_deadline) {
        const deadline = new Date(account.requirements.current_deadline * 1000);
        const daysUntil = Math.ceil((deadline.getTime() - Date.now()) / (1000 * 60 * 60 * 24));
        if (daysUntil <= 14) {
          issues.push({
            accountId: account.id,
            type: 'approaching_deadline',
            details: [`${daysUntil} days remaining`, ...account.requirements.currently_due!],
          });
        }
      }
    }

    hasMore = accounts.has_more;
    if (accounts.data.length > 0) {
      startingAfter = accounts.data[accounts.data.length - 1].id;
    }
  }

  return issues;
}
```

---

## Common Pitfalls

### 1. Relying Solely on Stripe's Verification

**Problem:** Assuming Stripe's KYC verification satisfies all of the platform's legal obligations.

**Solution:** Stripe's verification meets Stripe's requirements. Platforms may have additional regulatory obligations depending on their business model, jurisdiction, and licensing. Consult legal counsel.

### 2. Not Handling Changing Requirements

**Problem:** Requirements can change as regulations evolve. Custom account platforms that do not update their onboarding forms break compliance.

**Solution:**
- For Express/Standard: Stripe handles this automatically
- For Custom: Monitor `account.updated` webhooks for new requirements and update your onboarding UI
- Use `eventually_due` collection to minimize future disruption

### 3. Ignoring Verification Errors

**Problem:** Verification fails but the platform does not surface errors to the connected account.

**Solution:** Listen for `account.updated` webhooks, check `requirements.errors`, and provide clear instructions for re-submission. Common errors include expired documents, unreadable images, and name mismatches.

### 4. Missing Beneficial Owner Information

**Problem:** Not collecting information on all individuals owning 25%+ of a company.

**Solution:** Collect beneficial owner information and set `company.owners_provided = true` and `company.executives_provided = true` when all persons have been submitted:

```typescript
await stripe.accounts.update('acct_xxx', {
  company: {
    owners_provided: true,
    executives_provided: true,
  },
});
```

### 5. Document Renewal in UAE

**Problem:** UAE accounts have a 28-day window to renew expired documents (Trade License, Emirates ID). Missing this deadline disables capabilities.

**Solution:** Track document expiration dates and proactively remind connected accounts to renew before the 28-day grace period expires.

### 6. 1099 Filing Responsibility Confusion

**Problem:** Assuming Stripe always handles 1099 filing when in fact it depends on who pays fees.

**Solution:** Check `controller.fees.payer`:
- `account` = Stripe may file 1099-K
- `application` = Platform is responsible for tax reporting

### 7. Not Testing Verification in Live Mode

**Problem:** Test mode may not enforce all verification requirements, giving a false sense of readiness.

**Solution:** Always complete a full verification test in live mode before launching. Some document verification and identity checks only trigger in live mode.

### 8. Cross-Border Without Full Service Agreement

**Problem:** Attempting cross-border payouts with connected accounts that do not use the full service agreement.

**Solution:** Ensure cross-border connected accounts are set up with the full service agreement. This is the default for most account configurations but should be verified.

### 9. Not Consulting a Tax Advisor

**Problem:** Making tax reporting decisions based solely on documentation rather than professional advice.

**Solution:** Stripe recommends consulting a tax advisor to determine specific filing and reporting requirements. Tax regulations vary by state, business model, and connected account type.
