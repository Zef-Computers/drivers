---
title: Protect the Client Secret
impact: HIGH
impactDescription: Exposing the client secret allows unauthorized access to payment details and enables payment manipulation
tags: security, client-secret, payment-intents
---

## Protect the Client Secret

The `client_secret` grants access to the PaymentIntent from the client. Never log it, embed it in URLs, or expose it beyond the customer's browser session.

**Incorrect (exposed in URL or logs):**
```typescript
// Never put client_secret in URLs
res.redirect(`/checkout?secret=${paymentIntent.client_secret}`);

// Never log it
console.log('Created PI:', paymentIntent.client_secret);

// Never store in localStorage
localStorage.setItem('secret', paymentIntent.client_secret);
```

**Correct (delivered via API, used only in memory):**
```typescript
// Server: return via JSON over HTTPS
app.post('/create-payment-intent', async (req, res) => {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 2000,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  });
  res.json({ clientSecret: paymentIntent.client_secret });
});

// Client: fetch and use directly, never persist
const { clientSecret } = await response.json();
const elements = stripe.elements({ clientSecret });
```

Reference: [Client secret](https://docs.stripe.com/payments/payment-intents#client-secret)
