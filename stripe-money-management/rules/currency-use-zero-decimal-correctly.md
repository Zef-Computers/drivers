---
title: Handle Zero-Decimal Currencies Like JPY Correctly
impact: HIGH
impactDescription: Treating zero-decimal currencies as two-decimal results in charges 100x too large (charging 199,900 JPY instead of 1,999 JPY)
tags: currency, zero-decimal, jpy, formatting
---

## Handle Zero-Decimal Currencies Like JPY Correctly

Zero-decimal currencies (JPY, KRW, VND, etc.) use whole units in the Stripe API. For JPY, `amount: 3000` means 3,000 yen, not 30.00 yen. Multiplying by 100 as you would for USD results in a charge 100x larger than intended. Always use a currency-aware conversion function.

**Incorrect (applying USD-style multiplier to JPY):**
```typescript
// Treating JPY like USD - WRONG! Charges 100x too much
const displayPrice = 3000; // 3,000 JPY
const stripeAmount = displayPrice * 100; // 300000 = 300,000 JPY!

const paymentIntent = await stripe.paymentIntents.create({
  amount: stripeAmount, // Customer charged 300,000 JPY instead of 3,000 JPY
  currency: 'jpy',
  payment_method: 'pm_xxx',
  confirm: true,
});
```

**Correct (currency-aware amount conversion):**
```typescript
const ZERO_DECIMAL_CURRENCIES = new Set([
  'bif', 'clp', 'djf', 'gnf', 'jpy', 'kmf', 'krw', 'mga',
  'pyg', 'rwf', 'ugx', 'vnd', 'vuv', 'xaf', 'xof', 'xpf',
]);

function toStripeAmount(displayAmount: number, currency: string): number {
  if (ZERO_DECIMAL_CURRENCIES.has(currency.toLowerCase())) {
    return Math.round(displayAmount); // 3000 JPY -> 3000
  }
  return Math.round(displayAmount * 100); // $19.99 -> 1999
}

function fromStripeAmount(stripeAmount: number, currency: string): number {
  if (ZERO_DECIMAL_CURRENCIES.has(currency.toLowerCase())) {
    return stripeAmount; // 3000 -> 3000 JPY
  }
  return stripeAmount / 100; // 1999 -> $19.99
}

// Usage
const jpyPayment = await stripe.paymentIntents.create({
  amount: toStripeAmount(3000, 'jpy'), // 3000 (correct: 3,000 JPY)
  currency: 'jpy',
  payment_method: 'pm_xxx',
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
});

const usdPayment = await stripe.paymentIntents.create({
  amount: toStripeAmount(19.99, 'usd'), // 1999 (correct: $19.99)
  currency: 'usd',
  payment_method: 'pm_xxx',
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
});
```

Reference: [Zero-decimal currencies](https://docs.stripe.com/currencies#zero-decimal)
