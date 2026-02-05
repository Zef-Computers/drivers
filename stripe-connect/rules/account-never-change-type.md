---
title: "Account Type Is Permanent"
impact: "high"
impactDescription: "There is no API to change account type after creation. Choosing wrong requires creating a new account and migrating all data."
tags: ["stripe-connect", "accounts", "immutable"]
---

Account type (Standard, Express, Custom) cannot be changed after creation. Country selection is also permanent. Confirm both before creating the account. If you need to change type, you must create a new account, migrate data (customers, subscriptions), update all references, and deauthorize the old account.

## Incorrect

```typescript
// Creating account without confirming type and country with the user
const account = await stripe.accounts.create({
  type: 'express',
  country: 'US', // What if the seller is in UK?
  email: 'seller@example.com',
});

// Later trying to change type -- this is impossible
// await stripe.accounts.update(account.id, { type: 'custom' }); // ERROR
```

## Correct

```typescript
// Confirm country and type before creation
async function createConnectedAccount(
  email: string,
  country: string,
  accountType: 'standard' | 'express' | 'custom',
) {
  // Validate country is supported
  // Confirm account type matches platform requirements
  const account = await stripe.accounts.create({
    type: accountType,
    country, // Confirmed with the user
    email,
    capabilities: {
      card_payments: { requested: true },
      transfers: { requested: true },
    },
  });

  return account;
}
```
