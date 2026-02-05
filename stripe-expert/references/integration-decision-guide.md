# Stripe Integration Decision Guide

The definitive reference for choosing HOW to implement Stripe. This guide covers integration approaches, not product selection. Use it to determine the right architecture, SDKs, and patterns for each part of a Stripe implementation.

---

## 1. Payment Acceptance Decision Tree

### Level of Control

The single most important decision is how much UI control you need over the payment experience.

```
How much UI control do you need?
|
+-- No code at all?
|   -> Payment Links
|
+-- Hosted page (minimal code)?
|   -> Checkout Sessions
|
+-- Embedded in your app (Stripe UI components)?
|   -> Payment Element (via Stripe Elements)
|
+-- Fully custom UI?
    -> Payment Intents API + custom form
```

#### Payment Links

**What it is:** A no-code, shareable URL that opens a Stripe-hosted payment page.

| Attribute | Detail |
|-----------|--------|
| Code required | None |
| UI control | Minimal (logo, colors, product images) |
| Payment methods | Automatic (Stripe selects optimal set) |
| SCA/3DS | Handled automatically |
| Recurring | Supported |
| Dynamic pricing | Not supported |
| Embeddable | Yes, as a button or QR code |

**Choose this when:**
- Launching quickly with no developer resources
- Selling via social media, email, or messaging
- Simple product catalog with fixed prices
- Internal invoicing or donation collection

**Do NOT choose this when:**
- You need dynamic pricing (calculated at runtime)
- You require a fully branded checkout experience
- You need to pass custom metadata programmatically
- Your flow requires pre-checkout logic (inventory checks, address validation)

#### Checkout Sessions

**What it is:** A server-created session that redirects customers to a Stripe-hosted payment page, then back to your site on completion.

| Attribute | Detail |
|-----------|--------|
| Code required | Server-side only (create session + handle redirect) |
| UI control | Limited (branding, custom fields, some layout options) |
| Payment methods | Automatic or manual selection |
| SCA/3DS | Handled automatically |
| Recurring | Supported (mode: 'subscription') |
| Dynamic pricing | Supported (line items set server-side) |
| Tax collection | Built-in via Stripe Tax |
| Coupons/promotions | Built-in |
| Shipping | Address collection + shipping rate calculation |

```js
// Server: Create a Checkout Session
const session = await stripe.checkout.sessions.create({
  mode: 'payment', // or 'subscription' or 'setup'
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});

// Client: Redirect to Checkout
window.location.href = session.url;
// OR use stripe.redirectToCheckout({ sessionId: session.id });
```

**Choose this when:**
- Building an MVP or standard e-commerce flow
- You want Stripe to handle PCI, SCA, payment method display, and mobile optimization
- You need subscription signups with trial periods
- You want built-in tax calculation, coupons, or shipping
- You need the fastest path to production-ready payments

**Do NOT choose this when:**
- You cannot tolerate a redirect away from your domain
- You need inline or multi-step checkout within your app
- You require real-time form validation or custom checkout logic

**Embedded Checkout (hybrid option):**
Stripe also offers an embedded version of Checkout that renders inside an iframe on your site, combining the simplicity of Checkout with the seamlessness of staying on your domain.

```js
// Server: Create session with ui_mode: 'embedded'
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  ui_mode: 'embedded',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  return_url: 'https://example.com/return?session_id={CHECKOUT_SESSION_ID}',
});

// Client: Mount embedded checkout
const checkout = await stripe.initEmbeddedCheckout({
  clientSecret: session.client_secret,
});
checkout.mount('#checkout');
```

#### Payment Element (Stripe Elements)

**What it is:** A pre-built, customizable UI component that renders inside your page. It dynamically displays the optimal set of payment methods and handles all payment method-specific logic.

| Attribute | Detail |
|-----------|--------|
| Code required | Frontend + backend |
| UI control | High (CSS theming, layout, custom surrounding UI) |
| Payment methods | Automatic (dynamic) or manual |
| SCA/3DS | Handled by Elements SDK |
| Recurring | Yes, via Subscription API + Elements |
| PCI scope | SAQ-A (Stripe handles card data) |

```js
// Server: Create a PaymentIntent
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
});

// Client: Mount the Payment Element
const elements = stripe.elements({
  clientSecret: paymentIntent.client_secret,
});
const paymentElement = elements.create('payment');
paymentElement.mount('#payment-element');

// Client: Confirm payment
const { error } = await stripe.confirmPayment({
  elements,
  confirmParams: { return_url: 'https://example.com/return' },
});
```

**Choose this when:**
- You want the checkout experience embedded in your site
- You need a branded, customized payment form
- You want automatic payment method optimization without redirects
- You need to combine payment with custom UI (order summary, address forms, etc.)
- Building a SaaS checkout or in-app purchase flow

**Do NOT choose this when:**
- You need absolute pixel-level control over every input field
- You want to avoid any frontend Stripe SDK dependency

#### Payment Intents API + Custom Form

**What it is:** Direct API usage with your own form fields, giving you total control over the UI. You collect card details via individual Stripe Elements (CardNumber, CardExpiry, CardCvc) or handle non-card methods entirely through API calls.

| Attribute | Detail |
|-----------|--------|
| Code required | Significant frontend + backend |
| UI control | Total |
| Payment methods | Manual implementation per method |
| SCA/3DS | Must handle `requires_action` status yourself |
| PCI scope | SAQ-A (with individual card Elements) or SAQ-D (raw card data) |

**Choose this when:**
- You have very specific UI requirements that Payment Element cannot satisfy
- You are building a payment terminal, POS, or kiosk interface
- You need to handle payment method-specific flows manually

**Do NOT choose this when:**
- Payment Element can achieve your design (it almost always can)
- You want automatic payment method selection
- You want to minimize PCI compliance burden

