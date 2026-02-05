---
title: Validate Minimum Charge Amounts Per Currency
impact: HIGH
impactDescription: Charges below the currency minimum are rejected by the API, causing checkout failures and poor user experience
tags: currency, minimum, validation, amounts
---

## Validate Minimum Charge Amounts Per Currency

Each currency has its own minimum charge amount enforced by Stripe. Validate amounts before creating PaymentIntents to provide a clear error message instead of an API rejection at checkout time. The minimum varies significantly by currency (e.g., USD $0.50, HKD $4.00, MXN $10.00).

**Incorrect (no minimum validation):**
```typescript
// Directly creating payment without checking minimum
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10, // 10 cents - below most minimums
  currency: 'usd',
  payment_method: 'pm_xxx',
  confirm: true,
});
// API throws: "Amount must be at least 50 cents"
// Customer sees a generic error at checkout
```

**Correct (validate minimum before creating charge):**
```typescript
const MINIMUMS: Record<string, number> = {
  usd: 50, eur: 50, gbp: 30, jpy: 50, cad: 50, aud: 50,
  chf: 50, sek: 300, nok: 300, dkk: 250, hkd: 400,
  sgd: 50, mxn: 1000, brl: 50, inr: 50, myr: 200,
  pln: 200, huf: 17500, nzd: 50, ron: 200, thb: 1000,
};

function validateChargeAmount(amount: number, currency: string): string | null {
  const min = MINIMUMS[currency.toLowerCase()];
  if (min === undefined) return null; // Unknown currency, let Stripe validate

  if (amount < min) {
    return `Minimum charge for ${currency.toUpperCase()} is ${min}`;
  }
  return null;
}

// Validate before creating the PaymentIntent
const error = validateChargeAmount(requestedAmount, currency);
if (error) {
  return res.status(400).json({ error });
}

const paymentIntent = await stripe.paymentIntents.create({
  amount: requestedAmount,
  currency,
  payment_method: 'pm_xxx',
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
});
```

Reference: [Minimum charge amounts](https://docs.stripe.com/currencies#minimum-and-maximum-charge-amounts)
