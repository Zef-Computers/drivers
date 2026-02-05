---
title: Cancel Card Before Submitting Fraud Disputes
impact: HIGH
impactDescription: Stripe rejects fraud disputes for cards that are still active
tags: issuing, disputes, fraud, card-lifecycle
---

## Cancel Card Before Submitting Fraud Disputes

Before submitting a fraud dispute, the associated card must be canceled. Stripe rejects fraud disputes for active cards as a security measure. Note that cancellation is permanent -- use `inactive` for temporary freezes.

**Incorrect (submit fraud dispute with active card):**
```typescript
// This will be rejected -- card is still active
const dispute = await stripe.issuing.disputes.create(
  {
    transaction: 'ipi_xxx',
    evidence: {
      reason: 'fraudulent',
      fraudulent: { explanation: 'Unauthorized transaction' },
    },
  },
  { stripeAccount: 'acct_xxx' }
);

await stripe.issuing.disputes.submit('idp_xxx', {}, { stripeAccount: 'acct_xxx' });
```

**Correct (cancel card first, then dispute):**
```typescript
// Step 1: Cancel the compromised card
await stripe.issuing.cards.update(
  'ic_xxx',
  { status: 'canceled' },
  { stripeAccount: 'acct_xxx' }
);

// Step 2: Create and submit the fraud dispute
const dispute = await stripe.issuing.disputes.create(
  {
    transaction: 'ipi_xxx',
    evidence: {
      reason: 'fraudulent',
      fraudulent: { explanation: 'Unauthorized transaction' },
    },
  },
  { stripeAccount: 'acct_xxx' }
);

await stripe.issuing.disputes.submit(dispute.id, {}, { stripeAccount: 'acct_xxx' });

// Step 3: Issue a replacement card
const replacement = await stripe.issuing.cards.create(
  {
    cardholder: 'ich_xxx',
    currency: 'usd',
    type: 'virtual',
    replacement_for: 'ic_xxx',
    replacement_reason: 'stolen',
  },
  { stripeAccount: 'acct_xxx' }
);
```

Reference: [Issuing disputes](https://docs.stripe.com/issuing/disputes)
