# Subscription Lifecycle

Complete guide to creating, updating, canceling, pausing, and reactivating Stripe subscriptions.

## Table of Contents

- [Subscription Statuses](#subscription-statuses)
- [Status Transitions](#status-transitions)
- [Creating Subscriptions](#creating-subscriptions)
  - [Via Checkout Session](#via-checkout-session)
  - [Via Payment Elements](#via-payment-elements)
  - [Via API (Server-Side)](#via-api-server-side)
- [Updating Subscriptions](#updating-subscriptions)
  - [Change Price / Plan](#change-price--plan)
  - [Change Quantity](#change-quantity)
  - [Add / Remove Items](#add--remove-items)
- [Canceling Subscriptions](#canceling-subscriptions)
  - [Immediate Cancellation](#immediate-cancellation)
  - [Cancel at Period End](#cancel-at-period-end)
  - [Cancel at Specific Date](#cancel-at-specific-date)
- [Reactivating Canceled Subscriptions](#reactivating-canceled-subscriptions)
- [Pausing Subscriptions](#pausing-subscriptions)
- [Resuming Paused Subscriptions](#resuming-paused-subscriptions)
- [Webhook Events](#webhook-events)
- [Common Pitfalls](#common-pitfalls)

---

## Subscription Statuses

| Status | Meaning | Provision Access? |
|--------|---------|-------------------|
| `trialing` | In free trial period, no charge yet | Yes |
| `active` | Payment succeeded, subscription in good standing | Yes |
| `incomplete` | Initial payment failed or requires action (3DS); 23-hour window to resolve | No (or limited) |
| `incomplete_expired` | 23-hour window expired without successful payment | No |
| `past_due` | Renewal payment failed; retries in progress | Yes (grace period) |
| `canceled` | Terminal state; subscription is ended | No |
| `unpaid` | All retry attempts exhausted; invoice remains open | No |
| `paused` | Payment collection paused (manually or trial end without payment method) | Configurable |

---

## Status Transitions

```
                    ┌──────────────┐
    Creation ──────>│  incomplete  │──── 23hrs expire ────> incomplete_expired
                    └──────┬───────┘
                           │ payment succeeds
                           v
    ┌──────────┐    ┌──────────────┐
    │ trialing │───>│    active    │<──── payment succeeds (retry)
    └──────────┘    └──────┬───────┘
         │                 │ renewal payment fails
         │                 v
         │          ┌──────────────┐
         │          │   past_due   │──── all retries fail ────> canceled/unpaid
         │          └──────────────┘
         │
         ├── trial ends, no payment method ──> paused
         └── trial ends, payment fails ──────> incomplete / past_due

    Any status ──── cancel_at_period_end ────> canceled (at period end)
    Any status ──── immediate cancel ─────────> canceled (now)
```

---

## Creating Subscriptions

### Via Checkout Session

Stripe-hosted payment page. Best for quick integration with built-in payment method collection.

```typescript
// Server: Create Checkout Session
const session = await stripe.checkout.sessions.create({
  customer: 'cus_xxx', // optional: Checkout creates customer if omitted
  mode: 'subscription',
  line_items: [
    {
      price: 'price_xxx',
      quantity: 1,
    },
  ],
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
  subscription_data: {
    trial_period_days: 14,       // optional trial
    metadata: { source: 'web' }, // optional metadata
  },
});

// Redirect customer to session.url
```

### Embedded Checkout

```typescript
// Server: Create embedded session
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  ui_mode: 'embedded',
  return_url: 'https://example.com/return?session_id={CHECKOUT_SESSION_ID}',
});

// Return session.client_secret to frontend
```

```typescript
// Client: Mount embedded checkout (React)
import { loadStripe } from '@stripe/stripe-js';
import {
  EmbeddedCheckoutProvider,
  EmbeddedCheckout,
} from '@stripe/react-stripe-js';

const stripePromise = loadStripe('pk_test_xxx');

function CheckoutPage() {
  const fetchClientSecret = async () => {
    const res = await fetch('/api/create-checkout', { method: 'POST' });
    const { clientSecret } = await res.json();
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

### Via Payment Elements

Custom UI with Stripe Elements for payment method collection. More control over the experience.

```typescript
// Server: Create subscription with incomplete status
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  payment_behavior: 'default_incomplete',
  payment_settings: {
    save_default_payment_method: 'on_subscription',
  },
  expand: ['latest_invoice.payment_intent'],
});

// Return client_secret to frontend
const clientSecret =
  subscription.latest_invoice.payment_intent.client_secret;
```

```typescript
// Client: Confirm payment with Elements (React)
import { useStripe, useElements, PaymentElement } from '@stripe/react-stripe-js';

function PaymentForm({ clientSecret }: { clientSecret: string }) {
  const stripe = useStripe();
  const elements = useElements();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    const { error } = await stripe.confirmPayment({
      elements,
      confirmParams: {
        return_url: 'https://example.com/success',
      },
    });

    if (error) {
      // Show error to customer
      console.error(error.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <PaymentElement />
      <button type="submit">Subscribe</button>
    </form>
  );
}
```

### Via API (Server-Side)

For customers with a saved payment method. No frontend interaction needed.

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  default_payment_method: 'pm_xxx',
  payment_behavior: 'error_if_incomplete', // fail if payment doesn't succeed
  expand: ['latest_invoice.payment_intent'],
});

// Subscription is active immediately if payment succeeds
console.log(subscription.status); // 'active'
```

### Payment Behavior Options

| Value | Behavior |
|-------|----------|
| `default_incomplete` | Creates `incomplete` subscription; requires client-side confirmation. Recommended for new payment methods. |
| `allow_incomplete` | Attempts payment; subscription becomes `incomplete` if it fails. Allows asynchronous resolution. |
| `error_if_incomplete` | Throws error if payment fails immediately. Best for saved/known-good payment methods. |

---

## Updating Subscriptions

### Change Price / Plan

```typescript
const subscription = await stripe.subscriptions.retrieve('sub_xxx');

await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    price: 'price_new_xxx', // new price ID
  }],
  proration_behavior: 'create_prorations', // default
  // 'always_invoice' - charge immediately
  // 'none' - no proration, new price at next renewal
});
```

### Change Quantity

```typescript
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    quantity: 10, // new seat count
  }],
  proration_behavior: 'always_invoice', // charge difference immediately
});
```

### Add / Remove Items

```typescript
// Add a new item (e.g., add-on)
await stripe.subscriptions.update('sub_xxx', {
  items: [
    { id: 'si_existing', price: 'price_base' },       // keep existing
    { price: 'price_addon', quantity: 1 },              // add new item
  ],
});

// Remove an item by setting deleted
await stripe.subscriptions.update('sub_xxx', {
  items: [
    { id: 'si_addon', deleted: true }, // remove this item
  ],
});
```

### Update with Billing Cycle Anchor Reset

```typescript
// Reset billing cycle to now (charges prorated amount immediately)
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    price: 'price_new_xxx',
  }],
  billing_cycle_anchor: 'now',
  proration_behavior: 'create_prorations',
});
```

---

## Canceling Subscriptions

### Immediate Cancellation

```typescript
const canceledSub = await stripe.subscriptions.cancel('sub_xxx');
// Status immediately becomes 'canceled'
// No further invoices generated
```

### Cancel at Period End

```typescript
const subscription = await stripe.subscriptions.update('sub_xxx', {
  cancel_at_period_end: true,
});
// Customer retains access until current_period_end
// Status stays 'active' until then, then becomes 'canceled'
```

### Cancel at Specific Date

```typescript
const cancelDate = Math.floor(Date.now() / 1000) + 7 * 86400; // 7 days from now

await stripe.subscriptions.update('sub_xxx', {
  cancel_at: cancelDate,
});
```

### Cancel with Refund

```typescript
// Cancel immediately with prorated refund
await stripe.subscriptions.cancel('sub_xxx', {
  prorate: true,      // generate credit for unused time
  invoice_now: true,   // finalize outstanding usage/prorations
});
```

### Cancel with Invoice for Outstanding Usage

```typescript
// For metered/usage-based: invoice outstanding usage before canceling
await stripe.subscriptions.cancel('sub_xxx', {
  invoice_now: true, // creates final invoice for any pending items
});
```

---

## Reactivating Canceled Subscriptions

### Before Period End (cancel_at_period_end was true)

```typescript
// Undo the scheduled cancellation
await stripe.subscriptions.update('sub_xxx', {
  cancel_at_period_end: false,
});
// Subscription continues as normal
```

### After Cancellation (create new subscription)

Once a subscription status is `canceled`, it cannot be reactivated. Create a new subscription:

```typescript
// Get customer's latest payment method
const customer = await stripe.customers.retrieve('cus_xxx', {
  expand: ['invoice_settings.default_payment_method'],
});

const newSubscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  default_payment_method: customer.invoice_settings.default_payment_method?.id,
  payment_behavior: 'error_if_incomplete',
});
```

---

## Pausing Subscriptions

Pause payment collection without canceling. The subscription relationship is preserved.

### Pause with Different Invoice Behaviors

```typescript
// Void invoices during pause (most common)
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: {
    behavior: 'void',
    resumes_at: Math.floor(Date.now() / 1000) + 30 * 86400, // auto-resume in 30 days
  },
});

// Keep invoices as drafts (can collect later)
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: {
    behavior: 'keep_as_draft',
  },
});

// Mark invoices as uncollectible
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: {
    behavior: 'mark_uncollectible',
  },
});
```

### Pause Behavior Options

| Behavior | Invoices During Pause | Can Collect Later? |
|----------|----------------------|-------------------|
| `void` | Immediately voided | No |
| `keep_as_draft` | Kept as drafts (auto_advance=false) | Yes (set auto_advance=true) |
| `mark_uncollectible` | Marked uncollectible | Via customer balance only |

---

## Resuming Paused Subscriptions

```typescript
// Resume immediately (remove pause_collection)
await stripe.subscriptions.update('sub_xxx', {
  pause_collection: '', // empty string removes pause
});

// If behavior was 'keep_as_draft', also finalize draft invoices:
const invoices = await stripe.invoices.list({
  subscription: 'sub_xxx',
  status: 'draft',
});

for (const invoice of invoices.data) {
  await stripe.invoices.update(invoice.id, { auto_advance: true });
  await stripe.invoices.finalizeInvoice(invoice.id);
}
```

### Resume Paused Subscription (from trial_settings pause)

```typescript
// When trial ended without payment method and subscription paused
await stripe.subscriptions.resume('sub_xxx', {
  billing_cycle_anchor: 'now', // optional: reset billing cycle
});
```

---

## Webhook Events

### Essential Subscription Events

```typescript
// Webhook handler
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'],
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'customer.subscription.created': {
      const subscription = event.data.object;
      // Provision access based on subscription.status
      // status may be 'trialing', 'active', or 'incomplete'
      await provisionAccess(subscription.customer, subscription.items.data);
      break;
    }

    case 'customer.subscription.updated': {
      const subscription = event.data.object;
      const previous = event.data.previous_attributes;

      // Check for plan changes
      if (previous.items) {
        await updateEntitlements(subscription.customer, subscription.items.data);
      }

      // Check for cancellation scheduling
      if (subscription.cancel_at_period_end && !previous.cancel_at_period_end) {
        await notifyPendingCancellation(subscription);
      }

      // Check for status changes
      if (previous.status && previous.status !== subscription.status) {
        await handleStatusChange(subscription, previous.status);
      }
      break;
    }

    case 'customer.subscription.deleted': {
      const subscription = event.data.object;
      // Revoke access - subscription is canceled
      await revokeAccess(subscription.customer);
      break;
    }

    case 'customer.subscription.paused': {
      const subscription = event.data.object;
      // Handle paused state (e.g., show banner, restrict features)
      await handlePaused(subscription.customer);
      break;
    }

    case 'customer.subscription.resumed': {
      const subscription = event.data.object;
      // Restore access
      await restoreAccess(subscription.customer);
      break;
    }

    case 'customer.subscription.trial_will_end': {
      // Fired 3 days before trial ends
      const subscription = event.data.object;
      await sendTrialEndingEmail(subscription.customer, subscription.trial_end);
      break;
    }
  }

  res.json({ received: true });
});
```

### Event Reference

| Event | When It Fires |
|-------|--------------|
| `customer.subscription.created` | New subscription created |
| `customer.subscription.updated` | Any subscription property changes (status, items, cancel_at_period_end, etc.) |
| `customer.subscription.deleted` | Subscription reaches `canceled` status |
| `customer.subscription.paused` | Subscription enters `paused` status |
| `customer.subscription.resumed` | Subscription exits `paused` status |
| `customer.subscription.trial_will_end` | 3 days before trial expiration |
| `customer.subscription.pending_update_applied` | Pending update successfully applied |
| `customer.subscription.pending_update_expired` | Pending update expired without payment |

---

## Common Pitfalls

1. **23-hour window for `incomplete` subscriptions.** After creation with `default_incomplete` payment behavior, the customer has approximately 23 hours to complete payment. After that, the subscription transitions to `incomplete_expired` and cannot be recovered. Create a new subscription instead.

2. **`cancel_at_period_end` does not change status to `canceled` immediately.** The status remains `active` until the period ends. Check `cancel_at_period_end` boolean, not just `status`, to show the correct UI state.

3. **Canceled subscriptions cannot be reactivated.** Once status is `canceled`, the subscription object is terminal. You must create a new subscription. Only subscriptions with `cancel_at_period_end: true` that have not yet reached period end can be "reactivated" by setting it back to `false`.

4. **Pausing does not stop the subscription schedule.** If a subscription has a schedule, pausing only stops payment collection. The schedule phases continue advancing. You may need to also update the schedule.

5. **Always handle `requires_action` for 3D Secure.** When creating subscriptions with `default_incomplete`, the payment intent may have status `requires_action` (SCA/3DS). You must confirm on the client side or the subscription will expire.

6. **Webhook ordering is not guaranteed.** You may receive `invoice.paid` before `customer.subscription.created`. Design your webhook handler to be idempotent and handle events in any order.

7. **Expanding nested objects.** When creating subscriptions, always expand what you need in the response: `expand: ['latest_invoice.payment_intent']`. Without expansion, you get only IDs for nested objects.

8. **ACH/SEPA and other async payment methods.** These do not follow the `incomplete` flow. The subscription may go directly to `active` while payment is still processing. Handle `invoice.payment_failed` webhooks for these methods.
