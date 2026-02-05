---
title: Proactively Refund on Early Fraud Warnings to Prevent Chargebacks
impact: HIGH
impactDescription: Approximately 80% of early fraud warnings escalate to disputes - proactive refunds avoid dispute fees and protect your dispute rate
tags: disputes, early-fraud-warning, prevention, radar
---

## Proactively Refund on Early Fraud Warnings to Prevent Chargebacks

Early Fraud Warnings (EFWs) from Visa, Mastercard, and JCB indicate a payment is likely fraudulent. Roughly 80% of unactioned EFWs escalate to formal disputes. A proactive refund on an EFW avoids the dispute fee, does not count against your dispute rate, and prevents the chargeback entirely.

**Incorrect (ignoring early fraud warnings):**
```typescript
// No handler for radar.early_fraud_warning.created
// 80% of these will become disputes with fees and risk to dispute rate
```

**Correct (handle EFW with proactive refund):**
```typescript
async function handleEarlyFraudWarning(event: Stripe.Event) {
  const warning = event.data.object as Stripe.Radar.EarlyFraudWarning;

  console.log('Early fraud warning:', {
    chargeId: warning.charge,
    fraudType: warning.fraud_type,
    actionable: warning.actionable,
  });

  if (warning.actionable) {
    const charge = await stripe.charges.retrieve(warning.charge as string);

    if (!charge.refunded && !charge.disputed) {
      // Proactive refund avoids dispute fee and protects dispute rate
      const refund = await stripe.refunds.create({
        charge: warning.charge as string,
        reason: 'fraudulent',
        metadata: {
          efw_id: warning.id,
          efw_fraud_type: warning.fraud_type,
          action: 'proactive_refund',
        },
      });
      console.log(`Proactively refunded ${warning.charge}: ${refund.id}`);
    }
  } else {
    // Non-actionable: log and monitor
    await flagForReview(warning);
  }
}
```

Reference: [Early fraud warnings](https://docs.stripe.com/disputes/measuring#early-fraud-warnings)