### Server-Side vs Client-Side Confirmation

| Approach | How it works | When to use |
|----------|-------------|-------------|
| **Client-side confirmation** | Server creates PaymentIntent, client calls `stripe.confirmPayment()` | Default for web. Browser handles 3DS redirects natively. |
| **Server-side confirmation** | Server creates PaymentIntent with `confirm: true` and `return_url` | Terminal/POS, server-to-server, or when client SDK is unavailable. Requires handling `requires_action` status. |

**Security implications:**
- Client-side confirmation is the standard and recommended approach. The `client_secret` only grants the ability to confirm that specific PaymentIntent, not read/write other data.
- Server-side confirmation requires your server to handle the full lifecycle, including 3DS challenges via redirect URLs.
- Never expose your secret API key to the client. Use publishable keys on the frontend, secret keys on the backend.

### Quick Comparison Table

| Feature | Payment Links | Checkout | Payment Element | Custom |
|---------|--------------|----------|-----------------|--------|
| Code required | None | Server only | Frontend + server | Extensive |
| Stays on your site | No | No (or embedded) | Yes | Yes |
| Payment method auto-selection | Yes | Yes | Yes | No |
| SCA handling | Automatic | Automatic | Automatic | Manual |
| Subscriptions | Yes | Yes | Yes (via API) | Yes (via API) |
| Custom UI | Minimal | Limited | High | Total |
| PCI burden | None | None | SAQ-A | SAQ-A or SAQ-D |
| Time to integrate | Minutes | Hours | Days | Weeks |

---

## 2. Subscription / Billing Implementation Paths

### Creating Subscriptions

```
How do users subscribe?
|
+-- New customer, simple plan selection?
|   -> Checkout Session (mode: 'subscription')
|   Fastest path. Stripe handles payment collection, SCA, trials.
|
+-- Existing customer, or complex plan selection UI?
|   -> Subscription API + Payment Element
|   Create subscription server-side, use Payment Element for payment.
|
+-- Customer self-service (upgrade/downgrade/cancel)?
|   -> Customer Portal
|   Stripe-hosted portal for managing existing subscriptions.
|
+-- Embedded self-service in your app?
    -> Subscription API + your UI
    Build plan selection, call API to update subscription.
```

#### Checkout Session for Subscriptions

```js
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{
    price: 'price_monthly_pro',
    quantity: 1,
  }],
  subscription_data: {
    trial_period_days: 14,
    metadata: { plan: 'pro' },
  },
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/pricing',
});
```

**Best for:** New customer acquisition, simple plan selection, trial signups.

#### Subscription API + Payment Element

```js
// Server: Create subscription with incomplete status
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_monthly_pro' }],
  payment_behavior: 'default_incomplete',
  payment_settings: {
    save_default_payment_method: 'on_subscription',
  },
  expand: ['latest_invoice.payment_intent'],
});

// Return client_secret to frontend
const clientSecret =
  subscription.latest_invoice.payment_intent.client_secret;

// Client: Use Payment Element to collect payment
const elements = stripe.elements({ clientSecret });
// ... mount and confirm
```

**Best for:** Existing customers, complex plan builders, multi-step flows.

#### Customer Portal

```js
// Server: Create portal session
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
});

// Redirect customer
res.redirect(portalSession.url);
```

Configure the portal in Dashboard > Settings > Billing > Customer portal. Control which actions customers can take (cancel, switch plans, update payment method).

**Best for:** Self-service plan management without building UI.

### Pricing Model Implementation

| Model | Stripe Concept | Implementation |
|-------|---------------|----------------|
| **Flat rate** | Single Price object | `price: 'price_xxx'` on subscription item |
| **Per-seat** | Price + `quantity` | Update `quantity` on subscription item when seats change |
| **Tiered (graduated)** | Tiered pricing on Price | Define tiers in Dashboard or API; Stripe calculates automatically |
| **Tiered (volume)** | Tiered pricing (volume mode) | All units priced at the tier they fall into |
| **Usage-based (modern)** | Billing Meters | Report usage via Meter Events API; Stripe aggregates and bills |
| **Usage-based (legacy)** | Usage Records | Report usage records on subscription items; deprecated path |
| **Hybrid** | Multiple prices on one subscription | Add multiple `items` to a single subscription |

#### Per-Seat Example

```js
// Initial creation
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_per_seat', quantity: 5 }],
});

// Update seat count (prorates by default)
await stripe.subscriptions.update(subscription.id, {
  items: [{
    id: subscription.items.data[0].id,
    quantity: 10,
  }],
  proration_behavior: 'create_prorations', // or 'none', 'always_invoice'
});
```

#### Usage-Based with Billing Meters (Modern Approach)

```js
// Report usage event
await stripe.billing.meterEvents.create({
  event_name: 'api_calls',
  payload: {
    value: '150',
    stripe_customer_id: 'cus_xxx',
  },
});
```

Meters aggregate usage automatically. Attach a meter to a price, and Stripe calculates the invoice amount at billing time.

#### Hybrid (Flat Base + Usage)

```js
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: 'price_base_monthly' },    // $49/mo flat
    { price: 'price_per_api_call' },     // $0.01 per call (metered)
  ],
});
```

### Proration Behavior

| Behavior | Effect |
|----------|--------|
| `create_prorations` (default) | Creates proration line items on next invoice |
| `always_invoice` | Immediately invoices for the proration |
| `none` | No proration; change takes effect at next billing cycle |

---

## 3. Connect Integration Paths

### Account Type Decision Matrix

