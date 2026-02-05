---
title: Disable Submit Button During Processing
impact: MEDIUM
impactDescription: Users can double-click and submit multiple payments without button state management
tags: payment-element, ux, form-submission
---

## Disable Submit Button During Processing

Always disable the submit button while `confirmPayment()` is in progress to prevent duplicate payment submissions from double-clicks.

**Incorrect (no button state management):**
```typescript
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  const { error } = await stripe.confirmPayment({
    elements,
    confirmParams: { return_url: 'https://example.com/status' },
  });
  if (error) setError(error.message);
};

return (
  <form onSubmit={handleSubmit}>
    <PaymentElement />
    <button type="submit">Pay</button> {/* Can be clicked multiple times! */}
  </form>
);
```

**Correct (disable during processing):**
```typescript
const [processing, setProcessing] = useState(false);

const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  if (!stripe || !elements) return;
  setProcessing(true);

  const { error } = await stripe.confirmPayment({
    elements,
    confirmParams: { return_url: `${window.location.origin}/payment/status` },
  });

  if (error) {
    setError(error.message ?? 'An unexpected error occurred.');
    setProcessing(false);
  }
};

return (
  <form onSubmit={handleSubmit}>
    <PaymentElement />
    <button type="submit" disabled={!stripe || processing}>
      {processing ? 'Processing...' : 'Pay now'}
    </button>
  </form>
);
```

Reference: [Payment Element quickstart](https://docs.stripe.com/payments/quickstart)
