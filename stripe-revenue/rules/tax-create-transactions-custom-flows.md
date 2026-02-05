---
title: Create Tax Transactions After Custom Payment Flows
impact: HIGH
impactDescription: Forgetting to record tax transactions means tax amounts are missing from reports and filing
tags: tax, transactions, calculations, custom-flows
---

## Create Tax Transactions After Custom Payment Flows

When using the Tax Calculations API for custom payment flows (PaymentIntents without Checkout or Invoices), Stripe does not automatically record the tax. You must call `stripe.tax.transactions.createFromCalculation()` after the payment succeeds. Without this step, the tax you calculated and charged is invisible to Stripe Tax reporting.

**Incorrect:**
```typescript
// Calculate tax and charge the customer, but never record the transaction
const calculation = await stripe.tax.calculations.create({
  currency: 'usd',
  line_items: [{ amount: 2900, reference: 'pro_plan', tax_code: 'txcd_10103001' }],
  customer_details: {
    address: { country: 'US', state: 'CA', postal_code: '94111' },
    address_source: 'billing',
  },
});

const paymentIntent = await stripe.paymentIntents.create({
  amount: calculation.amount_total,
  currency: 'usd',
});
// Tax is charged but never recorded for reporting!
```

**Correct:**
```typescript
const calculation = await stripe.tax.calculations.create({
  currency: 'usd',
  line_items: [{ amount: 2900, reference: 'pro_plan', tax_code: 'txcd_10103001' }],
  customer_details: {
    address: { country: 'US', state: 'CA', postal_code: '94111' },
    address_source: 'billing',
  },
});

const paymentIntent = await stripe.paymentIntents.create({
  amount: calculation.amount_total,
  currency: 'usd',
  metadata: { tax_calculation_id: calculation.id },
});

// After payment succeeds (in webhook handler):
const transaction = await stripe.tax.transactions.createFromCalculation({
  calculation: calculation.id,
  reference: `order_${orderId}`,
});
```

Reference: [Tax transactions](https://docs.stripe.com/tax/custom#tax-transaction)