| Factor | Standard | Express | Custom |
|--------|----------|---------|--------|
| Seller has existing Stripe account | Yes, ideal | No | No |
| Onboarding experience | Stripe-branded (full) | Stripe-branded (streamlined) | Your branded |
| Dashboard access for seller | Full Stripe Dashboard | Express Dashboard | None (you build it) |
| Stripe branding visible | Yes | Yes | No |
| Identity verification | Stripe handles | Stripe handles | You handle (via API) |
| Payout controls | Seller manages | Platform can manage | Platform manages |
| Implementation effort | Low | Medium | High |
| Ongoing maintenance | Low | Medium | High |

```
What kind of platform are you building?
|
+-- Marketplace where sellers already use Stripe?
|   -> Standard accounts
|   Example: App store where developers have their own Stripe accounts
|
+-- Platform where you onboard sellers?
|   |
|   +-- Need white-label experience?
|   |   -> Custom accounts
|   |   Example: Shopify (sellers never see Stripe branding)
|   |
|   +-- Default choice?
|       -> Express accounts
|       Example: Lyft, DoorDash (streamlined seller onboarding)
|
+-- SaaS platform with payments for customers?
    -> Express accounts (usually)
    Example: Squarespace (merchants use Express to accept payments)
```

### Charge Flow Selection

```
Who is the customer's relationship with?
|
+-- Customer pays the connected account directly?
|   -> Direct charges
|   - PaymentIntent created on connected account
|   - Platform takes application_fee_amount
|   - Connected account is the merchant of record
|   - Customer sees connected account on statement
|
+-- Customer pays the platform, funds go to seller?
|   -> Destination charges
|   - PaymentIntent created on platform
|   - transfer_data.destination specifies connected account
|   - Platform is merchant of record
|   - Customer sees platform on statement
|
+-- Need to split funds across multiple parties?
    -> Separate charges and transfers
    - PaymentIntent on platform
    - Separate Transfer objects to each connected account
    - Most flexible, most complex
    - Required for multi-seller cart checkout
```

#### Direct Charges

```js
// Create PaymentIntent on connected account
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 1000, // Platform's cut
}, {
  stripeAccount: 'acct_connected', // On behalf of connected account
});
```

#### Destination Charges

```js
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  transfer_data: {
    destination: 'acct_connected',
    amount: 9000, // Amount transferred to connected account
  },
});
```

#### Separate Charges and Transfers

```js
// Step 1: Charge the customer
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
});

// Step 2: Transfer to multiple connected accounts
await stripe.transfers.create({
  amount: 4000,
  currency: 'usd',
  destination: 'acct_seller_1',
  transfer_group: 'order_123',
});

await stripe.transfers.create({
  amount: 5000,
  currency: 'usd',
  destination: 'acct_seller_2',
  transfer_group: 'order_123',
});
```

### Charge Flow Comparison

| Feature | Direct | Destination | Separate |
|---------|--------|-------------|----------|
| Statement descriptor | Connected account | Platform | Platform |
| Dispute liability | Connected account | Platform | Platform |
| Multi-party split | No | No | Yes |
| Refund handling | Connected account refunds | Platform refunds | Platform refunds |
| Payment methods | Connected account's | Platform's | Platform's |
| Complexity | Low | Low | High |

### Onboarding Approach

| Approach | Account Types | Description |
|----------|---------------|-------------|
| **Account Links** (hosted) | Express, Custom | Redirect to Stripe-hosted onboarding. Simplest. |
| **Embedded onboarding** | Express, Custom | Mount `<ConnectAccountOnboarding>` in your app. Seamless. |
| **OAuth** | Standard | User authorizes your platform to access their existing Stripe account. |

```js
// Account Links (hosted onboarding)
const account = await stripe.accounts.create({ type: 'express' });

const accountLink = await stripe.accountLinks.create({
  account: account.id,
  refresh_url: 'https://example.com/reauth',
  return_url: 'https://example.com/onboarding-complete',
  type: 'account_onboarding',
});
// Redirect user to accountLink.url
```

```jsx
// Embedded onboarding (React)
import { ConnectAccountOnboarding } from '@stripe/react-connect-js';

<ConnectAccountOnboarding
  onExit={() => console.log('Onboarding exited')}
/>
```

---

## 4. Treasury Implementation Path

### Prerequisites

Treasury requires an active Connect integration. You cannot use Treasury without Connect.

```
Implementation sequence:
1. Set up Connect (Express or Custom accounts)
2. Apply for Treasury access (Dashboard > More > Treasury)
3. Stripe reviews and approves your platform
4. Implement Treasury API
5. Test with test helpers before going live
```

### Core Concepts

| Concept | Description |
|---------|-------------|
| **FinancialAccount** | A money container (like a bank account) for connected accounts |
| **Transactions** | Money movements in/out of FinancialAccounts |
| **OutboundTransfer** | Send money to an external bank account |
| **OutboundPayment** | Send money to a third party |
| **InboundTransfer** | Pull money from an external bank account |
| **ReceivedCredit** | Money received (ACH, wire) |
| **ReceivedDebit** | Money pulled out (ACH debit) |

### Feature Activation Sequence

```
1. Create connected account
2. Create FinancialAccount for connected account
3. Request features:
   - deposit_insurance
   - financial_addresses.aba (for ACH routing number)
   - outbound_transfers.ach
   - outbound_transfers.us_domestic_wire
   - inbound_transfers.ach
   - card_issuing (if needed)
4. Wait for feature activation (webhook: treasury.financial_account.features_status_updated)
5. Connected account now has a "bank account" with routing/account numbers
```

### Testing Approach

```js
// Use test helpers to simulate received credits
await stripe.testHelpers.treasury.receivedCredits.create({
  financial_account: 'fa_xxx',
  network: 'ach',
  amount: 100000,
  currency: 'usd',
});

// Simulate received debits
await stripe.testHelpers.treasury.receivedDebits.create({
  financial_account: 'fa_xxx',
  network: 'ach',
  amount: 50000,
  currency: 'usd',
});
```

