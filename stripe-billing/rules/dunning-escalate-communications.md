---
title: Escalate Dunning Communications Over Time
impact: MEDIUM
impactDescription: Sending the same generic failure email on every retry attempt causes notification fatigue and does not motivate customers to update their payment method
tags: dunning, communications, retention, recovery
---

## Escalate Dunning Communications Over Time

Escalate the urgency and channel of customer communications as retry attempts progress. First failure gets a gentle email; later failures add in-app banners and feature restrictions to motivate payment method updates.

**Incorrect (same email every time):**
```typescript
case 'invoice.payment_failed':
  // Same generic email whether it is the 1st or 5th failure
  await sendEmail(invoice.customer, 'payment-failed');
  break;
```

**Correct (escalating communication):**
```typescript
case 'invoice.payment_failed':
  const invoice = event.data.object;
  const portalUrl = await getPortalUrl(invoice.customer, 'payment_method_update');

  if (invoice.attempt_count === 1) {
    // Day 0: Gentle notification
    await sendEmail(invoice.customer, 'payment-failed-gentle', { portalUrl });
  } else if (invoice.attempt_count === 2) {
    // Day 3: Urgent + in-app banner
    await sendEmail(invoice.customer, 'payment-failed-urgent', { portalUrl });
    await showInAppBanner(invoice.customer, 'warning');
  } else if (invoice.attempt_count >= 3) {
    // Day 7+: Final warning + feature restriction
    await sendEmail(invoice.customer, 'payment-failed-final', { portalUrl });
    await showInAppBanner(invoice.customer, 'critical');
    await restrictFeatures(invoice.customer);
  }

  if (!invoice.next_payment_attempt) {
    await handleChurn(invoice.customer);
  }
  break;
```

Reference: [Revenue recovery](https://docs.stripe.com/billing/revenue-recovery)
