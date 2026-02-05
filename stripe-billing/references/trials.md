# Subscription Trials

Complete guide to free trials, trial conversion, payment method collection, and trial management.

## Table of Contents

- [Overview](#overview)
- [Free Trial with Payment Method](#free-trial-with-payment-method)
- [Free Trial Without Payment Method](#free-trial-without-payment-method)
- [Trial End Behavior](#trial-end-behavior)
- [Trial Conversion Strategies](#trial-conversion-strategies)
- [The trial_end Parameter](#the-trial_end-parameter)
- [Extending Trials](#extending-trials)
- [Ending Trials Early](#ending-trials-early)
- [trial_will_end Webhook](#trial_will_end-webhook)
- [Combining Trials with Coupons](#combining-trials-with-coupons)
- [Combining Trials with Billing Cycle Anchors](#combining-trials-with-billing-cycle-anchors)
- [Combining Trials with One-Time Charges](#combining-trials-with-one-time-charges)
- [Usage-Based Billing During Trials](#usage-based-billing-during-trials)
- [Compliance Requirements](#compliance-requirements)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Trials delay payment on active subscriptions. During the trial:
- Subscription status is `trialing`
- A $0 invoice is created immediately
- No payment is charged until trial ends
- Maximum trial duration: 730 days (2 years)

When the trial ends, Stripe generates an invoice and attempts to charge it approximately 1 hour later.

---

## Free Trial with Payment Method

Collect payment upfront to maximize conversion. The card is validated but not charged until trial ends.

### Via Checkout Session

```typescript
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  customer: 'cus_xxx',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  subscription_data: {
    trial_period_days: 14,
  },
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
// Checkout collects payment method, but charges $0 during trial
```

### Via API with Payment Method

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  default_payment_method: 'pm_xxx',
  payment_settings: {
    save_default_payment_method: 'on_subscription',
  },
});

// subscription.status === 'trialing'
// subscription.trial_end === <unix_timestamp>
```

### Via Elements (Custom UI)

```typescript
// Server: Create subscription with trial
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  payment_behavior: 'default_incomplete',
  payment_settings: {
    save_default_payment_method: 'on_subscription',
  },
  expand: ['latest_invoice.payment_intent'],
});

// For trials, the setup_intent is used instead of payment_intent
// to validate the card without charging
const clientSecret = subscription.pending_setup_intent
  ? (await stripe.setupIntents.retrieve(subscription.pending_setup_intent)).client_secret
  : subscription.latest_invoice.payment_intent?.client_secret;

// Client: Confirm with SetupIntent or PaymentIntent
```

---

## Free Trial Without Payment Method

Allow users to try without any payment info. Higher signup rate but lower conversion.

### Create Trial Without Payment Method

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  trial_settings: {
    end_behavior: {
      missing_payment_method: 'pause', // 'pause' | 'cancel' | 'create_invoice'
    },
  },
});

// subscription.status === 'trialing'
// No payment method required
```

---

## Trial End Behavior

When the trial ends and no payment method is on file, `trial_settings.end_behavior.missing_payment_method` controls what happens:

### `cancel` (Default without explicit setting)

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  trial_settings: {
    end_behavior: {
      missing_payment_method: 'cancel',
    },
  },
});
// Trial ends -> subscription canceled immediately
// Webhook: customer.subscription.deleted
```

### `pause`

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  trial_settings: {
    end_behavior: {
      missing_payment_method: 'pause',
    },
  },
});
// Trial ends -> subscription status becomes 'paused'
// No invoices generated while paused
// Webhook: customer.subscription.paused
// Resume after collecting payment method:
// await stripe.subscriptions.resume('sub_xxx');
```

### `create_invoice`

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  trial_settings: {
    end_behavior: {
      missing_payment_method: 'create_invoice',
    },
  },
});
// Trial ends -> invoice generated
// If unpaid -> subscription moves to 'past_due'
// Standard dunning/retry logic applies
```

### Behavior Comparison

| Setting | Trial End (No Payment Method) | Access After Trial | Recovery Path |
|---------|-------------------------------|-------------------|---------------|
| `cancel` | Subscription canceled | Revoked | Create new subscription |
| `pause` | Subscription paused | Revoked | Collect payment method, resume |
| `create_invoice` | Invoice created, past_due | Grace period | Dunning/retry, collect payment |

---

## Trial Conversion Strategies

### Strategy 1: Email Reminders Before Trial Ends

```typescript
// Listen for trial_will_end webhook (fires 3 days before end)
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'customer.subscription.trial_will_end') {
    const subscription = event.data.object;

    // Check if payment method is attached
    if (!subscription.default_payment_method) {
      await sendTrialEndingEmail({
        customerId: subscription.customer,
        trialEnd: subscription.trial_end,
        portalUrl: await createPortalUrl(subscription.customer as string),
      });
    }
  }

  res.json({ received: true });
});

async function createPortalUrl(customerId: string): Promise<string> {
  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: 'https://example.com/account',
    flow_data: {
      type: 'payment_method_update',
    },
  });
  return session.url;
}
```

### Strategy 2: In-App Banner with Days Remaining

```typescript
// Server endpoint to get trial status
async function getTrialStatus(customerId: string) {
  const subscriptions = await stripe.subscriptions.list({
    customer: customerId,
    status: 'trialing',
    limit: 1,
  });

  if (subscriptions.data.length === 0) return null;

  const sub = subscriptions.data[0];
  const daysRemaining = Math.ceil(
    (sub.trial_end! - Math.floor(Date.now() / 1000)) / 86400
  );

  return {
    subscriptionId: sub.id,
    trialEnd: sub.trial_end,
    daysRemaining,
    hasPaymentMethod: !!sub.default_payment_method,
  };
}
```

### Strategy 3: Offer Discount at Trial End

```typescript
// When trial is about to end without conversion
async function offerTrialEndDiscount(subscriptionId: string) {
  await stripe.subscriptions.update(subscriptionId, {
    discounts: [{
      coupon: 'trial_conversion_20pct', // 20% off first 3 months
    }],
  });
}
```

---

## The trial_end Parameter

Use `trial_end` for precise control over trial expiration (Unix timestamp).

```typescript
// Trial ending at a specific date
const trialEndDate = new Date('2025-03-01T00:00:00Z');

const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_end: Math.floor(trialEndDate.getTime() / 1000),
});
```

### trial_period_days vs trial_end

| Parameter | Type | Precision |
|-----------|------|-----------|
| `trial_period_days` | Integer (days) | Day-level, from creation time |
| `trial_end` | Unix timestamp | Second-level, exact date/time |

```typescript
// 14-day trial from now
await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
});