Test mode does not move real money. Use `stripe.testHelpers.treasury.*` to simulate all inbound flows. Outbound flows can be created normally in test mode and will succeed without moving real funds.

---

## 5. Frontend Framework Integration

### React

**Packages:** `@stripe/react-stripe-js` + `@stripe/stripe-js`

```jsx
// 1. Load Stripe (do this once, outside components)
import { loadStripe } from '@stripe/stripe-js';
const stripePromise = loadStripe('pk_test_xxx');

// 2. Wrap your checkout in Elements provider
import { Elements } from '@stripe/react-stripe-js';

function App() {
  const [clientSecret, setClientSecret] = useState('');

  useEffect(() => {
    // Fetch clientSecret from your server
    fetch('/api/create-payment-intent', { method: 'POST' })
      .then(res => res.json())
      .then(data => setClientSecret(data.clientSecret));
  }, []);

  return (
    clientSecret && (
      <Elements stripe={stripePromise} options={{ clientSecret }}>
        <CheckoutForm />
      </Elements>
    )
  );
}

// 3. Build your checkout form
import {
  PaymentElement,
  useStripe,
  useElements,
} from '@stripe/react-stripe-js';

function CheckoutForm() {
  const stripe = useStripe();
  const elements = useElements();
  const [error, setError] = useState(null);
  const [processing, setProcessing] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    setProcessing(true);
    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: 'https://example.com/return',
      },
    });

    if (error) {
      setError(error.message);
      setProcessing(false);
    }
    // If no error, customer is redirected to return_url
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button disabled={!stripe || processing}>
        {processing ? 'Processing...' : 'Pay'}
      </button>
      {error && <div>{error}</div>}
    </form>
  );
}
```

**Available Elements components:**
- `<PaymentElement />` - All-in-one payment method selection
- `<AddressElement />` - Shipping/billing address collection
- `<ExpressCheckoutElement />` - Apple Pay, Google Pay, Link
- `<LinkAuthenticationElement />` - Email input with Link autofill

### Next.js

**Server Components** for creating the PaymentIntent. **Client Components** for mounting Elements.

```tsx
// app/checkout/page.tsx (Server Component)
import Stripe from 'stripe';
import CheckoutForm from './CheckoutForm';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export default async function CheckoutPage() {
  const paymentIntent = await stripe.paymentIntents.create({
    amount: 2000,
    currency: 'usd',
    automatic_payment_methods: { enabled: true },
  });

  return (
    <CheckoutForm clientSecret={paymentIntent.client_secret!} />
  );
}
```

```tsx
// app/checkout/CheckoutForm.tsx (Client Component)
'use client';

import { loadStripe } from '@stripe/stripe-js';
import { Elements, PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js';

const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);

function PaymentForm() {
  const stripe = useStripe();
  const elements = useElements();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: { return_url: `${window.location.origin}/return` },
    });

    if (error) console.error(error.message);
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button disabled={!stripe}>Pay</button>
    </form>
  );
}

export default function CheckoutForm({ clientSecret }: { clientSecret: string }) {
  return (
    <Elements stripe={stripePromise} options={{ clientSecret }}>
      <PaymentForm />
    </Elements>
  );
}
```

**Webhook route handler:**

```ts
// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe';
import { headers } from 'next/headers';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: Request) {
  const body = await req.text();
  const sig = (await headers()).get('stripe-signature')!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err) {
    return new Response(`Webhook Error: ${err}`, { status: 400 });
  }

  switch (event.type) {
    case 'payment_intent.succeeded':
      // Handle successful payment
      break;
    case 'payment_intent.payment_failed':
      // Handle failed payment
      break;
  }

  return new Response('OK', { status: 200 });
}
```

### Vue

```js
// No official Vue wrapper; use Stripe.js directly
import { loadStripe } from '@stripe/stripe-js';

export default {
  async mounted() {
    this.stripe = await loadStripe('pk_test_xxx');
    const elements = this.stripe.elements({
      clientSecret: this.clientSecret,
    });
    const paymentElement = elements.create('payment');
    paymentElement.mount(this.$refs.paymentElement);
    this.elements = elements;
  },
  methods: {
    async handleSubmit() {
      const { error } = await this.stripe.confirmPayment({
        elements: this.elements,
        confirmParams: { return_url: 'https://example.com/return' },
      });
      if (error) this.errorMessage = error.message;
    },
  },
};
```

### Svelte

```svelte
<script>
  import { onMount } from 'svelte';
  import { loadStripe } from '@stripe/stripe-js';

  let stripe, elements;

  onMount(async () => {
    stripe = await loadStripe('pk_test_xxx');
    elements = stripe.elements({ clientSecret });
    const paymentElement = elements.create('payment');
    paymentElement.mount('#payment-element');
  });

  async function handleSubmit() {
    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: { return_url: 'https://example.com/return' },
    });
    if (error) errorMessage = error.message;
  }
</script>

<form on:submit|preventDefault={handleSubmit}>
  <div id="payment-element"></div>
  <button disabled={!stripe}>Pay</button>
</form>
```

### Vanilla JavaScript

```html
<script src="https://js.stripe.com/v3/"></script>
<script>
  const stripe = Stripe('pk_test_xxx');

  // Fetch clientSecret from your server
  fetch('/create-payment-intent', { method: 'POST' })
    .then(res => res.json())
    .then(({ clientSecret }) => {
      const elements = stripe.elements({ clientSecret });
      const paymentElement = elements.create('payment');
      paymentElement.mount('#payment-element');

      document.getElementById('payment-form')
        .addEventListener('submit', async (e) => {
          e.preventDefault();
          const { error } = await stripe.confirmPayment({
            elements,
            confirmParams: {
              return_url: 'https://example.com/return',
            },
          });
          if (error) {
            document.getElementById('error').textContent = error.message;
          }
        });
    });
</script>
```

