---
title: Collect Customer Address for Accurate Tax Calculation
impact: HIGH
impactDescription: Missing address causes tax calculation to fail or return zero tax
tags: tax, address, customers, checkout
---

## Collect Customer Address for Accurate Tax Calculation

Stripe Tax requires the customer's address to determine jurisdiction and calculate the correct tax rate. Without an address, tax calculation fails silently or returns zero. For Checkout Sessions, use `customer_update: { address: 'auto' }` or `shipping_address_collection`. For API-driven flows, set the address on the Customer object before creating a taxed invoice.

**Incorrect:**
```typescript
// No address collection -- tax calculation will fail or return zero
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  automatic_tax: { enabled: true },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

**Correct:**
```typescript
// For digital goods -- collect billing address
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  automatic_tax: { enabled: true },
  customer_update: { address: 'auto' },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});

// For physical goods -- collect shipping address
const physicalSession = await stripe.checkout.sessions.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  mode: 'payment',
  automatic_tax: { enabled: true },
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'DE', 'FR'],
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

Reference: [Customer address for tax](https://docs.stripe.com/tax/customer-locations)
