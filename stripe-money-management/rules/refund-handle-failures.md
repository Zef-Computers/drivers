---
title: Implement Refund Failure Webhook Handler
impact: HIGH
impactDescription: Unhandled refund failures leave customers without their money while funds silently return to your balance
tags: refunds, webhooks, failures, error-handling
---

## Implement Refund Failure Webhook Handler

Refund failures return the amount to your Stripe balance, but the customer has not received their money. You must listen for `charge.refund.updated` webhooks with failure status and take corrective action. Non-card refunds fail immediately on insufficient balance; card refunds queue as pending.

**Incorrect (no refund failure handling):**
```typescript
// Fire-and-forget refund with no webhook handler
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  reason: 'requested_by_customer',
});
// If this fails silently, customer never gets their money
// No webhook handler to detect the failure
```

**Correct (handle refund failures via webhook):**
```typescript
async function handleRefundWebhook(event: Stripe.Event) {
  if (event.type === 'charge.refund.updated') {
    const refund = event.data.object as Stripe.Refund;

    if (refund.status === 'failed') {
      console.error(`Refund ${refund.id} failed: ${refund.failure_reason}`);

      // Amount is back in your balance via failure_balance_transaction
      if (refund.failure_balance_transaction) {
        const bt = await stripe.balanceTransactions.retrieve(
          refund.failure_balance_transaction
        );
        console.log(`$${bt.amount / 100} returned to balance`);
      }

      switch (refund.failure_reason) {
        case 'expired_or_canceled_card':
          // Issuer usually routes to new card; if not, offer alternative
          await issueAlternativeRefund(refund);
          break;
        case 'insufficient_funds':
          await scheduleRefundRetry(refund);
          break;
        case 'charge_for_pending_refund_disputed':
          // Dispute takes precedence - handle via dispute flow
          break;
        default:
          await alertSupportTeam(refund);
      }
    }
  }
}
```

Reference: [Refund failures](https://docs.stripe.com/refunds#failed-refunds)
