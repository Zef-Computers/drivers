---
title: Monitor and Handle Negative Balance Scenarios
impact: HIGH
impactDescription: Unmonitored negative balances halt all automatic payouts and may trigger Stripe to request manual top-ups or restrict your account
tags: balance, negative, monitoring, alerts
---

## Monitor and Handle Negative Balance Scenarios

Your Stripe balance can go negative from refunds, disputes, or failed payouts. When negative, automatic payouts halt and Stripe deducts from future incoming payments. If the negative balance persists, Stripe may request a manual bank transfer top-up. Monitor the `balance.available` webhook and set threshold alerts.

**Incorrect (no negative balance monitoring):**
```typescript
// No monitoring - negative balance discovered only when payouts stop
// or Stripe sends an urgent email requesting a top-up
const refund = await stripe.refunds.create({
  payment_intent: 'pi_xxx',
  amount: 100000, // $1,000 refund with no balance check
});
```

**Correct (proactive monitoring and safe refund logic):**
```typescript
// Webhook handler for balance changes
async function handleBalanceWebhook(event: Stripe.Event) {
  if (event.type === 'balance.available') {
    const balance = event.data.object as Stripe.Balance;

    for (const b of balance.available) {
      if (b.amount < 0) {
        await alertFinanceTeam({
          currency: b.currency,
          amount: b.amount,
          message: `Negative ${b.currency.toUpperCase()} balance: $${b.amount / 100}`,
          actions: [
            'Pause non-critical refund processing',
            'Review dispute exposure',
            'Consider manual balance top-up',
          ],
        });
      } else if (b.amount < 100000) { // Below $1,000 threshold
        await alertFinanceTeam({
          currency: b.currency,
          amount: b.amount,
          message: `Low ${b.currency.toUpperCase()} balance warning: $${b.amount / 100}`,
        });
      }
    }
  }
}

// Check balance before issuing refunds
async function safeRefund(paymentIntentId: string, amount?: number) {
  const balance = await stripe.balance.retrieve();
  const available = balance.available.find((b) => b.currency === 'usd')?.amount ?? 0;
  const refundAmount = amount ?? 0;

  if (available < refundAmount) {
    console.warn(`Insufficient balance: $${available / 100} < $${refundAmount / 100}`);
    await queueRefundForLater(paymentIntentId, refundAmount);
    return null;
  }

  return stripe.refunds.create({
    payment_intent: paymentIntentId,
    ...(amount ? { amount } : {}),
  });
}
```

Reference: [Negative balances](https://docs.stripe.com/balance/negative-balances)