### Mobile

#### React Native

**Package:** `@stripe/stripe-react-native`

```tsx
import { StripeProvider, usePaymentSheet } from '@stripe/stripe-react-native';

// Wrap app in provider
<StripeProvider publishableKey="pk_test_xxx">
  <App />
</StripeProvider>

// In your checkout component
function CheckoutScreen() {
  const { initPaymentSheet, presentPaymentSheet } = usePaymentSheet();

  const initializePayment = async () => {
    const { clientSecret } = await fetchPaymentIntent(); // Your server

    const { error } = await initPaymentSheet({
      paymentIntentClientSecret: clientSecret,
      merchantDisplayName: 'Your App',
    });
  };

  const handlePayment = async () => {
    const { error } = await presentPaymentSheet();
    if (error) {
      Alert.alert('Error', error.message);
    } else {
      Alert.alert('Success', 'Payment confirmed!');
    }
  };

  return <Button title="Pay" onPress={handlePayment} />;
}
```

#### iOS (Swift)

```swift
import StripePaymentSheet

var paymentSheet: PaymentSheet?

func preparePaymentSheet() {
    // Fetch PaymentIntent clientSecret from your server
    var configuration = PaymentSheet.Configuration()
    configuration.merchantDisplayName = "Your App"

    paymentSheet = PaymentSheet(
        paymentIntentClientSecret: clientSecret,
        configuration: configuration
    )
}

func presentPaymentSheet() {
    paymentSheet?.present(from: self) { result in
        switch result {
        case .completed:
            print("Payment complete!")
        case .canceled:
            print("Payment canceled.")
        case .failed(let error):
            print("Payment failed: \(error)")
        }
    }
}
```

#### Android (Kotlin)

```kotlin
import com.stripe.android.paymentsheet.PaymentSheet
import com.stripe.android.paymentsheet.PaymentSheetResult

class CheckoutActivity : AppCompatActivity() {
    lateinit var paymentSheet: PaymentSheet

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        paymentSheet = PaymentSheet(this, ::onPaymentSheetResult)
        // Fetch clientSecret from your server, then present
    }

    fun presentPaymentSheet(clientSecret: String) {
        paymentSheet.presentWithPaymentIntent(
            clientSecret,
            PaymentSheet.Configuration("Your App")
        )
    }

    fun onPaymentSheetResult(result: PaymentSheetResult) {
        when (result) {
            is PaymentSheetResult.Completed -> { /* Success */ }
            is PaymentSheetResult.Canceled -> { /* Canceled */ }
            is PaymentSheetResult.Failed -> { /* Error: result.error */ }
        }
    }
}
```

---

## 6. Backend Integration

### Node.js / TypeScript

**Package:** `stripe` (npm)

```bash
npm install stripe
```

```ts
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-12-18.acacia', // Pin your API version
  typescript: true,
});
```

#### Express.js Webhook Setup

```ts
import express from 'express';

const app = express();

// CRITICAL: Webhook endpoint must use raw body, not JSON-parsed body
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    const sig = req.headers['stripe-signature']!;
    let event: Stripe.Event;

    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err) {
      console.error('Webhook signature verification failed.');
      return res.status(400).send(`Webhook Error: ${err}`);
    }

    // Handle event
    switch (event.type) {
      case 'payment_intent.succeeded':
        const paymentIntent = event.data.object as Stripe.PaymentIntent;
        // Fulfill the order
        break;
    }

    res.json({ received: true });
  }
);

// All other routes use JSON parsing
app.use(express.json());
```

**Common mistake:** Applying `express.json()` middleware globally before the webhook route. The webhook endpoint MUST receive the raw request body for signature verification.

### Python

**Package:** `stripe` (pip)

```bash
pip install stripe
```

```python
import stripe

stripe.api_key = os.environ.get('STRIPE_SECRET_KEY')

# Create a PaymentIntent
payment_intent = stripe.PaymentIntent.create(
    amount=2000,
    currency='usd',
    automatic_payment_methods={'enabled': True},
)
```

#### Flask Webhook Setup

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/webhooks/stripe', methods=['POST'])
def stripe_webhook():
    payload = request.get_data()  # Raw body
    sig = request.headers.get('Stripe-Signature')

    try:
        event = stripe.Webhook.construct_event(
            payload, sig, os.environ['STRIPE_WEBHOOK_SECRET']
        )
    except (ValueError, stripe.error.SignatureVerificationError):
        return 'Invalid signature', 400

    if event['type'] == 'payment_intent.succeeded':
        payment_intent = event['data']['object']
        # Fulfill order

    return jsonify(success=True)
```

#### Django Webhook Setup

```python
from django.http import HttpResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_POST

@csrf_exempt
@require_POST
def stripe_webhook(request):
    payload = request.body
    sig = request.META.get('HTTP_STRIPE_SIGNATURE')

    try:
        event = stripe.Webhook.construct_event(
            payload, sig, settings.STRIPE_WEBHOOK_SECRET
        )
    except (ValueError, stripe.error.SignatureVerificationError):
        return HttpResponse(status=400)

    if event['type'] == 'payment_intent.succeeded':
        payment_intent = event['data']['object']
        # Fulfill order

    return HttpResponse(status=200)
```

### Ruby

```ruby
# Gemfile
gem 'stripe'

# Configuration
Stripe.api_key = ENV['STRIPE_SECRET_KEY']

