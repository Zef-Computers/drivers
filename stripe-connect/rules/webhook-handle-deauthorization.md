---
title: "Handle account.application.deauthorized Events"
impact: "high"
impactDescription: "Standard accounts can disconnect at any time. Without handling, your platform continues trying to create charges that fail."
tags: ["stripe-connect", "webhooks", "deauthorization", "standard"]
---

Standard accounts can disconnect from your platform at any time via their Stripe Dashboard. Listen for `account.application.deauthorized` webhooks and immediately mark the account as disconnected. Stop creating charges for disconnected accounts -- API calls using their `stripeAccount` will fail after deauthorization.

## Incorrect

```typescript
// No deauthorization handling -- charges fail silently
async function chargeCustomer(connectedAccountId: string, amount: number) {
  // This will fail if account was deauthorized
  const pi = await stripe.paymentIntents.create(
    { amount, currency: 'usd' },
    { stripeAccount: connectedAccountId },
  );
  return pi;
}
```

## Correct

```typescript
// Handle deauthorization in webhook
case 'account.application.deauthorized': {
  const accountId = event.account!;
  await db.connectedAccounts.markDisconnected(accountId);
  await stopScheduledCharges(accountId);
  break;
}

// Check before creating charges
async function chargeCustomer(connectedAccountId: string, amount: number) {
  const connection = await db.connectedAccounts.findByStripeId(connectedAccountId);
  if (!connection || connection.status !== 'active') {
    throw new Error('Connected account is not active');
  }

  return stripe.paymentIntents.create(
    { amount, currency: 'usd' },
    { stripeAccount: connectedAccountId },
  );
}
```