// Trial until exact timestamp
await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_end: 1735689600, // January 1, 2025 00:00:00 UTC
});
```

---

## Extending Trials

Push the trial end date further into the future.

```typescript
// Extend trial by 7 more days
const subscription = await stripe.subscriptions.retrieve('sub_xxx');
const newTrialEnd = subscription.trial_end! + 7 * 86400;

await stripe.subscriptions.update('sub_xxx', {
  trial_end: newTrialEnd,
});
```

```typescript
// Extend trial to specific date
await stripe.subscriptions.update('sub_xxx', {
  trial_end: Math.floor(new Date('2025-04-01').getTime() / 1000),
});
```

### Add Trial to Active Subscription

```typescript
// Give existing paying customer a trial (e.g., after upgrade)
await stripe.subscriptions.update('sub_xxx', {
  trial_end: Math.floor(Date.now() / 1000) + 30 * 86400, // 30-day trial
  // This generates a proration credit for unused paid time
  proration_behavior: 'create_prorations',
});
```

---

## Ending Trials Early

Force the trial to end immediately and begin billing.

```typescript
// End trial now - starts billing immediately
await stripe.subscriptions.update('sub_xxx', {
  trial_end: 'now',
});
// Generates invoice and attempts payment within ~1 hour
```

---

## trial_will_end Webhook

Fires exactly 3 days (72 hours) before the trial ends. Use it to:
- Send reminder emails
- Prompt for payment method collection
- Display in-app notifications

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'customer.subscription.trial_will_end': {
      const subscription = event.data.object;
      const customer = subscription.customer as string;
      const trialEnd = new Date(subscription.trial_end! * 1000);

      console.log(`Trial ending for ${customer} on ${trialEnd.toISOString()}`);

      if (!subscription.default_payment_method) {
        // No payment method - high churn risk
        await sendUrgentPaymentMethodRequest(customer, trialEnd);
      } else {
        // Payment method on file - confirm upcoming charge
        await sendTrialEndConfirmation(customer, trialEnd);
      }
      break;
    }
  }

  res.json({ received: true });
});
```