# Create PaymentIntent
payment_intent = Stripe::PaymentIntent.create({
  amount: 2000,
  currency: 'usd',
  automatic_payment_methods: { enabled: true },
})

# Webhook (Sinatra)
post '/webhooks/stripe' do
  payload = request.body.read
  sig = request.env['HTTP_STRIPE_SIGNATURE']

  event = Stripe::Webhook.construct_event(
    payload, sig, ENV['STRIPE_WEBHOOK_SECRET']
  )

  case event.type
  when 'payment_intent.succeeded'
    # Handle
  end

  status 200
end
```

### Go

```go
import "github.com/stripe/stripe-go/v80"
import "github.com/stripe/stripe-go/v80/paymentintent"
import "github.com/stripe/stripe-go/v80/webhook"

stripe.Key = os.Getenv("STRIPE_SECRET_KEY")

// Create PaymentIntent
params := &stripe.PaymentIntentParams{
    Amount:   stripe.Int64(2000),
    Currency: stripe.String(string(stripe.CurrencyUSD)),
    AutomaticPaymentMethods: &stripe.PaymentIntentAutomaticPaymentMethodsParams{
        Enabled: stripe.Bool(true),
    },
}
pi, err := paymentintent.New(params)

// Webhook handler
func webhookHandler(w http.ResponseWriter, req *http.Request) {
    body, _ := io.ReadAll(req.Body)
    sig := req.Header.Get("Stripe-Signature")

    event, err := webhook.ConstructEvent(body, sig, webhookSecret)
    if err != nil {
        w.WriteHeader(http.StatusBadRequest)
        return
    }

    switch event.Type {
    case "payment_intent.succeeded":
        // Handle
    }

    w.WriteHeader(http.StatusOK)
}
```

### Java

```java
import com.stripe.Stripe;
import com.stripe.model.PaymentIntent;
import com.stripe.param.PaymentIntentCreateParams;

Stripe.apiKey = System.getenv("STRIPE_SECRET_KEY");

PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
    .setAmount(2000L)
    .setCurrency("usd")
    .setAutomaticPaymentMethods(
        PaymentIntentCreateParams.AutomaticPaymentMethods.builder()
            .setEnabled(true)
            .build()
    )
    .build();

PaymentIntent paymentIntent = PaymentIntent.create(params);
```

### PHP

```php
\Stripe\Stripe::setApiKey(getenv('STRIPE_SECRET_KEY'));

$paymentIntent = \Stripe\PaymentIntent::create([
    'amount' => 2000,
    'currency' => 'usd',
    'automatic_payment_methods' => ['enabled' => true],
]);

// Webhook
$payload = @file_get_contents('php://input');
$sig = $_SERVER['HTTP_STRIPE_SIGNATURE'];

try {
    $event = \Stripe\Webhook::constructEvent(
        $payload, $sig, $webhookSecret
    );
} catch (\Exception $e) {
    http_response_code(400);
    exit();
}

switch ($event->type) {
    case 'payment_intent.succeeded':
        // Handle
        break;
}

http_response_code(200);
```

---

## 7. Webhook Architecture

### Webhook Strategy

Webhooks are the backbone of any Stripe integration. They notify your server about events that happen asynchronously (payment confirmations, subscription changes, disputes, etc.).

**Core principles:**
1. Always verify webhook signatures
2. Return 200 quickly, then process asynchronously
3. Handle duplicate events (idempotency)
4. Do not rely solely on client-side confirmation; always use webhooks as the source of truth

### Endpoint Design Patterns

**Single endpoint (simple):**
```
POST /webhooks/stripe
-> Route internally based on event.type
```

**Multiple endpoints (by domain):**
```
POST /webhooks/stripe/payments     -> payment_intent.* events
POST /webhooks/stripe/subscriptions -> invoice.*, customer.subscription.* events
POST /webhooks/stripe/connect       -> account.* events
```

**Recommended pattern:**

```ts
// Acknowledge immediately, process asynchronously
app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), async (req, res) => {
  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      req.headers['stripe-signature']!,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err) {
    return res.status(400).send();
  }

  // Return 200 immediately
  res.json({ received: true });

  // Process asynchronously (queue, background job, etc.)
  await processEvent(event);
});

async function processEvent(event: Stripe.Event) {
  // Idempotency: Check if already processed
  const existing = await db.stripeEvents.findUnique({
    where: { eventId: event.id },
  });
  if (existing) return; // Already processed

  // Record event
  await db.stripeEvents.create({
    data: { eventId: event.id, type: event.type, processedAt: new Date() },
  });

  // Handle by type
  switch (event.type) {
    case 'payment_intent.succeeded':
      await fulfillOrder(event.data.object as Stripe.PaymentIntent);
      break;
    // ...
  }
}
```

### Retry Handling

Stripe retries webhook deliveries for up to 3 days with exponential backoff. Your endpoint should:

1. Return `2xx` status code within 20 seconds
2. Be idempotent (processing the same event twice should be safe)
3. Process asynchronously if the handler takes more than a few seconds

If your endpoint consistently fails, Stripe disables it and emails you.

### Critical Events by Product Area

#### Payments

| Event | When to listen | Action |
|-------|---------------|--------|
| `payment_intent.succeeded` | Always | Fulfill order, send receipt |
| `payment_intent.payment_failed` | Always | Notify customer, retry logic |
| `payment_intent.requires_action` | If using manual confirmation | Prompt customer for 3DS |
| `charge.dispute.created` | Always | Alert team, gather evidence |
| `charge.refunded` | Always | Update order status |

#### Subscriptions

| Event | When to listen | Action |
|-------|---------------|--------|
| `customer.subscription.created` | Always | Provision access |
| `customer.subscription.updated` | Always | Handle plan changes |
| `customer.subscription.deleted` | Always | Revoke access |
| `invoice.paid` | Always | Confirm billing period, send receipt |
| `invoice.payment_failed` | Always | Notify customer, dunning logic |
| `invoice.upcoming` | If you send advance notices | Notify customer of upcoming charge |
| `customer.subscription.trial_will_end` | If using trials | Notify 3 days before trial ends |

#### Connect

| Event | When to listen | Action |
|-------|---------------|--------|
| `account.updated` | Always | Check verification status, capabilities |
| `account.application.deauthorized` | Always | Handle disconnected account |
| `payout.paid` | If tracking payouts | Confirm payout landed |
| `payout.failed` | Always | Alert, retry or update bank info |

#### Checkout

| Event | When to listen | Action |
|-------|---------------|--------|
| `checkout.session.completed` | Always with Checkout | Fulfill order / provision subscription |
| `checkout.session.expired` | Optional | Clean up pending orders |
| `checkout.session.async_payment_succeeded` | If accepting delayed payment methods | Final fulfillment for bank debits |
| `checkout.session.async_payment_failed` | If accepting delayed payment methods | Handle failed bank debits |

#### Billing / Invoicing

| Event | When to listen | Action |
|-------|---------------|--------|
| `invoice.finalized` | If you customize invoices | Last chance to modify |
| `invoice.payment_action_required` | Always | Customer needs to authenticate |
| `billing.meter.error_report_triggered` | If using meters | Fix meter reporting issues |

### Local Development with Stripe CLI

```bash
# Install
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward events to your local server
stripe listen --forward-to localhost:3000/webhooks/stripe

