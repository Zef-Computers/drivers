---
title: Implement Radar Sessions for Better Fraud Detection
impact: HIGH
impactDescription: Without Radar Sessions, fraud detection lacks device fingerprinting and behavioral signals, significantly reducing ML accuracy
tags: radar, sessions, device-fingerprint, stripe-js
---

## Implement Radar Sessions for Better Fraud Detection

Include Stripe.js on your checkout page to enable Radar Sessions. Radar Sessions collect device fingerprint, browser signals, and behavioral data that significantly improve ML fraud scoring. Without them, Radar operates with network-level data only, missing critical device-level signals.

**Incorrect (server-side only with no client signals):**
```typescript
// Server creates PaymentIntent without any client-side Stripe.js
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: 'usd',
  payment_method: 'pm_xxx',
  confirm: true,
  // No device fingerprint, no behavioral data
  // Radar ML models have significantly less signal
});
```

**Correct (Stripe.js loaded for Radar Sessions):**
```tsx
// Client-side: Stripe.js automatically creates Radar Sessions
import { loadStripe } from '@stripe/stripe-js';
import { Elements, PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js';

// Loading Stripe.js enables automatic Radar Session collection
const stripePromise = loadStripe('pk_live_xxx');

function CheckoutForm() {
  const stripe = useStripe();
  const elements = useElements();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    // confirmPayment automatically includes Radar Session data
    const { error } = await stripe!.confirmPayment({
      elements: elements!,
      confirmParams: { return_url: 'https://example.com/complete' },
    });
    if (error) console.error(error.message);
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button>Pay</button>
    </form>
  );
}

function App({ clientSecret }: { clientSecret: string }) {
  return (
    <Elements stripe={stripePromise} options={{ clientSecret }}>
      <CheckoutForm />
    </Elements>
  );
}
```

Reference: [Radar Sessions](https://docs.stripe.com/radar/radar-session)
