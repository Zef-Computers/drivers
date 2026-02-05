# Stripe Connect OAuth Flow

> OAuth connect flow for Standard accounts, authorization URL, token exchange, deauthorization webhook, and scope.

---

## Table of Contents

1. [Overview](#overview)
2. [When to Use OAuth](#when-to-use-oauth)
3. [Authorization Flow](#authorization-flow)
4. [Authorization URL Parameters](#authorization-url-parameters)
5. [Prefill Parameters](#prefill-parameters)
6. [Token Exchange](#token-exchange)
7. [Deauthorization](#deauthorization)
8. [Webhooks](#webhooks)
9. [Scope Reference](#scope-reference)
10. [Error Codes](#error-codes)
11. [Complete Implementation Example](#complete-implementation-example)
12. [Modern Best Practices](#modern-best-practices)
13. [Common Pitfalls](#common-pitfalls)

---

## Overview

OAuth is the authorization mechanism for connecting **Standard accounts** to your platform. It allows existing Stripe account holders to grant your platform access to act on their behalf.

### Key Facts

- **Only for Standard accounts** -- Express and Custom accounts use API-based onboarding
- Users authorize your platform to access their existing Stripe account
- Authorization codes expire in **5 minutes** and are **single-use**
- API key mode (live/test) must match the authorization code mode
- Modern best practice: use `Stripe-Account` header with your platform secret key rather than deprecated access tokens
- Since June 2021, platforms using `read_write` scope cannot connect to accounts controlled by other platforms

---

## When to Use OAuth

| Scenario | Use OAuth? |
|----------|-----------|
| Connecting existing Standard Stripe accounts | Yes |
| Onboarding Express accounts | No (use Account Links or embedded onboarding) |
| Onboarding Custom accounts | No (use API or Account Links) |
| Platform where merchants already have Stripe accounts | Yes |
| White-label platform | No (use Express or Custom) |

---

## Authorization Flow

The OAuth flow consists of three steps:

```
1. Redirect user to Stripe authorization URL
2. User authorizes on Stripe, redirected back with code
3. Exchange authorization code for connected account ID
```

### Step 1: Build Authorization URL

```typescript
function buildAuthorizationUrl(state: string): string {
  const params = new URLSearchParams({
    client_id: process.env.STRIPE_CLIENT_ID!,  // ca_xxx from Connect settings
    response_type: 'code',
    scope: 'read_write',
    redirect_uri: 'https://platform.example.com/oauth/callback',
    state,  // CSRF protection -- store this in session
  });

  return `https://connect.stripe.com/oauth/authorize?${params.toString()}`;
}

// Usage in Express route
app.get('/connect/authorize', (req, res) => {
  // Generate a random state for CSRF protection
  const state = crypto.randomBytes(32).toString('hex');
  req.session.oauthState = state;

  const authUrl = buildAuthorizationUrl(state);
  res.redirect(authUrl);
});
```

### Step 2: Handle Callback

```typescript
app.get('/oauth/callback', async (req, res) => {
  const { code, state, error, error_description } = req.query;

  // Verify CSRF token
  if (state !== req.session.oauthState) {
    return res.status(403).send('Invalid state parameter');
  }

  // Handle authorization errors
  if (error) {
    console.log(`OAuth error: ${error} - ${error_description}`);
    return res.redirect(`/connect/error?reason=${error}`);
  }

  // Exchange code for account ID (Step 3)
  try {
    const response = await stripe.oauth.token({
      grant_type: 'authorization_code',
      code: code as string,
    });

    const connectedAccountId = response.stripe_user_id;
    const scope = response.scope;
    const isLive = response.livemode;

    // Store the connected account ID in your database
    await db.connectedAccounts.create({
      stripeAccountId: connectedAccountId,
      scope,
      livemode: isLive,
      connectedAt: new Date(),
    });

    res.redirect(`/dashboard?connected=${connectedAccountId}`);
  } catch (err) {
    console.error('Token exchange failed:', err);
    res.redirect('/connect/error?reason=token_exchange_failed');
  }
});
```

### Step 3: Use the Connected Account

```typescript
// After OAuth, use Stripe-Account header (modern approach)
// NOT the deprecated access_token
const charges = await stripe.charges.list(
  { limit: 10 },
  { stripeAccount: connectedAccountId }  // Use Stripe-Account header
);

// Create a charge on behalf of the connected account
const paymentIntent = await stripe.paymentIntents.create(
  {
    amount: 2000,
    currency: 'usd',
    application_fee_amount: 200,
  },
  { stripeAccount: connectedAccountId }
);
```

---

## Authorization URL Parameters

### Core Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `client_id` | Yes | Application identifier from Connect settings (starts with `ca_`) |
| `response_type` | Yes | Must be `"code"` |
| `redirect_uri` | No | Must match a configured URI in your Dashboard; defaults to first configured |
| `scope` | No | `"read_write"` or `"read_only"` (default: `read_only`) |
| `state` | Recommended | Arbitrary string for CSRF protection; returned in callback |

### Building the URL

```typescript
const authorizationUrl = new URL('https://connect.stripe.com/oauth/authorize');

authorizationUrl.searchParams.set('client_id', 'ca_xxx');
authorizationUrl.searchParams.set('response_type', 'code');
authorizationUrl.searchParams.set('scope', 'read_write');
authorizationUrl.searchParams.set('redirect_uri', 'https://platform.example.com/oauth/callback');
authorizationUrl.searchParams.set('state', csrfToken);

// Result: https://connect.stripe.com/oauth/authorize?client_id=ca_xxx&response_type=code&...
```

---

## Prefill Parameters

Prefill the Stripe authorization form with known information about the user. All prefill parameters are optional and use the `stripe_user[]` prefix.

### Recommended Fields

```typescript
const params = new URLSearchParams({
  client_id: 'ca_xxx',
  response_type: 'code',
  scope: 'read_write',
  'stripe_user[email]': 'seller@example.com',
  'stripe_user[url]': 'https://seller-site.com',  // Must include http:// or https://
});
```

### Business Information

```typescript
const params = new URLSearchParams({
  // ... core params ...
  'stripe_user[business_name]': "Jane's Jewelry",
  'stripe_user[business_type]': 'sole_prop',  // sole_prop | corporation | non_profit | partnership | llc
  'stripe_user[country]': 'US',               // Two-letter country code
  'stripe_user[phone_number]': '4155551234',  // 10 digits (requires country)
  'stripe_user[product_description]': 'Handmade jewelry and accessories',
  'stripe_user[currency]': 'usd',             // Three-letter ISO (requires matching country)
  'stripe_user[physical_product]': 'true',    // "true" or "false"
});
```

### Personal Information

```typescript
const params = new URLSearchParams({
  // ... core params ...
  'stripe_user[first_name]': 'Jane',
  'stripe_user[last_name]': 'Doe',
  'stripe_user[dob_day]': '15',
  'stripe_user[dob_month]': '6',
  'stripe_user[dob_year]': '1990',  // All three DOB fields required if any provided
});
```

### Address (Standard Accounts Only)

```typescript
const params = new URLSearchParams({
  // ... core params ...
  'stripe_user[street_address]': '123 Main St',
  'stripe_user[city]': 'San Francisco',
  'stripe_user[state]': 'CA',
  'stripe_user[zip]': '94111',
});
```

### Japan-Specific Parameters

```typescript
const params = new URLSearchParams({
  // ... core params ...
  'stripe_user[first_name_kana]': 'Taro',
  'stripe_user[first_name_kanji]': 'Taro',
  'stripe_user[last_name_kana]': 'Yamada',
  'stripe_user[last_name_kanji]': 'Yamada',
  'stripe_user[gender]': 'male',  // "male" or "female" (Japan only)
  'stripe_user[block_kana]': '...',
  'stripe_user[block_kanji]': '...',
  'stripe_user[building_kana]': '...',
  'stripe_user[building_kanji]': '...',
});
```

---

## Token Exchange

### Exchange Authorization Code

```typescript
import Stripe from 'stripe';
const stripe = new Stripe('sk_test_...');

// Exchange the authorization code for account details
const response = await stripe.oauth.token({
  grant_type: 'authorization_code',
  code: 'ac_xxx',  // From callback query parameter
});

// Response fields
const connectedAccountId = response.stripe_user_id;  // acct_xxx
const scope = response.scope;                         // 'read_write' or 'read_only'
const isLive = response.livemode;                     // true or false
const tokenType = response.token_type;                // 'bearer'

// Deprecated fields (still returned but don't use):
// response.access_token   -- Use Stripe-Account header instead
// response.refresh_token  -- Use Stripe-Account header instead
// response.stripe_publishable_key -- Use Stripe-Account header instead
```

### Token Response Fields

| Field | Description |
|-------|-------------|
| `stripe_user_id` | Connected account ID (e.g., `acct_xxx`) -- **this is what you store** |
| `scope` | Granted access level (`read_write` or `read_only`) |
| `livemode` | Boolean: live vs. test mode |
| `token_type` | Always `"bearer"` |
| `access_token` | **Deprecated** -- use `Stripe-Account` header instead |
| `stripe_publishable_key` | **Deprecated** -- use `Stripe-Account` header instead |
| `refresh_token` | **Deprecated** -- for token renewal |

### Important Rules

- **API key mode must match**: Live API key can only exchange live-mode authorization codes
- **Authorization codes expire in 5 minutes**
- **Single-use**: Using a code multiple times **revokes the connection** (per OAuth 2.0 spec)
- **Mode separation**: Test mode connections are independent from live mode connections

---

## Deauthorization

### Programmatic Deauthorization

```typescript
// Revoke platform access to a connected Standard account
const response = await stripe.oauth.deauthorize({
  client_id: 'ca_xxx',                    // Your application's client ID
  stripe_user_id: 'acct_connected_id',    // Account to disconnect
});

// Response
console.log(response.stripe_user_id);  // Confirms disconnection
```

### Dashboard Deauthorization

Connected accounts can also disconnect from your platform through:
- Their Stripe Dashboard: Settings > Connected accounts > Remove

The platform can disconnect from the platform Dashboard:
- Overflow menu on account details page > "Remove account"

**Note:** Dashboard removal permanently resets platform controls on the account.

---

## Webhooks

### account.application.deauthorized

Fired when a connected Standard account disconnects from your platform (via their Dashboard or programmatically).

```typescript
// Webhook handler
app.post('/webhooks/connect', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'] as string,
    process.env.CONNECT_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'account.application.deauthorized': {
      const connectedAccountId = event.account;
      console.log(`Account ${connectedAccountId} disconnected from platform`);

      // Clean up local references
      await db.connectedAccounts.markDisconnected(connectedAccountId!);

      // Stop creating charges for this account
      // Remove from active accounts list
      // Notify your team if needed
      break;
    }
  }

  res.json({ received: true });
});
```

### Important Webhook Notes

- This webhook fires for **Standard accounts only** (Express/Custom accounts cannot deauthorize)
- The `event.account` field contains the disconnected account ID
- After deauthorization, any API calls using `stripeAccount: disconnectedId` will fail
- Data created on the connected account (charges, customers) remains on their Stripe account

---

## Scope Reference

| Scope | Description | Use Case |
|-------|-------------|----------|
| `read_only` | Read access to account data; cannot create charges or modify | Analytics dashboards, reporting tools |
| `read_write` | Full access to create charges, refunds, etc. | Marketplaces, payment platforms |

### Scope Restrictions (Since June 2021)

- Platforms using `read_write` scope **cannot** connect to accounts already controlled by other platforms
- This prevents conflicts between multiple platforms trying to manage the same account

---

## Error Codes

### Authorization Errors (Redirect Callback)

| Code | Description | Action |
|------|-------------|--------|
| `access_denied` | User rejected the authorization | Show user-friendly message; allow retry |
| `invalid_scope` | Invalid scope parameter provided | Fix scope in authorization URL |
| `invalid_redirect_uri` | URI not whitelisted or malformed | Configure URI in Stripe Dashboard |
| `invalid_request` | Missing `response_type` parameter | Add `response_type=code` to URL |
| `unsupported_response_type` | Only `code` is supported | Change `response_type` to `code` |

### Token Exchange Errors

| Code | Description | Action |
|------|-------------|--------|
| `invalid_request` | Missing required parameters | Check all required params are included |
| `invalid_grant` | Code expired, used, mismatched mode, or invalid | Generate new authorization URL; check API key mode |
| `unsupported_grant_type` | Only `authorization_code` and `refresh_token` supported | Use `authorization_code` grant type |
| `invalid_scope` | Invalid scope parameter | Fix scope value |

### Deauthorization Errors

| Code | Description | Action |
|------|-------------|--------|
| `invalid_request` | Missing `client_id` or `stripe_user_id` | Provide both parameters |
| `invalid_client` | Client doesn't exist, mode mismatch, or account not connected | Verify client_id and account connection |
| `no_deauth_on_controlled_account` | Cannot deauthorize non-Standard accounts | Use account deletion API for Express/Custom |

---

## Complete Implementation Example

### Express.js Server

```typescript
import express from 'express';
import session from 'express-session';
import crypto from 'crypto';
import Stripe from 'stripe';

const app = express();
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Session middleware for CSRF state
app.use(session({
  secret: process.env.SESSION_SECRET!,
  resave: false,
  saveUninitialized: false,
}));

// Step 1: Initiate OAuth flow
app.get('/connect/authorize', (req, res) => {
  const state = crypto.randomBytes(32).toString('hex');
  (req.session as any).oauthState = state;

  const params = new URLSearchParams({
    client_id: process.env.STRIPE_CLIENT_ID!,
    response_type: 'code',
    scope: 'read_write',
    redirect_uri: `${process.env.BASE_URL}/connect/callback`,
    state,
  });

  // Optional: prefill with known user data
  const { email, businessName } = req.query;
  if (email) params.set('stripe_user[email]', email as string);
  if (businessName) params.set('stripe_user[business_name]', businessName as string);

  res.redirect(`https://connect.stripe.com/oauth/authorize?${params.toString()}`);
});

// Step 2: Handle callback
app.get('/connect/callback', async (req, res) => {
  const { code, state, error, error_description } = req.query;

  // CSRF check
  if (state !== (req.session as any).oauthState) {
    return res.status(403).json({ error: 'Invalid state parameter' });
  }
  delete (req.session as any).oauthState;

  // Handle errors
  if (error) {
    if (error === 'access_denied') {
      return res.redirect('/connect?status=denied');
    }
    console.error(`OAuth error: ${error} - ${error_description}`);
    return res.redirect(`/connect?status=error&reason=${error}`);
  }

  try {
    // Step 3: Exchange code
    const response = await stripe.oauth.token({
      grant_type: 'authorization_code',
      code: code as string,
    });

    // Store the account ID (NOT the access token)
    await db.connectedAccounts.upsert({
      stripeAccountId: response.stripe_user_id,
      platformUserId: req.session.userId,
      scope: response.scope,
      livemode: response.livemode,
      status: 'active',
    });

    // Retrieve account details
    const account = await stripe.accounts.retrieve(response.stripe_user_id);

    res.redirect(
      `/connect/success?account=${response.stripe_user_id}&name=${encodeURIComponent(account.business_profile?.name || '')}`
    );
  } catch (err) {
    const stripeError = err as Stripe.errors.StripeError;
    console.error('Token exchange failed:', stripeError.message);
    res.redirect(`/connect?status=error&reason=${stripeError.code || 'unknown'}`);
  }
});

// Disconnect a Standard account
app.post('/connect/disconnect', async (req, res) => {
  const { accountId } = req.body;

  try {
    await stripe.oauth.deauthorize({
      client_id: process.env.STRIPE_CLIENT_ID!,
      stripe_user_id: accountId,
    });

    await db.connectedAccounts.markDisconnected(accountId);

    res.json({ success: true });
  } catch (err) {
    console.error('Deauthorization failed:', err);
    res.status(500).json({ error: 'Failed to disconnect account' });
  }
});

// Webhook: Handle deauthorization initiated by connected account
app.post('/webhooks/connect',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const event = stripe.webhooks.constructEvent(
      req.body,
      req.headers['stripe-signature'] as string,
      process.env.CONNECT_WEBHOOK_SECRET!,
    );

    if (event.type === 'account.application.deauthorized') {
      const accountId = event.account;
      await db.connectedAccounts.markDisconnected(accountId!);
      console.log(`Account ${accountId} deauthorized`);
    }

    res.json({ received: true });
  }
);

// Use connected account with Stripe-Account header
app.get('/api/account/:accountId/charges', async (req, res) => {
  const { accountId } = req.params;

  // Verify the account is connected to this platform
  const connection = await db.connectedAccounts.findByStripeId(accountId);
  if (!connection || connection.status !== 'active') {
    return res.status(404).json({ error: 'Account not connected' });
  }

  const charges = await stripe.charges.list(
    { limit: 25 },
    { stripeAccount: accountId }  // Modern approach: Stripe-Account header
  );

  res.json(charges.data);
});
```

---

## Modern Best Practices

### 1. Use Stripe-Account Header (Not Access Tokens)

```typescript
// MODERN (recommended)
const charges = await stripe.charges.list(
  { limit: 10 },
  { stripeAccount: 'acct_xxx' }  // Your platform's API key + Stripe-Account header
);

// DEPRECATED (still works but not recommended)
// const connectedStripe = new Stripe(accessToken);
// const charges = await connectedStripe.charges.list({ limit: 10 });
```

### 2. Store Only the Account ID

After token exchange, store `stripe_user_id` (the account ID). You do not need to store the access token, refresh token, or publishable key.

### 3. Always Use CSRF Protection

```typescript
// Generate state before redirect
const state = crypto.randomBytes(32).toString('hex');
req.session.oauthState = state;

// Verify state on callback
if (req.query.state !== req.session.oauthState) {
  throw new Error('CSRF validation failed');
}
```

### 4. Handle All Error Cases

```typescript
app.get('/connect/callback', async (req, res) => {
  const { error } = req.query;

  switch (error) {
    case 'access_denied':
      return res.redirect('/connect?message=authorization_declined');
    case 'invalid_scope':
      console.error('Invalid scope -- check authorization URL');
      return res.redirect('/connect?message=configuration_error');
    case 'invalid_redirect_uri':
      console.error('Redirect URI not configured in Stripe Dashboard');
      return res.redirect('/connect?message=configuration_error');
    default:
      if (error) {
        console.error(`Unexpected OAuth error: ${error}`);
        return res.redirect('/connect?message=unexpected_error');
      }
  }

  // Continue with token exchange...
});
```

---

## Common Pitfalls

### 1. Using OAuth for Express/Custom Accounts

**Problem:** OAuth is only for Standard accounts. Attempting to use it for Express or Custom accounts fails.

**Solution:** Use API-based onboarding (Account Links or embedded components) for Express and Custom accounts.

### 2. Mode Mismatch Between API Key and Authorization Code

**Problem:** Using a live API key to exchange a test-mode authorization code (or vice versa) causes `invalid_grant`.

**Solution:** Ensure your API key mode matches the authorization mode:
- Test: `sk_test_xxx` + test mode authorization code
- Live: `sk_live_xxx` + live mode authorization code

### 3. Reusing Authorization Codes

**Problem:** Using an authorization code more than once revokes the connection entirely (per OAuth 2.0 spec).

**Solution:** Exchange each code exactly once. If the exchange fails, redirect the user to start a new OAuth flow.

### 4. Not Implementing CSRF Protection

**Problem:** Without the `state` parameter, the callback is vulnerable to CSRF attacks.

**Solution:** Always generate a random `state`, store it in the user's session, and verify it matches on callback.

### 5. Storing Access Tokens Instead of Account IDs

**Problem:** Storing deprecated access tokens instead of account IDs creates a maintenance burden.

**Solution:** Store only `stripe_user_id`. Use the `Stripe-Account` header with your platform's API key for all API calls.

### 6. Not Handling Deauthorization

**Problem:** A connected account disconnects from your platform but your system still tries to create charges.

**Solution:** Listen for the `account.application.deauthorized` webhook and immediately mark the account as disconnected in your database.

### 7. Missing Redirect URI Configuration

**Problem:** The redirect URI in the authorization URL does not match any URI configured in the Stripe Dashboard.

**Solution:** Configure all redirect URIs in your Stripe Connect settings before using them. Both exact match and wildcard patterns are checked.