# The CLI prints a webhook signing secret (whsec_xxx)
# Use this as STRIPE_WEBHOOK_SECRET locally

# Trigger specific events for testing
stripe trigger payment_intent.succeeded
stripe trigger customer.subscription.created
stripe trigger invoice.payment_failed
```

---

## 8. Testing Strategy

### Test Cards

#### Basic Test Cards

| Card Number | Behavior |
|------------|----------|
| `4242 4242 4242 4242` | Succeeds |
| `4000 0000 0000 0002` | Declined (generic) |
| `4000 0000 0000 9995` | Declined (insufficient funds) |
| `4000 0000 0000 9987` | Declined (lost card) |
| `4000 0000 0000 9979` | Declined (stolen card) |
| `4000 0000 0000 0069` | Declined (expired card) |
| `4000 0000 0000 0127` | Declined (incorrect CVC) |
| `4000 0000 0000 0119` | Declined (processing error) |

#### 3D Secure Test Cards

| Card Number | Behavior |
|------------|----------|
| `4000 0025 0000 3155` | Requires 3DS authentication (succeeds after) |
| `4000 0000 0000 3220` | Requires 3DS on all transactions |
| `4000 0084 0000 1629` | 3DS required, authentication fails |
| `4000 0000 0000 3063` | 3DS required, authentication succeeds |

#### Other Payment Methods (Test Mode)

| Method | Test details |
|--------|-------------|
| **SEPA Direct Debit** | Use IBAN `DE89370400440532013000` (succeeds) |
| **ACH Direct Debit** | Use routing `110000000`, account `000123456789` (succeeds) |
| **Bancontact/iDEAL/etc.** | Test mode auto-completes the redirect flow |

**For all test cards:** Use any future expiration date, any 3-digit CVC, and any billing postal code.

### Test Mode vs Live Mode

| Aspect | Test Mode | Live Mode |
|--------|-----------|-----------|
| API keys | `sk_test_*` / `pk_test_*` | `sk_live_*` / `pk_live_*` |
| Real money | No | Yes |
| Real payment methods | No (test cards only) | Yes |
| Webhooks | Fully functional | Fully functional |
| Connect onboarding | Simulated (pre-fill with test data) | Real identity verification |
| Payouts | Simulated | Real bank transfers |
| Disputes | Can be simulated with test cards | Real disputes |
| Rate limits | Same as live | Standard limits |
| Dashboard | Separate test data view | Real data |

**What does NOT work in test mode:**
- Real card charges
- Real bank transfers
- Real identity verification (Connect uses test data)
- Some payment method redirects may behave slightly differently

### Test Clocks (Subscription Testing)

Test clocks let you simulate the passage of time for subscriptions without waiting days or months.

```js
// Create a test clock
const testClock = await stripe.testHelpers.testClocks.create({
  frozen_time: Math.floor(Date.now() / 1000), // Start at now
  name: 'Monthly billing test',
});

// Create a customer attached to the test clock
const customer = await stripe.customers.create({
  test_clock: testClock.id,
  email: 'test@example.com',
});

// Create a subscription for this customer
const subscription = await stripe.subscriptions.create({
  customer: customer.id,
  items: [{ price: 'price_monthly' }],
  trial_period_days: 14,
});

// Advance time by 15 days (past trial)
await stripe.testHelpers.testClocks.advance(testClock.id, {
  frozen_time: Math.floor(Date.now() / 1000) + (15 * 24 * 60 * 60),
});
// This triggers trial_will_end, invoice.created, invoice.paid, etc.

// Advance another month
await stripe.testHelpers.testClocks.advance(testClock.id, {
  frozen_time: Math.floor(Date.now() / 1000) + (45 * 24 * 60 * 60),
});
// This triggers the next billing cycle
```

**Key rules for test clocks:**
- Customers attached to a test clock can only be used with that clock
- Time can only move forward, never backward
- Advancing time triggers all events that would normally occur
- Test clocks are only available in test mode
- Maximum 3 active test clocks per account (can delete and recreate)

### Stripe CLI for Testing

```bash
# Listen for all events
stripe listen --forward-to localhost:3000/webhooks/stripe

