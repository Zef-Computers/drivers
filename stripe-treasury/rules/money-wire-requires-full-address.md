---
title: Provide Complete Billing Address for Wire Transfers
impact: HIGH
impactDescription: Wire transfers fail without a full billing address, unlike ACH which only requires name
tags: money-movement, wire, billing-address
---

## Provide Complete Billing Address for Wire Transfers

Wire outbound payments and transfers require a complete billing address on the payment method, including line1, city, state, postal_code, and country. ACH transfers are more lenient, but wire will fail silently or error without full address details.

**Incorrect (minimal address for wire):**
```typescript
const payment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 1000000,
    currency: 'usd',
    destination_payment_method_data: {
      type: 'us_bank_account',
      us_bank_account: {
        routing_number: '021000021',
        account_number: '000123456789',
        account_holder_type: 'company',
      },
      billing_details: {
        name: 'Vendor Corp', // Missing address fields -- wire will fail
      },
    },
    destination_payment_method_options: {
      us_bank_account: { network: 'us_domestic_wire' },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

**Correct (full billing address for wire):**
```typescript
const payment = await stripe.treasury.outboundPayments.create(
  {
    financial_account: 'fa_xxx',
    amount: 1000000,
    currency: 'usd',
    destination_payment_method_data: {
      type: 'us_bank_account',
      us_bank_account: {
        routing_number: '021000021',
        account_number: '000123456789',
        account_holder_type: 'company',
      },
      billing_details: {
        name: 'Vendor Corp',
        address: {
          line1: '456 Market St',
          city: 'New York',
          state: 'NY',
          postal_code: '10001',
          country: 'US',
        },
      },
    },
    destination_payment_method_options: {
      us_bank_account: { network: 'us_domestic_wire' },
    },
  },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Outbound payments via wire](https://docs.stripe.com/treasury/money-movement/financial-accounts/out-of/outbound-payments)
