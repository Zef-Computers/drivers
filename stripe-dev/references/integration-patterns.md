# Stripe Integration Patterns

## Table of Contents
- [Full-Stack Integration Architecture](#full-stack-integration-architecture)
- [Common Multi-Product Patterns](#common-multi-product-patterns)
- [Webhook Architecture](#webhook-architecture)
- [Database Schema Patterns](#database-schema-patterns)
- [Security Best Practices](#security-best-practices)
- [Migration Patterns](#migration-patterns)

## Full-Stack Integration Architecture

### Recommended Stack
```
Frontend (React/Next.js)
├── @stripe/stripe-js (loadStripe)
├── @stripe/react-stripe-js (Elements, PaymentElement)
└── Calls your API for server-side operations

Backend (Node.js/Express/Next.js API)
├── stripe (Node SDK)
├── Creates PaymentIntents, Subscriptions, etc.
├── Handles webhooks
└── Syncs Stripe state to your database

Database
├── customers table (stripe_customer_id)
├── subscriptions table (stripe_subscription_id, status)
├── payments table (stripe_payment_intent_id, status)
└── connected_accounts table (stripe_account_id) [if Connect]
```

### Install
```bash
# Backend
npm install stripe

# Frontend
npm install @stripe/stripe-js @stripe/react-stripe-js
```

### Environment Variables
```env
STRIPE_SECRET_KEY=sk_test_xxx          # Server only
STRIPE_PUBLISHABLE_KEY=pk_test_xxx      # Client safe
STRIPE_WEBHOOK_SECRET=whsec_xxx         # Server only
STRIPE_CONNECT_WEBHOOK_SECRET=whsec_xxx # If using Connect
```

## Common Multi-Product Patterns

### SaaS with Subscriptions + One-Time Add-ons
```
stripe-billing (subscriptions) + stripe-payments (one-time charges)
```
- Use Billing for recurring plans
- Use separate PaymentIntents for one-time purchases
- Share the same Customer object

### Marketplace with Platform Fees
```
stripe-connect (accounts) + stripe-payments (charges) + stripe-money-management (payouts)
```
- Connect for seller accounts
- Destination charges for payments
- Monitor payouts and disputes

### SaaS with Embedded Finance
```
stripe-billing (subscriptions) + stripe-connect (accounts) + stripe-treasury (financial accounts)
```
- Billing for your SaaS revenue
- Connect + Treasury for user wallets
- Issuing for user debit cards

### E-Commerce with Tax and Revenue Recognition
```
stripe-payments (checkout) + stripe-revenue (tax + recognition)
```
- Checkout for payment collection
- Stripe Tax for automatic calculation
- Revenue Recognition for accounting

## Webhook Architecture

### Single Endpoint Pattern (Simple)
```typescript
// /api/webhooks/stripe
export default async function handler(req, res) {
  const event = stripe.webhooks.constructEvent(buf, sig, secret);

  const handlers = {
    'payment_intent.succeeded': handlePaymentSuccess,
    'customer.subscription.created': handleSubCreated,
    'customer.subscription.updated': handleSubUpdated,
    'customer.subscription.deleted': handleSubDeleted,
    'invoice.paid': handleInvoicePaid,
    'invoice.payment_failed': handleInvoiceFailed,
    'charge.dispute.created': handleDisputeCreated,
  };

  const handler = handlers[event.type];
  if (handler) await handler(event.data.object);

  res.json({ received: true });
}
```

### Multi-Endpoint Pattern (Complex / Connect)
```
/api/webhooks/stripe          → Account events (your platform)
/api/webhooks/stripe-connect  → Connected account events
```

### Idempotent Handler Pattern
```typescript
async function handlePaymentSuccess(paymentIntent) {
  // Check if already processed
  const existing = await db.payments.findByStripeId(paymentIntent.id);
  if (existing?.status === 'fulfilled') return; // Already handled

  // Process
  await db.payments.upsert({
    stripe_id: paymentIntent.id,
    amount: paymentIntent.amount,
    status: 'fulfilled',
  });

  await fulfillOrder(paymentIntent.metadata.order_id);
}
```

## Database Schema Patterns

### Core Tables
```sql
-- Customers (1:1 with Stripe Customer)
CREATE TABLE customers (
  id UUID PRIMARY KEY,
  email VARCHAR(255) NOT NULL,
  stripe_customer_id VARCHAR(255) UNIQUE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Subscriptions (synced via webhooks)
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY,
  customer_id UUID REFERENCES customers(id),
  stripe_subscription_id VARCHAR(255) UNIQUE,
  stripe_price_id VARCHAR(255),
  status VARCHAR(50), -- active, past_due, canceled, etc.
  current_period_start TIMESTAMP,
  current_period_end TIMESTAMP,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Payments (synced via webhooks)
CREATE TABLE payments (
  id UUID PRIMARY KEY,
  customer_id UUID REFERENCES customers(id),
  stripe_payment_intent_id VARCHAR(255) UNIQUE,
  amount INTEGER, -- in cents
  currency VARCHAR(3),
  status VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Connect Tables (if marketplace)
```sql
-- Connected Accounts
CREATE TABLE connected_accounts (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  stripe_account_id VARCHAR(255) UNIQUE,
  charges_enabled BOOLEAN DEFAULT FALSE,
  payouts_enabled BOOLEAN DEFAULT FALSE,
  onboarding_complete BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Security Best Practices

1. **Never expose secret keys** - Only publishable keys on client
2. **Always verify webhooks** - Use constructEvent with signing secret
3. **Use restricted keys** - Create keys with only needed permissions
4. **Validate amounts server-side** - Never trust client-sent amounts
5. **Use HTTPS everywhere** - Required for Stripe.js
6. **PCI compliance** - Use Stripe Elements/Checkout to avoid handling card data
7. **Idempotency keys** - On all write operations
8. **Rate limiting** - Stripe limits to 100 reads/sec, 25 writes/sec per key

## Migration Patterns

### From Stripe Checkout to Custom Elements
1. Keep Checkout for simple flows
2. Add PaymentElement for custom UX
3. Share same backend PaymentIntent creation
4. Migrate gradually per flow

### Adding Connect to Existing App
1. Create platform account settings in Dashboard
2. Add connected account creation flow
3. Modify existing charges to use destination
4. Add Connect webhook endpoint
5. Implement payout monitoring

### Adding Treasury to Connect Platform
1. Apply for Treasury access
2. Enable treasury capability on connected accounts
3. Create financial accounts per connected account
4. Build money movement UI
5. Optionally add Issuing for cards
