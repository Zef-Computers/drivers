# Payment Element Integration

> Complete reference for the Stripe Payment Element: Stripe.js setup, Elements provider, appearance theming, layout options, payment method configuration, form submission, and status handling.

---

## Table of Contents

1. [Overview](#overview)
2. [Stripe.js Setup](#stripejs-setup)
3. [Elements Provider](#elements-provider)
4. [Payment Element Component](#payment-element-component)
5. [Layout Options](#layout-options)
6. [Appearance API Theming](#appearance-api-theming)
7. [Payment Method Configuration](#payment-method-configuration)
8. [Handling Form Submission](#handling-form-submission)
9. [Return URL and Payment Status](#return-url-and-payment-status)
10. [React Integration](#react-integration)
11. [Vanilla JS Integration](#vanilla-js-integration)
12. [Companion Elements](#companion-elements)
13. [Advanced Configuration](#advanced-configuration)
14. [Automatic Error Display](#automatic-error-display)
15. [Common Pitfalls](#common-pitfalls)

---

## Overview

The Payment Element is a prebuilt UI component that renders a dynamic payment form supporting 100+ payment methods. It automatically handles input validation, error display, and localization.

**Stripe recommends using the Checkout Sessions API with the Payment Element over Payment Intents API for most integrations.**

| Feature | Payment Element |
|---------|----------------|
| Payment methods | 100+ (dynamic based on customer context) |
| Validation | Automatic |
| Error messages | Localized, automatic |
| Layout | Tabs, accordion, or custom |
| Theming | Full Appearance API |
| PCI compliance | SAQ-A (lowest burden) |

---

## Stripe.js Setup

### Loading Stripe.js

Always load Stripe.js from `js.stripe.com`. Never bundle or self-host it.

```html
<!-- Option 1: Script tag -->
<script src="https://js.stripe.com/v3/"></script>
```

```typescript
// Option 2: NPM wrapper (recommended for bundlers)
import { loadStripe } from '@stripe/stripe-js';

const stripePromise = loadStripe('pk_test_xxx');
```

### Initializing Stripe

```typescript
// With script tag
const stripe = Stripe('pk_test_xxx');

// With loadStripe
const stripe = await loadStripe('pk_test_xxx');

// With options
const stripe = await loadStripe('pk_test_xxx', {
  locale: 'en',              // Force locale
  stripeAccount: 'acct_xxx', // Connect account
});
```

---

## Elements Provider

Create an Elements instance with a client secret from your server.

### With Payment Intents

```typescript
// Server: create PaymentIntent
app.post('/create-payment-intent', async (req, res) => {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 1099,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  });
  res.json({ clientSecret: paymentIntent.client_secret });
});

// Client: initialize Elements
const response = await fetch('/create-payment-intent', { method: 'POST' });
const { clientSecret } = await response.json();

const elements = stripe.elements({
  clientSecret,
  appearance: { theme: 'stripe' },
});
```

### With Checkout Sessions (Recommended)

```typescript
// Server: create Checkout Session with ui_mode: 'custom'
app.post('/create-checkout-session', async (req, res) => {
  const session = await stripe.checkout.sessions.create({
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: { name: 'Widget' },
          unit_amount: 1099,
        },
        quantity: 1,
      },
    ],
    mode: 'payment',
    ui_mode: 'custom',
    return_url: 'https://example.com/return?session_id={CHECKOUT_SESSION_ID}',
  });
  res.json({ clientSecret: session.client_secret });
});

// Client: initialize Elements
const response = await fetch('/create-checkout-session', { method: 'POST' });
const { clientSecret } = await response.json();

const elements = stripe.elements({
  clientSecret,
  appearance: { theme: 'stripe' },
});
```

---

## Payment Element Component

### Creating and Mounting

```typescript
// Create the Payment Element
const paymentElement = elements.create('payment');

// Mount to a DOM element
paymentElement.mount('#payment-element');

// Destroy when done
paymentElement.destroy();

// Unmount (preserves state, can remount)
paymentElement.unmount();
```

### Event Listeners

```typescript
// Listen for readiness
paymentElement.on('ready', () => {
  console.log('Payment Element is ready');
  hideLoadingSpinner();
});

// Listen for changes
paymentElement.on('change', (event) => {
  if (event.complete) {
    enableSubmitButton();
  } else {
    disableSubmitButton();
  }

  if (event.empty) {
    console.log('Form is empty');
  }

  // event.value contains the selected payment method type
  console.log('Selected method:', event.value.type);
});

// Listen for focus
paymentElement.on('focus', () => {
  console.log('Payment Element focused');
});

// Listen for blur
paymentElement.on('blur', () => {
  console.log('Payment Element blurred');
});

// Listen for escape key
paymentElement.on('escape', () => {
  console.log('Escape key pressed');
});

// Listen for loader start
paymentElement.on('loaderstart', () => {
  console.log('Loading payment methods...');
});

// Listen for loader error
paymentElement.on('loadererror', (event) => {
  console.error('Failed to load:', event.error);
});
```

---

## Layout Options

### Tabs Layout (Default)

Horizontal tabs showing each payment method.

```typescript
const paymentElement = elements.create('payment', {
  layout: {
    type: 'tabs',
    defaultCollapsed: false,
  },
});
```

### Accordion Layout

Vertical expandable list of payment methods.

```typescript
const paymentElement = elements.create('payment', {
  layout: {
    type: 'accordion',
    defaultCollapsed: false,    // Start expanded
    radios: true,               // Show radio buttons
    spacedAccordionItems: false, // Compact items
  },
});
```

### Accordion with Spacing

```typescript
const paymentElement = elements.create('payment', {
  layout: {
    type: 'accordion',
    defaultCollapsed: false,
    radios: false,
    spacedAccordionItems: true, // Spaced items
  },
});
```

### Layout Comparison

| Option | `tabs` | `accordion` |
|--------|--------|-------------|
| Direction | Horizontal | Vertical |
| Best for | Few methods | Many methods |
| Radio buttons | N/A | Optional |
| Collapsed default | Optional | Optional |
| Spaced items | N/A | Optional |

---

## Appearance API Theming

### Theme Presets

```typescript
const elements = stripe.elements({
  clientSecret,
  appearance: {
    theme: 'stripe',   // Default Stripe look
    // theme: 'night',  // Dark mode
    // theme: 'flat',   // Flat design
    // theme: 'none',   // No preset styling
  },
});
```

### Custom Variables

```typescript
const appearance: Stripe.Appearance = {
  theme: 'stripe',
  variables: {
    // Colors
    colorPrimary: '#0570de',
    colorBackground: '#ffffff',
    colorText: '#30313d',
    colorDanger: '#df1b41',
    colorTextSecondary: '#6d6e78',
    colorTextPlaceholder: '#9e9e9e',

    // Typography
    fontFamily: 'Inter, system-ui, sans-serif',
    fontSizeBase: '16px',
    fontSmooth: 'auto',
    fontWeightNormal: '400',
    fontWeightMedium: '500',
    fontWeightBold: '600',

    // Spacing
    spacingUnit: '4px',
    spacingGridRow: '16px',
    spacingGridColumn: '16px',
    spacingTab: '12px',
    spacingAccordionItem: '8px',

    // Border
    borderRadius: '6px',
    colorIconTab: '#6d6e78',
    colorIconTabHover: '#30313d',
    colorIconTabSelected: '#0570de',
  },
};
```

### Custom CSS Rules

Target specific sub-elements with CSS-like rules.

```typescript
const appearance: Stripe.Appearance = {
  theme: 'stripe',
  variables: {
    colorPrimary: '#0570de',
  },
  rules: {
    '.Input': {
      border: '1px solid #e0e0e0',
      boxShadow: '0 1px 1px rgba(0, 0, 0, 0.03)',
      padding: '12px',
    },
    '.Input:focus': {
      border: '1px solid #0570de',
      boxShadow: '0 0 0 3px rgba(5, 112, 222, 0.15)',
    },
    '.Input--invalid': {
      border: '1px solid #df1b41',
    },
    '.Label': {
      fontWeight: '500',
      fontSize: '14px',
      marginBottom: '4px',
    },
    '.Tab': {
      border: '1px solid #e0e0e0',
      borderRadius: '6px',
    },
    '.Tab:hover': {
      color: '#0570de',
    },
    '.Tab--selected': {
      border: '1px solid #0570de',
      backgroundColor: '#f0f7ff',
    },
    '.Error': {
      color: '#df1b41',
      fontSize: '13px',
    },
    '.Block': {
      backgroundColor: '#f8f9fa',
      borderRadius: '6px',
      padding: '12px',
    },
  },
};
```

### Available CSS Selectors

| Selector | Targets |
|----------|---------|
| `.Tab` | Payment method tab buttons |
| `.Tab:hover` | Tab hover state |
| `.Tab--selected` | Selected tab |
| `.Tab:focus` | Focused tab |
| `.TabIcon` | Icon inside tabs |
| `.TabLabel` | Text label in tabs |
| `.Block` | Container blocks |
| `.Input` | All input fields |
| `.Input:focus` | Focused input |
| `.Input--invalid` | Invalid input |
| `.Input:disabled` | Disabled input |
| `.Label` | Field labels |
| `.Error` | Error messages |
| `.RedirectText` | Redirect info text |
| `.AccordionItem` | Accordion items |
| `.PickerItem` | Dropdown picker items |
| `.CheckboxInput` | Checkbox inputs |
| `.CheckboxLabel` | Checkbox labels |

---

## Payment Method Configuration

### Controlling Payment Method Order

```typescript
const paymentElement = elements.create('payment', {
  paymentMethodOrder: ['card', 'apple_pay', 'google_pay', 'klarna', 'ideal'],
});
```

### Wallet Configuration

```typescript
const paymentElement = elements.create('payment', {
  wallets: {
    applePay: 'auto',      // Show if available
    googlePay: 'auto',     // Show if available
    // applePay: 'never',  // Always hide
    // googlePay: 'never', // Always hide
  },
});
```

### Field Visibility

Control which fields are shown (useful when collecting info elsewhere).

```typescript
const paymentElement = elements.create('payment', {
  fields: {
    billingDetails: {
      name: 'auto',         // Show when needed
      email: 'never',       // Already collected
      phone: 'never',       // Already collected
      address: {
        line1: 'auto',
        line2: 'auto',
        city: 'auto',
        state: 'auto',
        postalCode: 'auto',
        country: 'auto',
      },
    },
  },
});
```

### Pre-Filling Customer Information

```typescript
const paymentElement = elements.create('payment', {
  defaultValues: {
    billingDetails: {
      name: 'Jenny Rosen',
      email: 'jenny@example.com',
      phone: '+1 (555) 123-4567',
      address: {
        line1: '123 Main St',
        city: 'San Francisco',
        state: 'CA',
        postal_code: '94111',
        country: 'US',
      },
    },
  },
});
```

### Business Name Display

```typescript
const paymentElement = elements.create('payment', {
  business: {
    name: 'RocketRides',
  },
});
```

### Terms Display

```typescript
const paymentElement = elements.create('payment', {
  terms: {
    card: 'auto',             // Show terms when relevant
    applePay: 'auto',
    googlePay: 'auto',
    ideal: 'auto',
    sepaDebit: 'auto',
    sofort: 'auto',
    auBecsDebit: 'auto',
    bancontact: 'auto',
    usBankAccount: 'auto',
    cashapp: 'auto',
  },
});
```

### Read-Only Mode

```typescript
const paymentElement = elements.create('payment', {
  readOnly: true, // Prevents user from modifying details
});
```

---

## Handling Form Submission

### Standard Submission with Redirect

```typescript
const form = document.getElementById('payment-form');

form.addEventListener('submit', async (e) => {
  e.preventDefault();

  // Disable submit button to prevent double submission
  const submitButton = document.getElementById('submit');
  submitButton.disabled = true;

  const { error } = await stripe.confirmPayment({
    elements,
    confirmParams: {
      return_url: 'https://example.com/payment/status',
      receipt_email: 'jenny@example.com',
    },
  });

  // If we reach here, there was an error (redirect didn't happen)
  if (error.type === 'card_error' || error.type === 'validation_error') {
    showError(error.message);
  } else {
    showError('An unexpected error occurred.');
  }

  submitButton.disabled = false;
});
```

### Submission Without Redirect (SPA)

```typescript
const { error, paymentIntent } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/payment/status',
  },
  redirect: 'if_required', // Only redirect when necessary
});

if (error) {
  showError(error.message);
} else if (paymentIntent) {
  // Handle result directly (no redirect happened)
  switch (paymentIntent.status) {
    case 'succeeded':
      showSuccess('Payment succeeded!');
      break;
    case 'processing':
      showMessage('Payment is processing...');
      break;
    case 'requires_payment_method':
      showError('Payment failed. Please try again.');
      break;
    default:
      showError('Something went wrong.');
      break;
  }
}
```

### With Checkout Sessions API

```typescript
// Using Checkout Sessions (recommended)
const checkout = await stripe.initCheckout({ clientSecret });

const handleSubmit = async () => {
  const result = await checkout.confirm();
  if (result.type === 'error') {
    showError(result.error.message);
  }
  // Successful confirmations redirect automatically
};
```

---

## Return URL and Payment Status

### Setting Up the Return URL

```typescript
// The return_url receives query parameters:
// ?payment_intent=pi_xxx
// &payment_intent_client_secret=pi_xxx_secret_xxx
// &redirect_status=succeeded

const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/checkout/complete',
  },
});
```

### Checking Status on Return Page

```typescript
// On the return URL page
const stripe = Stripe('pk_test_xxx');

const clientSecret = new URLSearchParams(window.location.search).get(
  'payment_intent_client_secret'
);

if (clientSecret) {
  const { paymentIntent } = await stripe.retrievePaymentIntent(clientSecret);

  const statusMessages: Record<string, string> = {
    succeeded: 'Success! Payment received.',
    processing: 'Payment processing. We\'ll update you when complete.',
    requires_payment_method: 'Payment failed. Please try again.',
  };

  const message = statusMessages[paymentIntent.status] || 'Something went wrong.';
  showMessage(message);
}
```

### For Checkout Sessions Return URL

```typescript
// Return URL includes session_id instead
// ?session_id=cs_xxx

const sessionId = new URLSearchParams(window.location.search).get('session_id');

if (sessionId) {
  const response = await fetch(`/api/session-status?session_id=${sessionId}`);
  const data = await response.json();

  if (data.status === 'complete' && data.payment_status === 'paid') {
    showSuccess();
  }
}
```

---

## React Integration

### With Payment Intents

```tsx
import { loadStripe } from '@stripe/stripe-js';
import {
  Elements,
  PaymentElement,
  useStripe,
  useElements,
} from '@stripe/react-stripe-js';
import { useState, useEffect } from 'react';

const stripePromise = loadStripe('pk_test_xxx');

function CheckoutForm() {
  const stripe = useStripe();
  const elements = useElements();
  const [error, setError] = useState<string | null>(null);
  const [processing, setProcessing] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    setProcessing(true);
    setError(null);

    const { error: submitError } = await stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: `${window.location.origin}/payment/status`,
      },
    });

    // Only reaches here if there's an immediate error
    if (submitError) {
      setError(submitError.message ?? 'An unexpected error occurred.');
    }
    setProcessing(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement
        options={{
          layout: { type: 'tabs' },
        }}
      />
      {error && <div className="error">{error}</div>}
      <button type="submit" disabled={!stripe || processing}>
        {processing ? 'Processing...' : 'Pay now'}
      </button>
    </form>
  );
}

function PaymentPage() {
  const [clientSecret, setClientSecret] = useState('');

  useEffect(() => {
    fetch('/create-payment-intent', { method: 'POST' })
      .then((res) => res.json())
      .then((data) => setClientSecret(data.clientSecret));
  }, []);

  if (!clientSecret) return <div>Loading...</div>;

  return (
    <Elements
      stripe={stripePromise}
      options={{
        clientSecret,
        appearance: {
          theme: 'stripe',
          variables: {
            colorPrimary: '#0570de',
            borderRadius: '8px',
          },
        },
      }}
    >
      <CheckoutForm />
    </Elements>
  );
}
```

### With Checkout Sessions (Recommended)

```tsx
import { loadStripe } from '@stripe/stripe-js';
import {
  CheckoutProvider,
  PaymentElement,
  useCheckout,
} from '@stripe/react-stripe-js/checkout';

const stripePromise = loadStripe('pk_test_xxx');

function CheckoutForm() {
  const checkout = useCheckout();
  const [error, setError] = useState<string | null>(null);
  const [processing, setProcessing] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setProcessing(true);
    setError(null);

    const result = await checkout.confirm();

    if (result.type === 'error') {
      setError(result.error.message);
      setProcessing(false);
    }
    // Success case: automatically redirected
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button type="submit" disabled={processing}>
        {processing
          ? 'Processing...'
          : `Pay $${(checkout.total.total.amount / 100).toFixed(2)}`}
      </button>
      {error && <div className="error">{error}</div>}
    </form>
  );
}

function App() {
  const fetchClientSecret = async () => {
    const response = await fetch('/create-checkout-session', {
      method: 'POST',
    });
    const { clientSecret } = await response.json();
    return clientSecret;
  };

  return (
    <CheckoutProvider
      stripe={stripePromise}
      options={{ fetchClientSecret }}
    >
      <CheckoutForm />
    </CheckoutProvider>
  );
}
```

---

## Vanilla JS Integration

### Complete Example

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://js.stripe.com/v3/"></script>
  <style>
    #payment-form {
      max-width: 500px;
      margin: 40px auto;
      padding: 20px;
    }
    #payment-element {
      margin-bottom: 24px;
    }
    #submit {
      background: #0570de;
      color: white;
      border: none;
      padding: 12px 24px;
      border-radius: 6px;
      cursor: pointer;
      width: 100%;
      font-size: 16px;
    }
    #submit:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
    #error-message {
      color: #df1b41;
      margin-top: 12px;
    }
  </style>
</head>
<body>
  <form id="payment-form">
    <div id="payment-element"></div>
    <button id="submit" type="submit">Pay</button>
    <div id="error-message"></div>
  </form>

  <script>
    (async () => {
      const stripe = Stripe('pk_test_xxx');

      // Fetch client secret from server
      const response = await fetch('/create-payment-intent', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ amount: 1099 }),
      });
      const { clientSecret } = await response.json();

      // Initialize Elements
      const elements = stripe.elements({
        clientSecret,
        appearance: {
          theme: 'stripe',
          variables: {
            colorPrimary: '#0570de',
            borderRadius: '8px',
          },
        },
      });

      // Create and mount Payment Element
      const paymentElement = elements.create('payment', {
        layout: { type: 'tabs' },
      });
      paymentElement.mount('#payment-element');

      // Handle form submission
      const form = document.getElementById('payment-form');
      const submitBtn = document.getElementById('submit');
      const errorDiv = document.getElementById('error-message');

      form.addEventListener('submit', async (e) => {
        e.preventDefault();
        submitBtn.disabled = true;
        errorDiv.textContent = '';

        const { error } = await stripe.confirmPayment({
          elements,
          confirmParams: {
            return_url: window.location.origin + '/payment/status',
          },
        });

        if (error) {
          errorDiv.textContent = error.message;
          submitBtn.disabled = false;
        }
      });
    })();
  </script>
</body>
</html>
```

---

## Companion Elements

### Link Authentication Element

Auto-fill checkout with Stripe Link.

```typescript
const linkAuthElement = elements.create('linkAuthentication', {
  defaultValues: {
    email: 'jenny@example.com',
  },
});
linkAuthElement.mount('#link-authentication-element');

// Listen for authenticated user
linkAuthElement.on('change', (event) => {
  if (event.value.email) {
    console.log('Email:', event.value.email);
  }
});
```

### Address Element

Collect shipping or billing addresses.

```typescript
const addressElement = elements.create('address', {
  mode: 'shipping', // or 'billing'
  defaultValues: {
    name: 'Jenny Rosen',
    address: {
      line1: '123 Main St',
      city: 'San Francisco',
      state: 'CA',
      postal_code: '94111',
      country: 'US',
    },
  },
  allowedCountries: ['US', 'CA', 'GB'],
});
addressElement.mount('#address-element');
```

### Express Checkout Element

Show Apple Pay, Google Pay, and Link buttons separately.

```typescript
const expressCheckoutElement = elements.create('expressCheckout', {
  layout: {
    maxColumns: 3,
    maxRows: 1,
  },
  buttonType: {
    applePay: 'buy',
    googlePay: 'buy',
  },
});
expressCheckoutElement.mount('#express-checkout-element');

// Listen for confirmation
expressCheckoutElement.on('confirm', async (event) => {
  const { error } = await stripe.confirmPayment({
    elements,
    confirmParams: {
      return_url: 'https://example.com/payment/status',
    },
  });
  if (error) {
    event.paymentFailed({ reason: 'fail' });
  }
});
```

**Important**: When using Express Checkout Element alongside Payment Element, configure wallets on the Payment Element to prevent duplicate wallet buttons:

```typescript
const paymentElement = elements.create('payment', {
  wallets: {
    applePay: 'never',
    googlePay: 'never',
  },
});
```

---

## Advanced Configuration

### Updating Elements After Mount

```typescript
// Update appearance dynamically (e.g., dark mode toggle)
elements.update({
  appearance: {
    theme: 'night',
    variables: {
      colorPrimary: '#00d4ff',
    },
  },
});

// Update Payment Element options
paymentElement.update({
  defaultValues: {
    billingDetails: {
      name: 'New Name',
    },
  },
});
```

### Fetching Available Payment Methods

```typescript
// Check which methods are available
paymentElement.on('ready', (event) => {
  console.log('Available methods:', event.availablePaymentMethodTypes);
  // ['card', 'ideal', 'sepa_debit', 'bancontact', ...]
});
```

### Collecting Billing Details Separately

```typescript
// Hide billing details in Payment Element
const paymentElement = elements.create('payment', {
  fields: {
    billingDetails: 'never', // Collect separately
  },
});

// Provide billing details during confirmation
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: {
    return_url: 'https://example.com/status',
    payment_method_data: {
      billing_details: {
        name: 'Jenny Rosen',
        email: 'jenny@example.com',
        phone: '+15551234567',
        address: {
          line1: '123 Main St',
          city: 'San Francisco',
          state: 'CA',
          postal_code: '94111',
          country: 'US',
        },
      },
    },
  },
});
```

---

## Automatic Error Display

The Payment Element automatically shows localized error messages for these decline codes:

| Decline Code | Auto-Displayed Message |
|-------------|----------------------|
| `generic_decline` | Your card was declined |
| `insufficient_funds` | Your card has insufficient funds |
| `incorrect_cvc` | Your card's security code is incorrect |
| `invalid_cvc` | Your card's security code is invalid |
| `incorrect_zip` | Your card's zip code failed validation |
| `invalid_expiry_month` | Your card's expiration month is invalid |
| `invalid_expiry_year` | Your card's expiration year is invalid |
| `expired_card` | Your card has expired |
| `fraudulent` | Your card was declined |
| `lost_card` | Your card was declined |
| `stolen_card` | Your card was declined |
| `card_velocity_exceeded` | Your card was declined |

For sensitive codes (`fraudulent`, `lost_card`, `stolen_card`), Stripe shows a generic decline message to avoid revealing the specific reason.

---

## Common Pitfalls

1. **Bundling or self-hosting Stripe.js**: Always load from `js.stripe.com`. Self-hosting breaks PCI compliance and prevents automatic updates.

2. **Missing `clientSecret` in Elements options**: The Elements provider requires either a `clientSecret` from a PaymentIntent/SetupIntent/CheckoutSession or explicit `mode` configuration.

3. **Duplicate wallet buttons**: When using Express Checkout Element alongside Payment Element, set `wallets: { applePay: 'never', googlePay: 'never' }` on the Payment Element.

4. **Not disabling the submit button**: Users can double-click and submit multiple times. Always disable during processing.

5. **Forgetting the `return_url`**: Some payment methods require redirect-based authentication. Without a `return_url`, these methods will fail.

6. **Using `redirect: 'if_required'` without status handling**: If you prevent automatic redirect, you must handle all possible PaymentIntent statuses in your code.

7. **Not handling the `change` event**: Use the `change` event to enable/disable the submit button based on `event.complete`.

8. **Applying appearance changes after mount without `update()`**: Changing the appearance object after initial mount has no effect. Use `elements.update()` to apply changes.

9. **Hiding billing details without providing them during confirmation**: If you set `fields.billingDetails: 'never'`, you must supply the billing details in `confirmParams.payment_method_data.billing_details`.

10. **Not testing all payment method types**: Each method has different UI flows (redirects, modals, delayed confirmation). Test each method you support.
