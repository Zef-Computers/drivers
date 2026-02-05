---
title: Request 3DS for Elevated Risk via Radar Rules
impact: HIGH
impactDescription: Processing elevated-risk payments without 3DS authentication exposes you to fraud liability with no issuer liability shift
tags: radar, 3ds, rules, authentication, sca
---

## Request 3DS for Elevated Risk via Radar Rules

Configure Radar rules to request 3D Secure authentication for payments flagged as elevated risk. 3DS shifts liability to the card issuer for authenticated transactions. Without it, you bear full fraud liability. Always exclude off-session payments (subscriptions) and digital wallets (Apple Pay/Google Pay) which have their own authentication.

**Incorrect (no 3DS enforcement for risky payments):**
```typescript
// Radar rule: (none configured)
// All payments processed without 3DS regardless of risk level
// Elevated-risk payments go through with full merchant liability
```

**Correct (3DS rule with proper exceptions):**
```
# Request 3DS for elevated risk on significant amounts
Request 3D Secure if :risk_level: = 'elevated' and :amount_in_usd: > 2500

# Request 3DS when card country mismatches IP country
Request 3D Secure if :card_country: != :ip_country:

# Block elevated risk that fails 3DS (with wallet exceptions)
Block if not :is_3d_secure: and :risk_level: != 'normal'
  and :amount_in_usd: > 2500
  and not :is_off_session:
  and :digital_wallet: != 'apple_pay'
  and not (:digital_wallet: = 'android_pay' and :has_cryptogram:)
```

```typescript
// Verify 3DS liability shift on the charge
const charge = await stripe.charges.retrieve('ch_xxx', {
  expand: ['payment_method_details'],
});

const threeDSecure = charge.payment_method_details?.card?.three_d_secure;
if (threeDSecure?.result === 'authenticated') {
  console.log('3DS authenticated - liability shift to issuer');
}
```

Reference: [Radar rules](https://docs.stripe.com/radar/rules)
