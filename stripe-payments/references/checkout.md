# Stripe Checkout Sessions

> Complete reference for Checkout Sessions: modes, line items, custom fields, shipping, tax, discounts, success/cancel URLs, fulfillment via webhooks, and embedded vs hosted deployment.

---

## Table of Contents

1. [Overview](#overview)
2. [Hosted vs Embedded Checkout](#hosted-vs-embedded-checkout)
3. [Session Modes](#session-modes)
4. [Creating Checkout Sessions](#creating-checkout-sessions)
5. [Line Items Configuration](#line-items-configuration)
6. [Custom Fields](#custom-fields)
7. [Shipping Configuration](#shipping-configuration)
8. [Tax Handling](#tax-handling)
9. [Discounts and Promotion Codes](#discounts-and-promotion-codes)
10. [Success and Cancel URLs](#success-and-cancel-urls)
11. [Fulfillment via Webhooks](#fulfillment-via-webhooks)
12. [Embedded Checkout Integration](#embedded-checkout-integration)
13. [Saving Payment Methods](#saving-payment-methods)
14. [Manual Capture with Checkout](#manual-capture-with-checkout)
15. [Session Expiration](#session-expiration)
16. [Customer Management](#customer-management)
17. [Common Pitfalls](#common-pitfalls)

---

## Overview

Checkout is a low-code, prebuilt payment page that Stripe hosts or that you can embed on your site. It supports 40+ payment methods, automatic localization (30+ languages), and built-in features for tax, shipping, discounts, and subscriptions.

| Feature | Checkout (Hosted) | Checkout (Embedded) |
|---------|-------------------|---------------------|
| Hosting | Stripe-hosted page | Your site (iframe) |
| Redirect | Yes | No |
| Customization | Limited (fonts, colors, logo) | Limited (fonts, colors, logo) |
| Complexity | 2/5 | 2/5 |
| PCI burden | Minimal (SAQ-A) | Minimal (SAQ-A) |
| Payment methods | 40+ automatic | 40+ automatic |
| Subscriptions | Built-in | Built-in |
| Tax | Built-in | Built-in |
| Promotions | Built-in | Built-in |

---

## Hosted vs Embedded Checkout

### Hosted (Redirect Mode)

Customer is redirected to a Stripe-hosted payment page.

```typescript
import Stripe from 'stripe';
import express from 'express';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const app = express();

app.post('/create-checkout-session', async (req, res) => {
  const session = await stripe.checkout.sessions.create({
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: { name: 'Premium Plan' },
          unit_amount: 2000,
        },
        quantity: 1,
      },
    ],
    mode: 'payment',
    success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
    cancel_url: 'https://example.com/cancel',
  });

  // Redirect customer to Stripe
  res.redirect(303, session.url!);
});
```

```html
<!-- Simple form trigger -->
<form action="/create-checkout-session" method="POST">
  <button type="submit">Checkout</button>
</form>
```

### Embedded Mode

Payment form is embedded directly on your site with no redirect.

```typescript
app.post('/create-checkout-session', async (req, res) => {
  const session = await stripe.checkout.sessions.create({
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: { name: 'T-shirt' },
          unit_amount: 2000,
        },
        quantity: 1,
      },
    ],
    mode: 'payment',
    ui_mode: 'embedded',
    return_url: 'https://example.com/return?session_id={CHECKOUT_SESSION_ID}',
  });

  res.json({ clientSecret: session.client_secret });
});
```

```typescript
// Client-side: mount embedded checkout
import { loadStripe } from '@stripe/stripe-js';

const stripe = await loadStripe('pk_test_xxx');
const response = await fetch('/create-checkout-session', { method: 'POST' });
const { clientSecret } = await response.json();

const checkout = await stripe!.initEmbeddedCheckout({ clientSecret });
checkout.mount('#checkout');
```

### React Embedded Checkout

```tsx
import { loadStripe } from '@stripe/stripe-js';
import {
  EmbeddedCheckoutProvider,
  EmbeddedCheckout,
} from '@stripe/react-stripe-js';

const stripePromise = loadStripe('pk_test_xxx');

function CheckoutPage() {
  const fetchClientSecret = async () => {
    const response = await fetch('/create-checkout-session', {
      method: 'POST',
    });
    const { clientSecret } = await response.json();
    return clientSecret;
  };

  return (
    <EmbeddedCheckoutProvider
      stripe={stripePromise}
      options={{ fetchClientSecret }}
    >
      <EmbeddedCheckout />
    </EmbeddedCheckoutProvider>
  );
}
```

---

## Session Modes

| Mode | Purpose | Key Differences |
|------|---------|-----------------|
| `payment` | One-time payment | Creates a PaymentIntent; `payment_intent_data` for configuration |
| `subscription` | Recurring billing | Creates a Subscription; `subscription_data` for configuration |
| `setup` | Save payment method without charging | Creates a SetupIntent; no `line_items` needed |

### Payment Mode

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Subscription Mode

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{ price: 'price_recurring_xxx', quantity: 1 }],
  subscription_data: {
    trial_period_days: 14,
    metadata: { plan: 'premium' },
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Setup Mode

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'setup',
  customer: 'cus_xxx',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Creating Checkout Sessions

### Comprehensive Session with All Common Options

```typescript
const session = await stripe.checkout.sessions.create({
  // Mode
  mode: 'payment',

  // Line items (required for payment and subscription modes)
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Premium Widget',
          description: 'High-quality widget with premium features',
          images: ['https://example.com/widget.jpg'],
          metadata: { sku: 'WIDGET-001' },
        },
        unit_amount: 2499,
      },
      quantity: 2,
      adjustable_quantity: {
        enabled: true,
        minimum: 1,
        maximum: 10,
      },
    },
  ],

  // Customer handling
  customer: 'cus_xxx',                    // Existing customer
  // OR create a new customer:
  // customer_creation: 'always',
  // customer_email: 'jenny@example.com',

  // URLs
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',

  // Tax
  automatic_tax: { enabled: true },

  // Shipping
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'DE', 'FR'],
  },
  shipping_options: [
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 0, currency: 'usd' },
        display_name: 'Free shipping',
        delivery_estimate: {
          minimum: { unit: 'business_day', value: 5 },
          maximum: { unit: 'business_day', value: 7 },
        },
      },
    },
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 1500, currency: 'usd' },
        display_name: 'Express shipping',
        delivery_estimate: {
          minimum: { unit: 'business_day', value: 1 },
          maximum: { unit: 'business_day', value: 3 },
        },
      },
    },
  ],

  // Promotions
  allow_promotion_codes: true,
  // OR apply a specific coupon:
  // discounts: [{ coupon: 'SUMMER2026' }],

  // Phone number collection
  phone_number_collection: { enabled: true },

  // Consent collection
  consent_collection: {
    terms_of_service: 'required',
  },

  // Custom text
  custom_text: {
    submit: { message: 'We will process your order within 24 hours.' },
    shipping_address: { message: 'Please provide your full shipping address.' },
  },

  // Billing address
  billing_address_collection: 'required',

  // Metadata
  metadata: {
    order_id: 'order_abc123',
    campaign: 'summer_sale',
  },

  // Payment intent configuration
  payment_intent_data: {
    metadata: { order_id: 'order_abc123' },
    statement_descriptor: 'MYSTORE',
    capture_method: 'automatic',
  },

  // Expiration (minutes, 30 min to 24 hours)
  expires_at: Math.floor(Date.now() / 1000) + 3600, // 1 hour

  // Locale
  locale: 'auto', // or specific locale like 'en', 'fr', 'de'
});
```

---

## Line Items Configuration

### Using Inline Price Data

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Widget',
          description: 'A fine widget',
          images: ['https://example.com/widget.jpg'],
        },
        unit_amount: 1099,       // $10.99
        // For recurring:
        // recurring: { interval: 'month', interval_count: 1 },
      },
      quantity: 1,
    },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Using Pre-Created Prices

```typescript
// First, create a price in the Dashboard or via API:
// const price = await stripe.prices.create({
//   unit_amount: 1099,
//   currency: 'usd',
//   product: 'prod_xxx',
// });

const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [
    {
      price: 'price_xxx',
      quantity: 2,
    },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Adjustable Quantities

```typescript
line_items: [
  {
    price: 'price_xxx',
    quantity: 1,
    adjustable_quantity: {
      enabled: true,
      minimum: 1,
      maximum: 99,
    },
  },
],
```

### Multiple Line Items

```typescript
line_items: [
  {
    price_data: {
      currency: 'usd',
      product_data: { name: 'Widget' },
      unit_amount: 1099,
    },
    quantity: 2,
  },
  {
    price_data: {
      currency: 'usd',
      product_data: { name: 'Gadget' },
      unit_amount: 2499,
    },
    quantity: 1,
  },
  {
    price_data: {
      currency: 'usd',
      product_data: { name: 'Shipping' },
      unit_amount: 500,
    },
    quantity: 1,
  },
],
```

---

## Custom Fields

Collect additional information from customers during checkout.

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  custom_fields: [
    {
      key: 'engraving',
      label: { type: 'custom', custom: 'Engraving text' },
      type: 'text',
      optional: false,
      text: {
        minimum_length: 1,
        maximum_length: 30,
      },
    },
    {
      key: 'gift_wrap',
      label: { type: 'custom', custom: 'Gift wrap?' },
      type: 'dropdown',
      dropdown: {
        options: [
          { label: 'No', value: 'no' },
          { label: 'Standard wrap', value: 'standard' },
          { label: 'Premium wrap (+$5)', value: 'premium' },
        ],
      },
    },
    {
      key: 'delivery_instructions',
      label: { type: 'custom', custom: 'Delivery instructions' },
      type: 'text',
      optional: true,
    },
  ],
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

### Retrieving Custom Field Values

```typescript
// After checkout completes, retrieve the session
const session = await stripe.checkout.sessions.retrieve('cs_xxx');

// Access custom fields
for (const field of session.custom_fields) {
  console.log(`${field.key}: ${field.text?.value || field.dropdown?.value}`);
}
// Output: "engraving: Hello World"
// Output: "gift_wrap: premium"
```

---

## Shipping Configuration

### Shipping Address Collection

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'AU', 'DE', 'FR', 'JP'],
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Shipping Rate Options

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  shipping_address_collection: {
    allowed_countries: ['US', 'CA'],
  },
  shipping_options: [
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 0, currency: 'usd' },
        display_name: 'Free shipping',
        delivery_estimate: {
          minimum: { unit: 'business_day', value: 5 },
          maximum: { unit: 'business_day', value: 7 },
        },
      },
    },
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 999, currency: 'usd' },
        display_name: 'Standard shipping',
        delivery_estimate: {
          minimum: { unit: 'business_day', value: 3 },
          maximum: { unit: 'business_day', value: 5 },
        },
      },
    },
    {
      shipping_rate_data: {
        type: 'fixed_amount',
        fixed_amount: { amount: 2499, currency: 'usd' },
        display_name: 'Next day delivery',
        delivery_estimate: {
          minimum: { unit: 'business_day', value: 1 },
          maximum: { unit: 'business_day', value: 1 },
        },
      },
    },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Pre-Created Shipping Rates

```typescript
// Create shipping rates ahead of time
const shippingRate = await stripe.shippingRates.create({
  display_name: 'Ground shipping',
  type: 'fixed_amount',
  fixed_amount: { amount: 500, currency: 'usd' },
  delivery_estimate: {
    minimum: { unit: 'business_day', value: 5 },
    maximum: { unit: 'business_day', value: 7 },
  },
});

// Use the shipping rate ID
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  shipping_options: [
    { shipping_rate: shippingRate.id },
    { shipping_rate: 'shr_express_xxx' },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Tax Handling

### Automatic Tax with Stripe Tax

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [
    {
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Software License',
          tax_code: 'txcd_10103001', // Digital goods tax code
        },
        unit_amount: 4999,
      },
      quantity: 1,
    },
  ],
  automatic_tax: { enabled: true },
  // Shipping address is required for tax calculation
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'DE'],
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Tax ID Collection

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  tax_id_collection: { enabled: true },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Discounts and Promotion Codes

### Allow Any Promotion Code

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  allow_promotion_codes: true, // Shows promo code input field
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Apply a Specific Coupon

```typescript
// Create a coupon first
const coupon = await stripe.coupons.create({
  percent_off: 20,
  duration: 'once',
  id: 'SUMMER2026',
});

// Apply to session
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  discounts: [{ coupon: 'SUMMER2026' }],
  // Note: cannot use both discounts and allow_promotion_codes
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Apply a Promotion Code

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  discounts: [{ promotion_code: 'promo_xxx' }],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

**Important**: You cannot use both `discounts` and `allow_promotion_codes` on the same session.

---

## Success and Cancel URLs

### Using Session ID in Success URL

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  // {CHECKOUT_SESSION_ID} is replaced with the actual session ID
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

### Return Page Status Check

```typescript
// Server endpoint for checking session status
app.get('/session-status', async (req, res) => {
  const session = await stripe.checkout.sessions.retrieve(
    req.query.session_id as string,
    {
      expand: ['line_items', 'payment_intent'],
    }
  );

  res.json({
    status: session.status,                     // 'open', 'complete', 'expired'
    payment_status: session.payment_status,     // 'paid', 'unpaid', 'no_payment_required'
    customer_email: session.customer_details?.email,
    amount_total: session.amount_total,
    currency: session.currency,
  });
});
```

### Client-Side Status Retrieval

```typescript
// On the success page
const urlParams = new URLSearchParams(window.location.search);
const sessionId = urlParams.get('session_id');

if (sessionId) {
  const response = await fetch(`/session-status?session_id=${sessionId}`);
  const data = await response.json();

  if (data.payment_status === 'paid') {
    showConfirmation(data);
  } else {
    showPending(data);
  }
}
```

---

## Fulfillment via Webhooks

**Critical**: Never rely solely on the success URL redirect for fulfillment. Always use webhooks.

### Essential Checkout Webhook Events

| Event | When | Action |
|-------|------|--------|
| `checkout.session.completed` | Session finished | Start fulfillment (if payment is immediate) |
| `checkout.session.async_payment_succeeded` | Delayed payment confirmed | Fulfill order for async methods |
| `checkout.session.async_payment_failed` | Delayed payment failed | Notify customer |
| `checkout.session.expired` | Session expired without completing | Clean up pending orders |

### Webhook Handler

```typescript
import Stripe from 'stripe';
import express from 'express';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

app.post(
  '/webhook',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const sig = req.headers['stripe-signature'] as string;

    let event: Stripe.Event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err: any) {
      console.error(`Webhook signature verification failed: ${err.message}`);
      return res.status(400).send(`Webhook Error: ${err.message}`);
    }

    switch (event.type) {
      case 'checkout.session.completed': {
        const session = event.data.object as Stripe.Checkout.Session;

        // Retrieve line items (not included in webhook payload)
        const lineItems = await stripe.checkout.sessions.listLineItems(
          session.id
        );

        if (session.payment_status === 'paid') {
          // Immediate payment methods (cards, wallets)
          await fulfillOrder(session, lineItems);
        } else {
          // Async payment methods (bank transfers, vouchers)
          // Mark order as pending - wait for async_payment_succeeded
          await markOrderPending(session, lineItems);
        }
        break;
      }

      case 'checkout.session.async_payment_succeeded': {
        const session = event.data.object as Stripe.Checkout.Session;
        // Delayed payment confirmed - fulfill now
        await fulfillOrder(session);
        break;
      }

      case 'checkout.session.async_payment_failed': {
        const session = event.data.object as Stripe.Checkout.Session;
        // Payment failed - notify customer
        await notifyPaymentFailed(session);
        break;
      }

      case 'checkout.session.expired': {
        const session = event.data.object as Stripe.Checkout.Session;
        // Clean up any pending orders
        await cancelPendingOrder(session.metadata?.order_id);
        break;
      }
    }

    res.json({ received: true });
  }
);
```

### Fulfillment Function Example

```typescript
async function fulfillOrder(
  session: Stripe.Checkout.Session,
  lineItems?: Stripe.ApiList<Stripe.LineItem>
) {
  // 1. Idempotency check - prevent duplicate fulfillment
  const existingOrder = await db.orders.findBySessionId(session.id);
  if (existingOrder?.fulfilled) {
    console.log(`Order already fulfilled for session ${session.id}`);
    return;
  }

  // 2. Retrieve full session details if needed
  const fullSession = await stripe.checkout.sessions.retrieve(session.id, {
    expand: ['customer', 'payment_intent'],
  });

  // 3. Process the order
  const order = await db.orders.create({
    sessionId: session.id,
    customerEmail: fullSession.customer_details?.email,
    shippingAddress: fullSession.shipping_details?.address,
    amountTotal: fullSession.amount_total,
    currency: fullSession.currency,
    metadata: fullSession.metadata,
    fulfilled: true,
    fulfilledAt: new Date(),
  });

  // 4. Send confirmation email
  await sendOrderConfirmation(order);

  // 5. Start shipping process
  if (fullSession.shipping_details) {
    await initiateShipping(order);
  }
}
```

---

## Embedded Checkout Integration

### Custom UI Mode (Payment Element inside Checkout)

```typescript
// Server: create session with ui_mode: 'custom'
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
```

### React Custom UI Mode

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

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const result = await checkout.confirm();
    if (result.type === 'error') {
      console.error(result.error.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button type="submit">Pay ${(checkout.total.total.amount / 100).toFixed(2)}</button>
    </form>
  );
}

function App() {
  const fetchClientSecret = async () => {
    const response = await fetch('/create-checkout-session', { method: 'POST' });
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

## Saving Payment Methods

### Save During Payment

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  customer: 'cus_xxx',
  // Show "Save my payment method" checkbox
  saved_payment_method_options: {
    payment_method_save: 'enabled',
  },
  // OR force saving:
  // payment_intent_data: {
  //   setup_future_usage: 'off_session',
  // },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Allow Payment Method Removal

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  customer: 'cus_xxx',
  saved_payment_method_options: {
    payment_method_save: 'enabled',
    payment_method_remove: 'enabled',
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Manual Capture with Checkout

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  payment_intent_data: {
    capture_method: 'manual',
  },
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});

// After checkout completes, retrieve the PaymentIntent and capture
// In your webhook handler:
if (event.type === 'checkout.session.completed') {
  const session = event.data.object as Stripe.Checkout.Session;
  const paymentIntentId = session.payment_intent as string;

  // Verify inventory, then capture
  const captured = await stripe.paymentIntents.capture(paymentIntentId);
}
```

---

## Session Expiration

Checkout sessions expire 24 hours after creation by default. You can customize this:

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  // Expire in 30 minutes (minimum 30 min, maximum 24 hours)
  expires_at: Math.floor(Date.now() / 1000) + 1800,
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Handling Expired Sessions

```typescript
// Listen for expiration in webhooks
if (event.type === 'checkout.session.expired') {
  const session = event.data.object as Stripe.Checkout.Session;
  // Release any held inventory
  await releaseInventoryHold(session.metadata?.order_id);
}
```

---

## Customer Management

### Associate with Existing Customer

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  customer: 'cus_xxx',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Create Customer Automatically

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  customer_creation: 'always', // Always create a Stripe customer
  customer_email: 'jenny@example.com',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Pre-Fill Customer Email

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  customer_email: 'jenny@example.com',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

---

## Common Pitfalls

1. **Relying on success URL for fulfillment**: The customer may close their browser before the redirect. Always use webhooks to trigger fulfillment.

2. **Not handling async payment methods**: Bank transfers and vouchers complete asynchronously. Check `payment_status` in `checkout.session.completed` and listen for `async_payment_succeeded`.

3. **Using both `discounts` and `allow_promotion_codes`**: These are mutually exclusive. Use one or the other.

4. **Not retrieving line items in webhooks**: The webhook payload for `checkout.session.completed` does NOT include line items. Call `stripe.checkout.sessions.listLineItems()` to get them.

5. **Forgetting to handle expired sessions**: Sessions expire after 24 hours. If you hold inventory during checkout, release it on expiration.

6. **Not including `session_id` in success URL**: Without `{CHECKOUT_SESSION_ID}` in the success URL, you cannot verify the payment status on the confirmation page.

7. **Missing webhook signature verification**: Always verify `Stripe-Signature` using `express.raw()` middleware. JSON-parsed bodies will fail verification.

8. **Not testing with async payment methods**: Test with bank transfers and other delayed methods to ensure your async webhook handlers work correctly.

9. **Setting `expires_at` below minimum**: The minimum is 30 minutes (1800 seconds) from now. Setting it lower will cause an error.

10. **Creating sessions without idempotency for retry-sensitive flows**: If your server endpoint that creates sessions is retried, you may create duplicate sessions. Consider adding idempotency keys.
