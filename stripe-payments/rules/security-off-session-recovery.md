---
title: Implement Off-Session 3DS Recovery Flow
impact: HIGH
impactDescription: Off-session payments can require authentication; without a recovery flow, these payments fail permanently
tags: security, 3ds, off-session, recovery, authentication
---

## Implement Off-Session 3DS Recovery Flow

Off-session payments can trigger `authentication_required` errors. Always implement a recovery flow that brings the customer back online to complete 3DS.

**Incorrect (no recovery for authentication_required):**
```typescript
try {
  await stripe.paymentIntents.create({
    amount: 2000, currency: 'eur',
    customer: 'cus_xxx', payment_method: 'pm_xxx',
    off_session: true, confirm: true,
    automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
  });
} catch (err) {
  console.error('Payment failed:', err.message); // Customer never knows!
}
```

**Correct (recovery email on authentication_required):**
```typescript
try {
  await stripe.paymentIntents.create({
    amount: 2000, currency: 'eur',
    customer: 'cus_xxx', payment_method: 'pm_xxx',
    off_session: true, confirm: true,
    automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
  });
} catch (err) {
  if (err.code === 'authentication_required') {
    const piId = err.raw.payment_intent.id;
    const pi = await stripe.paymentIntents.retrieve(piId);
    await sendRecoveryEmail({
      customerEmail: 'customer@example.com',
      recoveryUrl: `https://example.com/recover?secret=${pi.client_secret}`,
    });
  } else if (err.code === 'card_declined') {
    await notifyPaymentFailed(err.raw.payment_intent.id);
  }
}
```

Reference: [Off-session payments](https://docs.stripe.com/payments/save-and-reuse#charge-off-session)
