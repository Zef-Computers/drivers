---
title: Always Specify Refund Reason for Analytics
impact: MEDIUM
impactDescription: Missing refund reasons degrade Stripe analytics, weaken dispute prevention, and lose audit trail context
tags: refunds, reason, analytics, radar
---

## Always Specify Refund Reason for Analytics

Provide a `reason` on every refund. Stripe uses reasons for analytics, dispute prevention scoring, and Radar learning. The three valid reasons are `duplicate`, `fraudulent`, and `requested_by_customer`. Use metadata for additional context beyond these three categories.

**Incorrect (refund without reason):**
```typescript
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: 500,
});
// No reason provided - Stripe cannot learn from this refund
// Analytics and dispute prevention degraded
```

**Correct (refund with reason and context metadata):**
```typescript
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: 500,
  reason: 'requested_by_customer',
  metadata: {
    order_id: 'order_789',
    return_reason: 'wrong_size',
    agent_id: 'support_42',
    ticket_id: 'zendesk_12345',
  },
});

// CAUTION: 'fraudulent' adds card fingerprint + email to Radar block lists
// Only use for confirmed fraud, never for general refund requests
const fraudRefund = await stripe.refunds.create({
  payment_intent: 'pi_fraud_xxx',
  reason: 'fraudulent', // Only for confirmed fraud
});
```

Reference: [Create a refund](https://docs.stripe.com/api/refunds/create)
