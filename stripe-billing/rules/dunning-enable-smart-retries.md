---
title: Enable Smart Retries for ML-Optimized Retry Timing
impact: HIGH
impactDescription: Fixed retry schedules miss optimal retry windows, while Smart Retries use ML to pick the best time, recovering up to 38% more failed payments
tags: dunning, smart-retries, recovery, revenue
---

## Enable Smart Retries for ML-Optimized Retry Timing

Enable Stripe Smart Retries (Dashboard > Billing > Revenue recovery) instead of using a fixed retry schedule. Smart Retries use machine learning to determine the optimal retry time based on card type, bank patterns, time of day, and historical success rates.

**Incorrect (manual retry on fixed schedule):**
```typescript
// Fixed schedule misses optimal retry windows
// Day 1: retry (might catch insufficient funds again)
// Day 3: retry (still wrong time)
// Day 7: give up

// Or worse - immediate manual retry on failure:
case 'invoice.payment_failed':
  await stripe.invoices.pay(invoice.id); // Retrying immediately rarely works
  break;
```

**Correct (Smart Retries + webhook monitoring):**
```typescript
// Smart Retries configured in Dashboard: Billing > Revenue recovery > Retries
// Recommended: 8 retries within 2 weeks

// Your webhook monitors progress, not controls timing:
case 'invoice.payment_failed':
  const invoice = event.data.object;

  // Check if retries are still scheduled
  if (invoice.next_payment_attempt) {
    // Smart Retries will handle timing - just notify customer
    await sendPaymentFailedEmail(invoice.customer, invoice.attempt_count);
  } else {
    // All retries exhausted - handle churn
    await handleFinalFailure(invoice);
  }
  break;
```

Reference: [Smart Retries](https://docs.stripe.com/billing/revenue-recovery/smart-retries)
