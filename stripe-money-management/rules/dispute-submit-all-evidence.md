---
title: Submit All Available Evidence Fields, Not Just Minimum
impact: HIGH
impactDescription: Submitting minimal evidence dramatically lowers win rates; every empty field is a missed opportunity to prove your case
tags: disputes, evidence, chargebacks, win-rate
---

## Submit All Available Evidence Fields, Not Just Minimum

Fill every evidence field you have data for. Card networks evaluate the totality of evidence. Submitting only a receipt when you also have shipping tracking, customer IP, activity logs, and communication records wastes evidence that could win the dispute. Use draft mode to build your case before final submission.

**Incorrect (minimal evidence submission):**
```typescript
await stripe.disputes.update('dp_xxx', {
  evidence: {
    product_description: 'Monthly subscription',
  },
  submit: true, // Submitted with almost no evidence
});
```

**Correct (comprehensive evidence for a fraud dispute):**
```typescript
// Build evidence in draft mode first
await stripe.disputes.update('dp_xxx', {
  evidence: {
    // Customer identity
    customer_name: 'Jenny Rosen',
    customer_email_address: 'jenny@example.com',
    customer_purchase_ip: '203.0.113.42',
    billing_address: '123 Main St, San Francisco, CA 94111',

    // Product/service proof
    product_description: 'SaaS Pro Plan - cloud storage',
    service_date: '2026-01-15',
    service_documentation: 'file_usage_logs_123',

    // Delivery proof (physical goods)
    shipping_tracking_number: '1Z999AA1012345678',
    shipping_carrier: 'UPS',
    shipping_date: '2026-01-15',
    shipping_documentation: 'file_delivery_confirmation_123',

    // Transaction proof
    receipt: 'file_receipt_123',

    // Digital goods: activity logs
    access_activity_log:
      '2026-01-15 10:30 UTC - Login from 203.0.113.42\n' +
      '2026-01-16 09:00 UTC - Uploaded 15 files\n' +
      '2026-01-20 14:00 UTC - Downloaded report\n' +
      'Total logins after purchase: 47',

    // Policy documentation
    refund_policy: 'file_refund_policy_123',
    refund_policy_disclosure: 'Shown on checkout page and order confirmation email',

    // Communication records
    customer_communication: 'file_email_thread_123',

    // Additional context
    uncategorized_text:
      'Customer actively used the service 47 times after purchase from the same IP.',
  },
  submit: false, // Draft first - review before submitting
});

// Submit when ready (cannot add more evidence after this)
await stripe.disputes.update('dp_xxx', {
  evidence: {},
  submit: true,
});
```

Reference: [Respond to disputes](https://docs.stripe.com/disputes/responding)
