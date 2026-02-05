# Stripe Connect Onboarding

> Account Links (hosted onboarding), embedded onboarding components, refresh/return URLs, handling incomplete onboarding, re-triggering verification, and checking account status.

---

## Table of Contents

1. [Overview](#overview)
2. [Onboarding Approaches Comparison](#onboarding-approaches-comparison)
3. [Stripe-Hosted Onboarding (Account Links)](#stripe-hosted-onboarding)
4. [Embedded Onboarding (Connect.js)](#embedded-onboarding)
5. [API Onboarding](#api-onboarding)
6. [Handling Refresh and Return URLs](#handling-refresh-and-return-urls)
7. [Checking Account Status](#checking-account-status)
8. [Handling Incomplete Onboarding](#handling-incomplete-onboarding)
9. [Re-Triggering Verification](#re-triggering-verification)
10. [Prefilling Account Information](#prefilling-account-information)
11. [Collection Strategies](#collection-strategies)
12. [Webhooks for Onboarding](#webhooks-for-onboarding)
13. [Complete Onboarding Flow Example](#complete-onboarding-flow-example)
14. [Common Pitfalls](#common-pitfalls)

---

## Overview

Onboarding is the process of collecting identity, business, and banking information from connected accounts so they can accept payments and receive payouts. Stripe provides three approaches with different levels of integration effort and customization.

---

## Onboarding Approaches Comparison

| Feature | Hosted | Embedded | API |
|---------|--------|----------|-----|
| Integration Effort | Low | Medium | High |
| User stays on platform | No | Yes | Yes |
| Stripe branding | Yes (with your brand) | Minimal | None |
| Compliance auto-updates | Yes | Yes | No |
| Customization | Low | Medium | Full |
| Document uploads | Stripe-handled | Stripe-handled | Platform-built |
| Identity verification | Stripe-handled | Stripe-handled | Platform-built |
| Mobile web views | **Not supported** | Supported | Supported |
| Account Link expiry | Minutes (single-use) | N/A | N/A |

---

## Stripe-Hosted Onboarding

A web form hosted by Stripe with your brand name, color, and icon. Localized for all Stripe-supported countries.

### Step 1: Create Connected Account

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

// Store account.id in your database
```

### Step 2: Create Account Link

```typescript
const accountLink = await stripe.accountLinks.create({
  account: account.id,
  refresh_url: 'https://platform.example.com/onboarding/refresh',
  return_url: 'https://platform.example.com/onboarding/complete',
  type: 'account_onboarding',
  collection_options: {
    fields: 'eventually_due',   // Collect all requirements up front
  },
});

// Redirect user to accountLink.url
// IMPORTANT: Generate this just before redirecting -- links expire in minutes
```

### Account Link Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `account` | Yes | Connected account ID |
| `refresh_url` | Yes | Called when link expires or was already visited |
| `return_url` | Yes | Called when user completes or clicks "Save for later" |
| `type` | Yes | `account_onboarding` or `account_update` |
| `collection_options.fields` | No | `eventually_due` or `currently_due` |

### Account Link Types

- `account_onboarding`: For entering outstanding requirements (new onboarding or new capabilities)
- `account_update`: For editing previously provided information (Express and Custom only)

### Key Limitations

- **Account Link URLs are single-use** and expire within minutes
- **Never store** Account Link URLs for later use
- **Not supported** in embedded web views inside mobile or desktop applications
- Always generate links on-demand, just before redirecting

---

## Embedded Onboarding

Embed the onboarding component directly in your application using Connect.js. Connected accounts complete onboarding without leaving your platform.

### Step 1: Create Account Session (Server)

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Create the connected account first (same as hosted onboarding)
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  capabilities: {
    card_payments: { requested: true },
    transfers: { requested: true },
  },
});

// Create an Account Session for the embedded component
const accountSession = await stripe.accountSessions.create({
  account: account.id,
  components: {
    account_onboarding: { enabled: true },
  },
});

// Return accountSession.client_secret to the client
```

### Step 2: Render Component (Client - React)

```tsx
import {
  ConnectComponentsProvider,
  ConnectAccountOnboarding,
} from '@stripe/react-connect-js';
import { loadConnectAndInitialize } from '@stripe/connect-js';

// Initialize the Connect instance
const stripeConnectInstance = loadConnectAndInitialize({
  publishableKey: 'pk_test_...',
  fetchClientSecret: async () => {
    // Call your server to create an Account Session
    const response = await fetch('/api/create-account-session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ accountId: connectedAccountId }),
    });
    const { clientSecret } = await response.json();
    return clientSecret;
  },
});

function OnboardingPage() {
  return (
    <ConnectComponentsProvider connectInstance={stripeConnectInstance}>
      <ConnectAccountOnboarding
        onExit={() => {
          console.log('User exited onboarding');
          // Check account status via your API
        }}
      />
    </ConnectComponentsProvider>
  );
}
```

### Step 2 Alternative: Render Component (Vanilla JS)

```typescript
import { loadConnectAndInitialize } from '@stripe/connect-js';

const stripeConnectInstance = loadConnectAndInitialize({
  publishableKey: 'pk_test_...',
  fetchClientSecret: async () => {
    const response = await fetch('/api/create-account-session', {
      method: 'POST',
    });
    const { clientSecret } = await response.json();
    return clientSecret;
  },
});

const accountOnboarding = stripeConnectInstance.create('account-onboarding');

// Set event handlers
accountOnboarding.setOnExit(() => {
  console.log('User exited onboarding');
});

// Set customization options
accountOnboarding.setFullTermsOfServiceUrl('https://example.com/tos');
accountOnboarding.setRecipientTermsOfServiceUrl('https://example.com/recipient-tos');
accountOnboarding.setPrivacyPolicyUrl('https://example.com/privacy');

// Set collection options
accountOnboarding.setCollectionOptions({
  fields: 'eventually_due',
  futureRequirements: 'include',
  requirements: {
    exclude: ['field_name_to_exclude'],
  },
});

// Mount to DOM
document.getElementById('onboarding-container')!.appendChild(accountOnboarding);
```

### Embedded Component Event Handlers

| Handler | Description |
|---------|-------------|
| `setOnExit()` | Triggered when user exits the onboarding flow |
| `setOnStepChange()` | Tracks progression through onboarding steps |

---

## API Onboarding

Build your own custom onboarding interface using the Stripe Accounts API directly. **Not recommended** by Stripe -- it requires the most effort and manual compliance maintenance.

### When to Consider

- Extremely specific UX requirements that embedded components cannot satisfy
- Significant engineering resources dedicated to maintaining compliance

### Basic Flow

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Step 1: Create account with known information
const account = await stripe.accounts.create({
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
    phone: '+14155551234',
    dob: { day: 1, month: 1, year: 1990 },
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
    ssn_last_4: '1234',
  },
  tos_acceptance: {
    date: Math.floor(Date.now() / 1000),
    ip: '127.0.0.1',
  },
});

// Step 2: Add external account (bank account)
await stripe.accounts.createExternalAccount(account.id, {
  external_account: {
    object: 'bank_account',
    country: 'US',
    currency: 'usd',
    routing_number: '110000000',
    account_number: '000123456789',
  },
});

// Step 3: Check requirements
const retrieved = await stripe.accounts.retrieve(account.id);
console.log('Still needed:', retrieved.requirements?.currently_due);

// Step 4: Update with additional information as needed
await stripe.accounts.update(account.id, {
  individual: {
    id_number: '123456789',  // Full SSN if required
  },
});
```

### Upload Verification Documents

```typescript
// Upload a file for identity verification
const file = await stripe.files.create({
  purpose: 'identity_document',
  file: {
    data: fs.readFileSync('/path/to/document.jpg'),
    name: 'document.jpg',
    type: 'application/octet-stream',
  },
});

// Attach to account
await stripe.accounts.update('acct_xxx', {
  individual: {
    verification: {
      document: {
        front: file.id,
        // back: backFileId,  // If applicable
      },
    },
  },
});
```

---

## Handling Refresh and Return URLs

### refresh_url

Called when:
- Account Link has expired (links expire within minutes of creation)
- Account Link was already visited (single-use)
- Account Link URL was previewed by a third-party app (e.g., link preview in messaging apps)

**Your handler must create a new Account Link with identical parameters and redirect:**

```typescript
// Express route for handling refresh
app.get('/onboarding/refresh', async (req, res) => {
  const { accountId } = req.query;

  // Create a new Account Link (the old one is invalid)
  const accountLink = await stripe.accountLinks.create({
    account: accountId as string,
    refresh_url: `https://platform.example.com/onboarding/refresh?accountId=${accountId}`,
    return_url: `https://platform.example.com/onboarding/complete?accountId=${accountId}`,
    type: 'account_onboarding',
    collection_options: {
      fields: 'eventually_due',
    },
  });

  // Redirect to the new link
  res.redirect(303, accountLink.url);
});
```

### return_url

Called when:
- User completes all onboarding steps
- User clicks "Save for later"

**CRITICAL: Returning does NOT mean onboarding is complete.** Always verify via the API or webhooks:

```typescript
// Express route for handling return
app.get('/onboarding/complete', async (req, res) => {
  const { accountId } = req.query;

  // Always check account status -- never trust the redirect alone
  const account = await stripe.accounts.retrieve(accountId as string);

  if (account.charges_enabled && account.payouts_enabled) {
    // Fully onboarded
    res.redirect('/dashboard?onboarding=complete');
  } else if (account.requirements?.currently_due?.length === 0) {
    // Submitted but pending verification
    res.redirect('/dashboard?onboarding=pending');
  } else {
    // Incomplete -- user may have clicked "Save for later"
    res.redirect(`/onboarding?accountId=${accountId}&status=incomplete`);
  }
});
```

---

## Checking Account Status

### Direct API Check

```typescript
async function checkOnboardingStatus(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);

  return {
    // Key status booleans
    chargesEnabled: account.charges_enabled,
    payoutsEnabled: account.payouts_enabled,
    detailsSubmitted: account.details_submitted,

    // Requirements breakdown
    currentlyDue: account.requirements?.currently_due || [],
    eventuallyDue: account.requirements?.eventually_due || [],
    pastDue: account.requirements?.past_due || [],
    pendingVerification: account.requirements?.pending_verification || [],

    // Deadline for currently_due requirements
    currentDeadline: account.requirements?.current_deadline
      ? new Date(account.requirements.current_deadline * 1000)
      : null,

    // Disabled reason (if any)
    disabledReason: account.requirements?.disabled_reason || null,

    // Verification errors
    errors: account.requirements?.errors || [],

    // Overall status
    isFullyOnboarded:
      account.charges_enabled &&
      account.payouts_enabled &&
      (account.requirements?.currently_due?.length === 0),
  };
}
```

### Capability-Specific Check

```typescript
async function checkCapabilityStatus(accountId: string) {
  const capabilities = await stripe.accounts.listCapabilities(accountId);

  const status: Record<string, string> = {};
  for (const cap of capabilities.data) {
    status[cap.id] = cap.status;
    // Possible values: 'active', 'inactive', 'pending', 'unrequested'
  }

  return status;
}

// Example output:
// { card_payments: 'active', transfers: 'active' }
```

---

## Handling Incomplete Onboarding

### Detecting Incomplete Accounts

```typescript
async function getIncompleteAccounts(): Promise<string[]> {
  const accounts = await stripe.accounts.list({ limit: 100 });
  const incomplete: string[] = [];

  for (const account of accounts.data) {
    if (
      !account.charges_enabled ||
      !account.payouts_enabled ||
      (account.requirements?.currently_due?.length ?? 0) > 0
    ) {
      incomplete.push(account.id);
    }
  }

  return incomplete;
}
```

### Sending Onboarding Reminders

```typescript
async function sendOnboardingReminder(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);

  if (account.requirements?.currently_due?.length === 0) {
    return; // Nothing needed right now
  }

  // Generate a new onboarding link
  const accountLink = await stripe.accountLinks.create({
    account: accountId,
    refresh_url: `https://platform.example.com/onboarding/refresh?accountId=${accountId}`,
    return_url: `https://platform.example.com/onboarding/complete?accountId=${accountId}`,
    type: 'account_onboarding',
    collection_options: {
      fields: 'currently_due',   // Only collect what's currently needed
    },
  });

  // Send email with accountLink.url
  // IMPORTANT: Generate the link just before sending since it expires quickly
  await sendEmail(account.email!, {
    subject: 'Complete your account setup',
    link: accountLink.url,
    requirements: account.requirements.currently_due,
  });
}
```

---

## Re-Triggering Verification

### When Verification Fails

```typescript
async function handleVerificationFailure(accountId: string) {
  const account = await stripe.accounts.retrieve(accountId);

  // Check for specific errors
  for (const error of account.requirements?.errors || []) {
    console.log(`Verification error on ${error.requirement}:`);
    console.log(`  Code: ${error.code}`);
    console.log(`  Reason: ${error.reason}`);

    // Common error codes:
    // 'verification_document_corrupt' - File was corrupted
    // 'verification_document_expired' - Document has expired
    // 'verification_document_not_readable' - Document not readable
    // 'verification_document_type_not_supported' - Wrong document type
    // 'verification_failed_other' - General verification failure
  }

  // Create a new onboarding link for the user to re-submit
  const accountLink = await stripe.accountLinks.create({
    account: accountId,
    refresh_url: `https://platform.example.com/onboarding/refresh?accountId=${accountId}`,
    return_url: `https://platform.example.com/onboarding/complete?accountId=${accountId}`,
    type: 'account_onboarding',
  });

  return accountLink.url;
}
```

### Re-Triggering for New Requirements

When Stripe adds new requirements (e.g., new regulations), use the `account_update` link type:

```typescript
// For Express/Custom accounts with updated requirements
const accountLink = await stripe.accountLinks.create({
  account: 'acct_xxx',
  refresh_url: 'https://platform.example.com/update/refresh',
  return_url: 'https://platform.example.com/update/complete',
  type: 'account_update',
});
```

---

## Prefilling Account Information

Reduce onboarding friction by prefilling known information:

```typescript
// Prefill at account creation
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US',
  email: 'seller@example.com',
  business_type: 'individual',
  individual: {
    first_name: 'Jane',
    last_name: 'Doe',
    email: 'jane@example.com',
  },
  business_profile: {
    url: 'https://seller-site.com',
    product_description: 'Handmade jewelry and accessories',
    mcc: '5947',  // Gift Shops
  },
});
```

### OAuth Prefill (Standard Accounts)

For Standard accounts using OAuth, prefill via URL parameters:

```
https://connect.stripe.com/oauth/authorize
  ?client_id=ca_xxx
  &response_type=code
  &scope=read_write
  &stripe_user[email]=seller@example.com
  &stripe_user[first_name]=Jane
  &stripe_user[last_name]=Doe
  &stripe_user[business_name]=Jane's Jewelry
  &stripe_user[country]=US
  &stripe_user[url]=https://seller-site.com
```

---

## Collection Strategies

### Up-Front Collection (eventually_due)

Collects all requirements at once during initial onboarding. Avoids future disruption but creates a longer initial onboarding form.

```typescript
const accountLink = await stripe.accountLinks.create({
  account: 'acct_xxx',
  refresh_url: 'https://platform.example.com/refresh',
  return_url: 'https://platform.example.com/return',
  type: 'account_onboarding',
  collection_options: {
    fields: 'eventually_due',
  },
});
```

### Incremental Collection (currently_due)

Collects minimum initially. Stripe requests more as transaction volume grows. Shorter initial onboarding but may require follow-ups.

```typescript
const accountLink = await stripe.accountLinks.create({
  account: 'acct_xxx',
  refresh_url: 'https://platform.example.com/refresh',
  return_url: 'https://platform.example.com/return',
  type: 'account_onboarding',
  collection_options: {
    fields: 'currently_due',
  },
});
```

### Including Future Requirements (Embedded Only)

```typescript
// Embedded component collection options
accountOnboarding.setCollectionOptions({
  fields: 'eventually_due',
  futureRequirements: 'include',   // Also collect upcoming requirements
  requirements: {
    exclude: ['field_name_to_exclude'],  // Skip specific fields
  },
});
```

---

## Webhooks for Onboarding

### Essential Events to Monitor

```typescript
// In your Connect webhook handler
switch (event.type) {
  case 'account.updated': {
    const account = event.data.object as Stripe.Account;
    const connectedAccountId = event.account;

    // Check if onboarding just completed
    if (account.charges_enabled && account.payouts_enabled) {
      await markAccountAsReady(connectedAccountId!);
    }

    // Check if new requirements appeared
    if (account.requirements?.currently_due?.length) {
      await notifyAccountNeedsInfo(
        connectedAccountId!,
        account.requirements.currently_due
      );
    }

    // Check for upcoming deadline
    if (account.requirements?.current_deadline) {
      const deadline = new Date(account.requirements.current_deadline * 1000);
      await scheduleReminder(connectedAccountId!, deadline);
    }

    // Check for verification errors
    if (account.requirements?.errors?.length) {
      await handleVerificationErrors(
        connectedAccountId!,
        account.requirements.errors
      );
    }
    break;
  }

  case 'account.application.deauthorized': {
    // Standard account disconnected from platform
    await removeConnectedAccount(event.account!);
    break;
  }
}
```

---

## Complete Onboarding Flow Example

### Server (Express.js)

```typescript
import express from 'express';
import Stripe from 'stripe';

const app = express();
const stripe = new Stripe('sk_test_...');

// Step 1: Create connected account
app.post('/api/create-connected-account', async (req, res) => {
  const { email, businessType } = req.body;

  try {
    const account = await stripe.accounts.create({
      type: 'express',
      country: 'US',
      email,
      capabilities: {
        card_payments: { requested: true },
        transfers: { requested: true },
      },
      business_type: businessType,
    });

    // Store account.id in your database
    await db.connectedAccounts.create({
      stripeAccountId: account.id,
      email,
      status: 'onboarding',
    });

    res.json({ accountId: account.id });
  } catch (error) {
    res.status(500).json({ error: (error as Error).message });
  }
});

// Step 2: Generate onboarding link
app.post('/api/create-onboarding-link', async (req, res) => {
  const { accountId } = req.body;

  try {
    const accountLink = await stripe.accountLinks.create({
      account: accountId,
      refresh_url: `${process.env.BASE_URL}/onboarding/refresh?accountId=${accountId}`,
      return_url: `${process.env.BASE_URL}/onboarding/complete?accountId=${accountId}`,
      type: 'account_onboarding',
      collection_options: { fields: 'eventually_due' },
    });

    res.json({ url: accountLink.url });
  } catch (error) {
    res.status(500).json({ error: (error as Error).message });
  }
});

// Step 3: Handle refresh (link expired)
app.get('/onboarding/refresh', async (req, res) => {
  const accountId = req.query.accountId as string;

  const accountLink = await stripe.accountLinks.create({
    account: accountId,
    refresh_url: `${process.env.BASE_URL}/onboarding/refresh?accountId=${accountId}`,
    return_url: `${process.env.BASE_URL}/onboarding/complete?accountId=${accountId}`,
    type: 'account_onboarding',
    collection_options: { fields: 'eventually_due' },
  });

  res.redirect(303, accountLink.url);
});

// Step 4: Handle return
app.get('/onboarding/complete', async (req, res) => {
  const accountId = req.query.accountId as string;
  const account = await stripe.accounts.retrieve(accountId);

  if (account.charges_enabled && account.payouts_enabled) {
    await db.connectedAccounts.updateStatus(accountId, 'active');
    res.redirect('/dashboard?onboarding=complete');
  } else {
    res.redirect(`/onboarding/status?accountId=${accountId}`);
  }
});

// Step 5: Check status endpoint
app.get('/api/onboarding-status/:accountId', async (req, res) => {
  const account = await stripe.accounts.retrieve(req.params.accountId);

  res.json({
    chargesEnabled: account.charges_enabled,
    payoutsEnabled: account.payouts_enabled,
    requirementsDue: account.requirements?.currently_due || [],
    errors: account.requirements?.errors || [],
    isComplete:
      account.charges_enabled &&
      account.payouts_enabled &&
      (account.requirements?.currently_due?.length === 0),
  });
});

// Step 6: Webhook handler
app.post(
  '/webhooks/connect',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const event = stripe.webhooks.constructEvent(
      req.body,
      req.headers['stripe-signature'] as string,
      process.env.CONNECT_WEBHOOK_SECRET!,
    );

    if (event.type === 'account.updated') {
      const account = event.data.object as Stripe.Account;
      if (account.charges_enabled && account.payouts_enabled) {
        await db.connectedAccounts.updateStatus(event.account!, 'active');
      }
    }

    res.json({ received: true });
  }
);
```

---

## Common Pitfalls

### 1. Assuming Return Means Complete

**Problem:** Assuming onboarding is complete when the user returns to `return_url`. Users can click "Save for later."

**Solution:** Always verify via `account.requirements` API call or `account.updated` webhook. Check `charges_enabled` and `payouts_enabled` booleans.

### 2. Storing Account Link URLs

**Problem:** Account Link URLs expire within minutes and are single-use. Storing them for later causes broken redirects.

**Solution:** Generate Account Links on-demand, just before redirecting the user. Never cache or store them.

### 3. Not Implementing refresh_url

**Problem:** When an Account Link expires or is revisited, the user sees an error with no way to continue.

**Solution:** Implement a proper `refresh_url` handler that creates a new Account Link with identical parameters and redirects:

```typescript
app.get('/onboarding/refresh', async (req, res) => {
  const newLink = await stripe.accountLinks.create({
    account: req.query.accountId as string,
    refresh_url: req.originalUrl,
    return_url: '/onboarding/complete',
    type: 'account_onboarding',
  });
  res.redirect(303, newLink.url);
});
```

### 4. Using Hosted Onboarding in Web Views

**Problem:** Stripe-hosted onboarding is not supported in embedded web views inside mobile or desktop applications.

**Solution:** Use embedded onboarding (Connect.js) for in-app experiences, or open the hosted onboarding link in the system browser.

### 5. Not Handling Verification Errors

**Problem:** Verification fails but the platform does not inform the user or provide a way to re-submit.

**Solution:** Listen for `account.updated` webhooks, check `requirements.errors`, and provide a new onboarding link for re-submission.

### 6. Over-Collecting with eventually_due

**Problem:** Collecting all `eventually_due` fields up front creates a long onboarding form, increasing drop-off.

**Solution:** Consider using `currently_due` for initial onboarding if conversion is a concern. Follow up with additional requirements as needed. Trade off between initial friction and future interruption.

### 7. Not Setting Up Connect Webhooks

**Problem:** Only setting up account webhooks misses all events from connected accounts.

**Solution:** Set up a separate Connect webhook endpoint. In the Stripe Dashboard, select "Events on Connected accounts" or set `connect: true` when creating the webhook endpoint via API.