# Listen for specific events only
stripe listen --events payment_intent.succeeded,invoice.paid \
  --forward-to localhost:3000/webhooks/stripe

# Trigger a specific event
stripe trigger payment_intent.succeeded

# Trigger with a fixture (custom data)
stripe trigger customer.subscription.created \
  --override customer:email=test@example.com

# View recent events
stripe events list --limit 5

# Tail logs
stripe logs tail
```

---

## 9. Migration Paths

### Moving Between Integration Types

#### Payment Links to Checkout Sessions

**When to migrate:** You need dynamic pricing, programmatic control, or custom metadata.

**Steps:**
1. Keep existing Payment Links active (they continue to work)
2. Create Checkout Sessions server-side with equivalent line items
3. Redirect customers to the new session URL
4. Update your success/cancel URLs
5. Deactivate Payment Links when fully migrated

**Effort:** Low. The data model (prices, products) is the same.

#### Checkout Sessions to Payment Element

**When to migrate:** You need the payment form embedded on your site, or you need a multi-step checkout flow.

**Steps:**
1. Replace Checkout Session creation with PaymentIntent creation
2. Add Elements SDK to your frontend (`@stripe/stripe-js`, `@stripe/react-stripe-js`)
3. Mount `<PaymentElement>` where the "Pay" button was
4. Implement `stripe.confirmPayment()` on form submit
5. Handle the return URL for 3DS and redirect-based payment methods
6. Manually implement anything Checkout gave you for free:
   - Address collection (`<AddressElement>`)
   - Tax calculation (Stripe Tax API)
   - Coupon/promotion codes (manual UI + API)
   - Email receipt sending (API or your own)

**Effort:** Medium-High. You gain UI control but take on more responsibility.

#### Standard Accounts to Express Accounts (Connect)

**When to migrate:** This is generally NOT recommended. Standard and Express serve different use cases.

If you must:
1. Create new Express accounts for each seller
2. Migrate payment methods and customer relationships
3. Update charge flows (Standard uses direct charges by default; Express typically uses destination charges)
4. Re-onboard sellers through Express onboarding
5. Run both systems in parallel during migration

**Effort:** Very High. Involves re-onboarding all connected accounts.

### Upgrading Stripe API Versions

#### API Version Pinning

Every Stripe account has a default API version. You can also pin per-request:

```js
// Account default (set in Dashboard > Developers > API version)
const stripe = new Stripe('sk_test_xxx'); // Uses account default

// Pin in SDK initialization
const stripe = new Stripe('sk_test_xxx', {
  apiVersion: '2024-12-18.acacia',
});

// Pin per-request (rare)
const pi = await stripe.paymentIntents.create(
  { amount: 2000, currency: 'usd' },
  { apiVersion: '2024-12-18.acacia' }
);
```

#### Webhook API Version

Webhooks use the API version that was set when the webhook endpoint was created. To upgrade:

1. Check your current webhook endpoint's API version in Dashboard > Developers > Webhooks
2. Review the Stripe changelog for breaking changes between your version and the target
3. Update your webhook handler code to handle the new event shapes
4. Create a new webhook endpoint with the new API version (or update the existing one)
5. Test with `stripe trigger` using the CLI

**Important:** Webhook event payloads are shaped according to the webhook endpoint's API version, not your account's default version. If you upgrade your SDK but not your webhook endpoint, the event shapes will differ from what the SDK types expect.

#### Safe Upgrade Process

```
1. Read the changelog for all versions between current and target
2. Search your codebase for any fields mentioned as changed/removed
3. Update webhook handlers for new event shapes
4. Update SDK version in package.json
5. Pin the new API version in SDK initialization
6. Test thoroughly in test mode
7. Update webhook endpoint API version
8. Upgrade account default API version in Dashboard
9. Monitor logs for errors
```

### Version Compatibility Matrix

| Change Type | Impact | Example |
|-------------|--------|---------|
| New field added | Non-breaking | New `status_transitions` on PaymentIntent |
| Field removed | Breaking | Removed `sources` from Customer |
| Field type changed | Breaking | `amount` from string to integer |
| Enum value added | Usually non-breaking | New `status` value |
| Enum value removed | Breaking | Removed `status` value |
| Default behavior changed | Breaking | `proration_behavior` default change |

---

## Quick Reference: Choose Your Path

### "I just need to accept a payment"

| Situation | Approach |
|-----------|----------|
| Selling a product, no code | Payment Link |
| Selling a product, have a server | Checkout Session |
| Custom checkout page | Payment Element |
| Subscription signup | Checkout Session (mode: 'subscription') |
| Accepting a tip/donation | Payment Link or Checkout Session |

### "I need recurring billing"

| Situation | Approach |
|-----------|----------|
| Simple monthly/annual plans | Checkout Session (mode: 'subscription') |
| Free trial then paid | Checkout Session + `trial_period_days` |
| Per-seat pricing | Subscription API + quantity updates |
| Usage-based billing | Billing Meters + metered price |
| Customer self-service portal | Stripe Customer Portal |

### "I'm building a platform/marketplace"

| Situation | Approach |
|-----------|----------|
| Sellers have Stripe accounts | Standard Connect accounts |
| Onboarding new sellers (default) | Express Connect accounts |
| Full white-label experience | Custom Connect accounts |
| Customer pays seller | Direct charges |
| Customer pays platform | Destination charges |
| Multi-seller cart | Separate charges and transfers |

### "I need to test"

| What | How |
|------|-----|
| Successful payment | Card `4242424242424242` |
| Failed payment | Card `4000000000000002` |
| 3DS authentication | Card `4000002500003155` |
| Subscription lifecycle | Test Clocks |
| Webhook handling | Stripe CLI `listen` + `trigger` |
| Connect onboarding | Test mode pre-fill |
