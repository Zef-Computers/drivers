---
title: Capture IP, Email, and Receipt at Purchase Time for Dispute Evidence
impact: HIGH
impactDescription: Missing customer data at purchase time means you have no evidence to submit when a dispute arrives months later
tags: disputes, evidence, prevention, data-collection
---

## Capture IP, Email, and Receipt at Purchase Time for Dispute Evidence

Collect customer IP address, email, shipping address, and send a receipt at the time of purchase. This data becomes your evidence if a dispute is filed weeks or months later. Without it, you have nothing to submit and will almost certainly lose the dispute.

**Incorrect (minimal data at purchase time):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  payment_method: 'pm_xxx',
  confirm: true,
  // No customer email, no IP, no shipping address
  // If disputed, you have no evidence to submit
});
```

**Correct (capture all evidence-relevant data at purchase):**
```typescript
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  customer: 'cus_123',
  receipt_email: 'jenny@example.com',

  // Shipping data for physical goods evidence
  shipping: {
    name: 'Jenny Rosen',
    phone: '+15555555555',
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
  },

  // Store IP and order context in metadata
  metadata: {
    customer_ip: req.ip,
    order_id: 'order_789',
    user_agent: req.headers['user-agent'],
  },

  // Clear statement descriptor reduces "unrecognized" disputes
  statement_descriptor: 'MYSTORE ORDER',
  statement_descriptor_suffix: 'ORD789',

  payment_method: 'pm_xxx',
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
});

// For digital goods: log access activity for future evidence
await logUserActivity({
  customerId: 'cus_123',
  action: 'purchase',
  ip: req.ip,
  paymentIntentId: paymentIntent.id,
  timestamp: new Date().toISOString(),
});
```

Reference: [Dispute prevention](https://docs.stripe.com/disputes/prevention)
