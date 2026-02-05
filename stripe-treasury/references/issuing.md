# Issuing

Comprehensive reference for Stripe Issuing: cardholder management, card creation (virtual/physical), spending controls, real-time authorization webhooks, disputes, and digital wallet integration.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Cardholders](#cardholders)
- [Card Creation](#card-creation)
- [Card Lifecycle](#card-lifecycle)
- [Spending Controls](#spending-controls)
- [Real-Time Authorization](#real-time-authorization)
- [Transactions](#transactions)
- [Disputes](#disputes)
- [Digital Wallets](#digital-wallets)
- [Testing](#testing)
- [Webhooks Reference](#webhooks-reference)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Issuing allows platforms to create and manage payment cards (virtual and physical) funded from Treasury financial accounts. Cards can be issued to individuals or companies with granular spending controls and real-time authorization decisions.

When integrated with Treasury, Issuing cards draw funds directly from the financial account's cash balance.

---

## Prerequisites

1. Connected account must have `card_issuing` capability
2. Financial account must have `card_issuing` feature active
3. Platform must be approved for Issuing

```typescript
// Ensure connected account has issuing capability
const account = await stripe.accounts.create({
  type: 'custom',
  country: 'US',
  capabilities: {
    treasury: { requested: true },
    card_issuing: { requested: true },
  },
});

// Ensure financial account has card_issuing feature
const fa = await stripe.treasury.financialAccounts.create(
  {
    supported_currencies: ['usd'],
    features: {
      card_issuing: { requested: true },
    },
  },
  { stripeAccount: account.id }
);
```

---

## Cardholders

A `Cardholder` represents the individual or company that a card is issued to. Each card must be associated with a cardholder.

### Create Individual Cardholder

```typescript
const cardholder = await stripe.issuing.cardholders.create(
  {
    name: 'Jenny Rosen',
    email: 'jenny@example.com',
    phone_number: '+14155551234',
    type: 'individual',
    individual: {
      first_name: 'Jenny',
      last_name: 'Rosen',
      dob: {
        day: 1,
        month: 11,
        year: 1981,
      },
    },
    billing: {
      address: {
        line1: '123 Main Street',
        city: 'San Francisco',
        state: 'CA',
        postal_code: '94111',
        country: 'US',
      },
    },
    status: 'active',
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Create Company Cardholder

```typescript
const companyCardholder = await stripe.issuing.cardholders.create(
  {
    name: 'Acme Corp Operations',
    email: 'ops@acme.com',
    type: 'company',
    billing: {
      address: {
        line1: '456 Market St',
        city: 'San Francisco',
        state: 'CA',
        postal_code: '94105',
        country: 'US',
      },
    },
    status: 'active',
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Update Cardholder

```typescript
const updated = await stripe.issuing.cardholders.update(
  'ich_xxx',
  {
    email: 'new-email@example.com',
    spending_controls: {
      spending_limits: [
        { amount: 500000, interval: 'monthly' }, // $5,000/month
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Cardholder Statuses

| Status | Description |
|--------|-------------|
| `active` | Cardholder is active and cards can be used |
| `inactive` | Cardholder is deactivated; all cards are blocked |
| `blocked` | Blocked by Stripe for compliance reasons |

---

## Card Creation

### Virtual Card

Virtual cards are created instantly and can be used immediately for online purchases and digital wallets.

```typescript
const virtualCard = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'virtual',
    status: 'active',
    spending_controls: {
      spending_limits: [
        {
          amount: 100000, // $1,000 per transaction
          interval: 'per_authorization',
        },
        {
          amount: 500000, // $5,000 per month
          interval: 'monthly',
        },
      ],
    },
    metadata: {
      department: 'engineering',
      purpose: 'SaaS subscriptions',
    },
  },
  { stripeAccount: 'acct_xxx' }
);

// Retrieve card details (number, cvc, expiry) for virtual cards
const cardDetails = await stripe.issuing.cards.retrieve(
  virtualCard.id,
  { expand: ['number', 'cvc'] },
  { stripeAccount: 'acct_xxx' }
);

console.log('Card number:', cardDetails.number);
console.log('CVC:', cardDetails.cvc);
console.log('Exp:', `${cardDetails.exp_month}/${cardDetails.exp_year}`);
```

### Physical Card

Physical cards are manufactured and shipped to the cardholder's address.

```typescript
const physicalCard = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'physical',
    status: 'inactive', // activate after delivery
    shipping: {
      name: 'Jenny Rosen',
      address: {
        line1: '123 Main Street',
        city: 'San Francisco',
        state: 'CA',
        postal_code: '94111',
        country: 'US',
      },
      service: 'standard', // 'standard' | 'express' | 'priority'
    },
    spending_controls: {
      spending_limits: [
        { amount: 200000, interval: 'monthly' },
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Shipping Services

| Service | Delivery | Tracking |
|---------|----------|----------|
| `standard` | 5-8 business days | Limited |
| `express` | 2-3 business days | Yes |
| `priority` | 1-2 business days | Yes |

---

## Card Lifecycle

### Card Statuses

| Status | Description | Transitions |
|--------|-------------|-------------|
| `inactive` | Created but not yet activated (physical cards) | -> `active`, `canceled` |
| `active` | Card can be used for purchases | -> `inactive`, `canceled` |
| `canceled` | Permanently deactivated | Terminal |

### Activate a Physical Card

```typescript
// After cardholder receives the physical card
await stripe.issuing.cards.update(
  'ic_xxx',
  { status: 'active' },
  { stripeAccount: 'acct_xxx' }
);
```

### Deactivate (Freeze) a Card

```typescript
// Temporarily disable - can be re-enabled
await stripe.issuing.cards.update(
  'ic_xxx',
  { status: 'inactive' },
  { stripeAccount: 'acct_xxx' }
);
```

### Cancel a Card (Permanent)

```typescript
// Permanent cancellation - cannot be undone
await stripe.issuing.cards.update(
  'ic_xxx',
  { status: 'canceled' },
  { stripeAccount: 'acct_xxx' }
);
```

### Replace a Card

```typescript
// Issue replacement for lost/stolen/damaged/expired card
const replacement = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'physical',
    replacement_for: 'ic_xxx', // original card ID
    replacement_reason: 'lost', // 'lost' | 'stolen' | 'damaged' | 'expired'
    shipping: {
      name: 'Jenny Rosen',
      address: {
        line1: '123 Main Street',
        city: 'San Francisco',
        state: 'CA',
        postal_code: '94111',
        country: 'US',
      },
      service: 'express',
    },
  },
  { stripeAccount: 'acct_xxx' }
);

// Cancel the original card
await stripe.issuing.cards.update(
  'ic_xxx',
  { status: 'canceled' },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Spending Controls

Spending controls can be applied at both the **card** and **cardholder** level. When both exist, the most restrictive combination applies.

### Spending Limits

```typescript
await stripe.issuing.cards.update(
  'ic_xxx',
  {
    spending_controls: {
      spending_limits: [
        {
          amount: 5000,        // $50 per transaction
          interval: 'per_authorization',
        },
        {
          amount: 50000,       // $500 per day
          interval: 'daily',
        },
        {
          amount: 200000,      // $2,000 per week
          interval: 'weekly',
        },
        {
          amount: 500000,      // $5,000 per month
          interval: 'monthly',
        },
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Limit Intervals

| Interval | Description |
|----------|-------------|
| `per_authorization` | Per individual transaction |
| `daily` | Rolling 24-hour window |
| `weekly` | Rolling 7-day window |
| `monthly` | Rolling 30-day window |
| `yearly` | Rolling 365-day window |
| `all_time` | Lifetime of the card |

### Category Restrictions

Restrict spending to specific merchant categories (MCCs):

```typescript
// Allow only specific categories (whitelist approach)
await stripe.issuing.cards.update(
  'ic_xxx',
  {
    spending_controls: {
      allowed_categories: [
        'computer_software_stores',
        'digital_goods_applications',
        'professional_services',
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

```typescript
// Block specific categories (blacklist approach)
await stripe.issuing.cards.update(
  'ic_xxx',
  {
    spending_controls: {
      blocked_categories: [
        'gambling',
        'adult_entertainment',
        'alcoholic_beverages',
        'tobacco_stores',
        'dating_services',
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Geographic Restrictions

```typescript
await stripe.issuing.cards.update(
  'ic_xxx',
  {
    spending_controls: {
      allowed_merchant_countries: ['US', 'CA'], // only US and Canada
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Category-Specific Limits

```typescript
// Different limits for different merchant categories
await stripe.issuing.cards.update(
  'ic_xxx',
  {
    spending_controls: {
      spending_limits: [
        {
          amount: 100000, // $1,000/month for software
          interval: 'monthly',
          categories: ['computer_software_stores'],
        },
        {
          amount: 50000, // $500/month for travel
          interval: 'monthly',
          categories: ['airlines_air_carriers', 'lodging'],
        },
        {
          amount: 30000, // $300/month for meals
          interval: 'monthly',
          categories: ['eating_places_restaurants'],
        },
      ],
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Default Limits

Stripe enforces automatic defaults even if you do not set spending controls:
- **Per card daily limit**: $500 USD (unless configured otherwise)
- **Per authorization maximum**: $10,000 USD (not configurable)

### Processing Order

Spending controls are evaluated **before** real-time authorization webhooks. If spending controls decline a purchase, the `issuing_authorization.request` webhook is never sent.

---

## Real-Time Authorization

When a cardholder attempts a purchase, Stripe sends a synchronous webhook to your endpoint for real-time approval or decline.

### Webhook Setup

Configure a dedicated endpoint for `issuing_authorization.request` events. This is a **synchronous** webhook -- your response directly controls whether the transaction is approved or declined.

### Basic Authorization Handler

```typescript
import express from 'express';

const app = express();

app.post('/webhooks/issuing', express.raw({ type: 'application/json' }), async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.ISSUING_WEBHOOK_SECRET!
  );

  if (event.type === 'issuing_authorization.request') {
    const authorization = event.data.object as Stripe.Issuing.Authorization;

    const approved = await shouldApprove(authorization);

    // Direct webhook response (recommended)
    res.status(200).json({
      approved,
    });
    return;
  }

  res.json({ received: true });
});

async function shouldApprove(
  authorization: Stripe.Issuing.Authorization
): Promise<boolean> {
  const amount = authorization.pending_request?.amount ?? 0;
  const merchant = authorization.merchant_data;
  const card = authorization.card;

  // Custom business logic
  // 1. Check if merchant is allowed
  if (isBlockedMerchant(merchant.network_id)) return false;

  // 2. Check daily spend aggregation
  const dailySpend = await getDailySpend(card.id);
  if (dailySpend + amount > 100000) return false; // $1,000 daily custom limit

  // 3. Check if within business hours (optional)
  const hour = new Date().getHours();
  if (hour < 6 || hour > 22) return false; // block after-hours spending

  return true;
}
```

### Partial Authorization

If the authorization allows partial approval (e.g., fuel dispensers):

```typescript
if (event.type === 'issuing_authorization.request') {
  const authorization = event.data.object as Stripe.Issuing.Authorization;
  const requestedAmount = authorization.pending_request?.amount ?? 0;

  if (authorization.pending_request?.is_amount_controllable) {
    // Approve a partial amount
    const availableBudget = await getRemainingBudget(authorization.card.id);
    const approvedAmount = Math.min(requestedAmount, availableBudget);

    if (approvedAmount > 0) {
      res.status(200).json({
        approved: true,
        amount: approvedAmount,
      });
    } else {
      res.status(200).json({ approved: false });
    }
    return;
  }

  // Full amount approval/decline for non-controllable amounts
  res.status(200).json({ approved: true });
}
```

### Response Format

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `approved` | boolean | Yes | `true` to approve, `false` to decline |
| `amount` | integer | No | Custom hold amount (if `is_amount_controllable`) |
| `metadata` | object | No | Key-value pairs to store on the authorization |

### Response Headers

| Header | Required | Value |
|--------|----------|-------|
| Status code | Yes | `200` |
| `Stripe-Version` | Yes | Your API version (e.g., `2025-03-31.basil`) |
| `Content-Type` | Recommended | `application/json` |

### Timeout Behavior

- Stripe waits **2 seconds** for your response
- If no response within 2 seconds, Stripe applies your configured timeout behavior (default: decline)
- If the Issuing balance is insufficient, the webhook is not sent at all (auto-decline)

### Incremental Authorizations

Some merchants (hotels, car rentals) send incremental authorizations after the initial hold:

```typescript
if (event.type === 'issuing_authorization.request') {
  const authorization = event.data.object as Stripe.Issuing.Authorization;

  // Check if this is an incremental authorization
  if (authorization.pending_request?.is_amount_controllable) {
    const totalAmount = authorization.amount + (authorization.pending_request?.amount ?? 0);
    console.log('Incremental auth, new total:', totalAmount);
  }

  res.status(200).json({ approved: true });
}
```

### Monitoring Authorization Health

```typescript
// Also listen for created/updated to detect failures
if (event.type === 'issuing_authorization.created') {
  const authorization = event.data.object as Stripe.Issuing.Authorization;

  // Check if webhook had issues
  for (const history of authorization.request_history ?? []) {
    if (history.reason === 'webhook_error') {
      console.error('Webhook error:', history.reason_message);
      // Alert engineering team
    } else if (history.reason === 'webhook_timeout') {
      console.error('Webhook timed out for authorization:', authorization.id);
    }
  }
}
```

---

## Transactions

After an authorization is captured, a `Transaction` object is created.

### List Transactions

```typescript
const transactions = await stripe.issuing.transactions.list(
  {
    card: 'ic_xxx',
    limit: 50,
    created: {
      gte: Math.floor(Date.now() / 1000) - 30 * 24 * 60 * 60, // last 30 days
    },
  },
  { stripeAccount: 'acct_xxx' }
);

for (const txn of transactions.data) {
  console.log({
    id: txn.id,
    amount: txn.amount, // negative for purchases
    merchant: txn.merchant_data.name,
    category: txn.merchant_data.category,
    created: new Date(txn.created * 1000),
  });
}
```

---

## Disputes

When a cardholder disputes a transaction, create an Issuing Dispute.

### Dispute Lifecycle

```
┌──────────────┐     ┌───────────┐     ┌─────┐
│ unsubmitted  │────▶│ submitted │────▶│ won │  (terminal)
└──────────────┘     └───────────┘     └─────┘
       │                    │
       │                    └──────────▶ lost   (terminal)
       │
       └─────────────────────────────▶ expired  (terminal, 110 days)
```

### Create a Dispute

```typescript
const dispute = await stripe.issuing.disputes.create(
  {
    transaction: 'ipi_xxx',
    evidence: {
      reason: 'fraudulent',
      fraudulent: {
        explanation: 'Cardholder did not authorize this transaction.',
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Dispute Reasons

| Reason | When to Use | Key Evidence Fields |
|--------|-------------|---------------------|
| `fraudulent` | Unauthorized transaction | `explanation` |
| `not_received` | Goods/services never arrived | `product_type`, `product_description`, `expected_at` |
| `merchandise_not_as_described` | Wrong/defective goods | `received_at`, `return_status`, `explanation` |
| `service_not_as_described` | Service quality issues | `received_at`, `cancellation_reason`, `explanation` |
| `duplicate` | Charged twice | `original_transaction`, `card_statement`, `check_image` |
| `canceled` | Canceled order/service still charged | `product_type`, `cancellation_date`, `cancellation_reason` |
| `no_valid_authorization` | No authorization obtained | `explanation` |
| `other` | None of the above | `product_type`, `explanation` |

### Submit a Dispute

```typescript
// Disputes must be submitted after evidence is added
const submitted = await stripe.issuing.disputes.submit(
  'idp_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);
```

### Update Evidence Before Submission

```typescript
const updated = await stripe.issuing.disputes.update(
  'idp_xxx',
  {
    evidence: {
      reason: 'not_received',
      not_received: {
        expected_at: Math.floor(Date.now() / 1000) - 7 * 24 * 60 * 60, // 7 days ago
        explanation: 'Package tracking shows delivery attempted but item was not received.',
        product_description: 'Electronics - Wireless Mouse',
        product_type: 'merchandise',
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### For Treasury Platforms (ReceivedDebit Reference)

```typescript
// Platforms using Treasury reference ReceivedDebits instead of Transactions
const dispute = await stripe.issuing.disputes.create(
  {
    treasury: {
      received_debit: 'rd_xxx',
    },
    evidence: {
      reason: 'fraudulent',
      fraudulent: {
        explanation: 'Unauthorized charge to financial account.',
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Testing Disputes

```typescript
// Use explanation text to control test outcome
const winningDispute = await stripe.issuing.disputes.create(
  {
    transaction: 'ipi_xxx',
    evidence: {
      reason: 'fraudulent',
      fraudulent: {
        explanation: 'winning_evidence', // forces win in test mode
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);

const losingDispute = await stripe.issuing.disputes.create(
  {
    transaction: 'ipi_xxx',
    evidence: {
      reason: 'fraudulent',
      fraudulent: {
        explanation: 'losing_evidence', // forces loss in test mode
      },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

---

## Digital Wallets

Issued cards can be added to Apple Pay, Google Pay, and Samsung Pay.

### Provisioning Methods

| Method | Description |
|--------|-------------|
| Manual | Cardholder manually adds card in wallet app |
| In-app push | Platform app triggers wallet provisioning |
| Web push | Web-based wallet provisioning flow |

### Checking Wallet Eligibility

```typescript
const card = await stripe.issuing.cards.retrieve(
  'ic_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

// Check if card supports digital wallets
console.log('Wallets:', card.wallets);
// { apple_pay: { eligible: true, inactive_reason: null },
//   google_pay: { eligible: true, inactive_reason: null } }
```

---

## Testing

### Test Card Numbers

Use Stripe test mode to simulate card purchases. The test mode Issuing workflow mirrors production behavior.

### Simulate Authorization

```typescript
// Create a test authorization
const authorization = await stripe.testHelpers.issuing.authorizations.create(
  {
    card: 'ic_xxx',
    amount: 5000, // $50.00
    merchant_data: {
      category: 'eating_places_restaurants',
      name: 'Test Restaurant',
      network_id: 'TEST_MERCHANT',
      city: 'San Francisco',
      state: 'CA',
      country: 'US',
      postal_code: '94111',
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

### Capture Authorization

```typescript
await stripe.testHelpers.issuing.authorizations.capture(
  'iauth_xxx',
  { capture_amount: 5000 },
  { stripeAccount: 'acct_xxx' }
);
```

### CLI Testing

```bash
# Forward issuing webhooks locally
stripe listen --forward-to localhost:4242/webhooks/issuing

# Trigger a test authorization
stripe trigger issuing_authorization.request
```

---

## Webhooks Reference

### Card Events

| Event | Description |
|-------|-------------|
| `issuing_card.created` | Card created |
| `issuing_card.updated` | Card status changed (activated, deactivated, canceled) |

### Authorization Events

| Event | Description |
|-------|-------------|
| `issuing_authorization.request` | **Synchronous** - Real-time approval webhook |
| `issuing_authorization.created` | Authorization finalized (approved or declined) |
| `issuing_authorization.updated` | Incremental auth, partial reversal, or capture |

### Transaction Events

| Event | Description |
|-------|-------------|
| `issuing_transaction.created` | Transaction captured |
| `issuing_transaction.updated` | Transaction updated (e.g., refund applied) |

### Dispute Events

| Event | Description |
|-------|-------------|
| `issuing_dispute.created` | Dispute created |
| `issuing_dispute.updated` | Dispute evidence updated |
| `issuing_dispute.submitted` | Dispute submitted to network |
| `issuing_dispute.funds_reinstated` | Dispute won, funds returned |
| `issuing_dispute.funds_rescinded` | Dispute lost, no funds returned |
| `issuing_dispute.closed` | Dispute resolved |

### Cardholder Events

| Event | Description |
|-------|-------------|
| `issuing_cardholder.created` | Cardholder created |
| `issuing_cardholder.updated` | Cardholder updated |

---

## Common Pitfalls

1. **2-second webhook timeout.** Your authorization webhook must respond within 2 seconds or Stripe applies the default timeout behavior (approve or decline). Keep your handler fast -- avoid expensive database queries or external API calls in the critical path.

2. **Spending controls execute before webhooks.** If spending controls decline a transaction, the `issuing_authorization.request` webhook never fires. Debug spending control declines by checking `issuing_authorization.created` events with `approved: false`.

3. **Virtual card details require explicit expand.** To get the card number and CVC, you must expand `number` and `cvc` when retrieving the card. This is intentional for security.

4. **Physical cards start as `inactive`.** You must explicitly activate them after delivery. Attempting to use an inactive card will fail.

5. **Canceled cards are permanent.** There is no way to reactivate a canceled card. If you need to temporarily disable a card, use `inactive` status instead.

6. **Spending limits carry across replacement cards.** When a card is replaced, aggregate spending limits (daily, weekly, monthly) carry over to the replacement card. The counter does not reset.

7. **Authorization amount is not final.** The `amount` field on an authorization is the hold amount. The actual captured amount (on the Transaction) may be different (e.g., tip at a restaurant). Do not use authorization amounts for final accounting.

8. **Stripe-Version header is required.** When responding to `issuing_authorization.request`, you must include the `Stripe-Version` header. Missing this causes a `webhook_error`.

9. **Default spending limits exist.** Even without explicit controls, Stripe enforces a $500/day per-card default and a $10,000 per-authorization maximum. Configure explicit limits to override the daily default.

10. **Fraud disputes require card cancellation.** Before submitting a fraud dispute, the card must be canceled. Stripe rejects fraud disputes for active cards.

11. **Dispute window is 110 days.** Unsubmitted disputes automatically expire 110 days after the transaction date. Set up monitoring to alert on aging unsubmitted disputes.

12. **Partial authorization support varies.** Not all merchants support partial authorizations. Check `is_amount_controllable` before attempting to approve a partial amount. For fuel dispensers that do not support partial auth, you must either approve the network default or decline entirely.