**Important:** If the trial is shorter than 3 days, this event fires immediately when the subscription is created.

---

## Combining Trials with Coupons

Apply a discount that begins after the trial ends.

```typescript
// 14-day free trial, then 50% off for 3 months
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  discounts: [{
    coupon: 'half_off_3mo', // duration: 'repeating', duration_in_months: 3
  }],
});
// Day 0-14: Free (trial)
// Day 15 - Month 3: 50% off
// Month 4+: Full price
```

---

## Combining Trials with Billing Cycle Anchors

Create a free period followed by prorated billing, then fixed billing cycles.

```typescript
// Trial ends July 22, billing cycle anchored to 1st of month
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }], // $30/month
  trial_end: Math.floor(new Date('2025-07-22').getTime() / 1000),
  billing_cycle_anchor: Math.floor(new Date('2025-08-01').getTime() / 1000),
});
// July 22-31: Prorated charge (~$9.68 for 10 days of $30/month)
// August 1: Full $30 charge
// September 1: Full $30 charge
// ...
```

---

## Combining Trials with One-Time Charges

Charge a setup fee at the start of the trial.

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  trial_period_days: 14,
  add_invoice_items: [
    {
      price: 'price_setup_fee', // one-time price
      quantity: 1,
    },
  ],
});
// Immediate invoice for setup fee (charged now, during trial)
// Subscription charges begin after trial ends
```

---

## Usage-Based Billing During Trials

During trials, usage does not count toward charges.

```typescript
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: 'price_base' },     // $29/month flat
    { price: 'price_metered' },  // $0.01 per API call
  ],
  trial_period_days: 14,
});

// During trial:
// - Meter events can be sent (for tracking) but won't generate charges
// - After trial ends, usage accrues and bills in the next period
// - If subscription is paused at trial end, meter events are accepted but ignored

// For paused subscriptions, usage starts counting when resumed:
await stripe.subscriptions.resume('sub_xxx');
```

---

## Compliance Requirements

Card network rules require specific trial messaging:

1. **Trial end notification:** Stripe can automatically send emails 7 days before trial end (or immediately if trial < 7 days). Configure in Dashboard under Billing > Subscriptions > Emails.

2. **Statement descriptor:** Stripe appends "* TRIAL OVER" to statement descriptors when the trial ends and first charge occurs (if descriptor > 10 characters).

3. **Cancellation policy:** Must be clearly communicated. Stripe can include cancellation policy URL on receipts and reminder emails. Configure in Dashboard.

```typescript
// Configure trial reminder emails via Dashboard settings, or
// handle manually via trial_will_end webhook (see above)
```

---

## Common Pitfalls

1. **$0 invoice is created at trial start.** This is expected behavior. The invoice has a $0 amount and line items show "Free trial" descriptions. Do not treat this as a billing error.

2. **Trial end timing is exact.** `trial_period_days: 14` means exactly 14 * 24 hours from creation, not "14 calendar days." Use `trial_end` for precise date control.

3. **trial_will_end fires only once.** If you extend the trial after the event fires, it does not fire again. Plan your notification logic accordingly.

4. **No automatic retry for trial-end payments.** The first charge after trial end follows normal payment behavior. If it fails, the subscription moves to `past_due` and standard retry logic applies, but there is no special trial-specific retry.

5. **Cannot add trial to `incomplete` subscriptions.** Trials can only be added to `active` or newly created subscriptions. If a subscription is `incomplete`, you must resolve the payment first.

6. **Paused subscriptions do not auto-resume.** When `missing_payment_method: 'pause'` is set and the trial ends without a payment method, the subscription pauses indefinitely. You must explicitly call `stripe.subscriptions.resume()` after a payment method is attached.

7. **Maximum trial duration is 730 days.** Setting `trial_end` beyond 2 years from the current date or `trial_period_days` greater than 730 will result in an API error.

8. **Combine trial with `cancel_at_period_end` carefully.** If you set `cancel_at_period_end: true` on a trialing subscription, it cancels at the end of the trial period, not after a paid period.
