# Dunning & Revenue Recovery

Complete guide to Smart Retries, failed payment handling, retry schedules, and revenue recovery automation.

## Table of Contents

- [Overview](#overview)
- [Smart Retries](#smart-retries)
- [Custom Retry Schedule](#custom-retry-schedule)
- [Failed Payment Emails](#failed-payment-emails)
- [invoice.payment_failed Webhook](#invoicepayment_failed-webhook)
- [Payment Recovery Automation](#payment-recovery-automation)
- [Subscription Status After Failed Retries](#subscription-status-after-failed-retries)
- [3D Secure / Authentication Failures](#3d-secure--authentication-failures)
- [Customer Communication Strategies](#customer-communication-strategies)
- [Revenue Recovery Dashboard](#revenue-recovery-dashboard)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Dunning is the process of recovering failed recurring payments. Stripe provides both automated and manual tools:

- **Smart Retries** - ML-powered retry timing optimization
- **Failed payment emails** - Automatic customer notification with payment update link
- **Retry schedules** - Configurable retry attempts and timing
- **Webhooks** - Real-time failure notifications for custom handling

When all recovery attempts fail, subscriptions transition to one of three configurable states: `canceled`, `unpaid`, or `past_due`.

---

## Smart Retries

Stripe's Smart Retries use machine learning to determine the optimal time to retry failed payments.

### How It Works

The ML model considers:
- Historical payment patterns for the payment method
- Time of day and day of week success rates
- Number of devices that have presented the payment method recently
- Country-specific patterns (e.g., debit cards in certain countries succeed more at 12:01 AM local time)
- Bank-specific success patterns

### Configuration

Configure in the Stripe Dashboard: **Billing > Revenue recovery > Retries**

Recommended default: **8 retries within 2 weeks**

Available retry windows:
- 1 week
- 2 weeks
- 3 weeks
- 1 month
- 2 months

```typescript
// Smart Retries are configured in the Dashboard, not via API
// However, you can check retry status on invoices:

const invoice = await stripe.invoices.retrieve('in_xxx');

console.log(`Attempt count: ${invoice.attempt_count}`);
console.log(`Next attempt: ${invoice.next_payment_attempt
  ? new Date(invoice.next_payment_attempt * 1000).toISOString()
  : 'No more attempts'
}`);
```

### Payment Method Priority

When retrying, Stripe uses this priority order:
1. Subscription's `default_payment_method`
2. Subscription's `default_source` (legacy)
3. Customer's `invoice_settings.default_payment_method`
4. Customer's `default_source` (legacy)

```typescript
// Ensure the best payment method is set
await stripe.subscriptions.update('sub_xxx', {
  default_payment_method: 'pm_new_xxx', // set to customer's newest card
});
```

---

## Custom Retry Schedule

If you prefer manual control over retry timing instead of Smart Retries.

### Dashboard Configuration

In **Billing > Revenue recovery > Retries**, switch from "Smart Retries" to "Custom schedule":

- Retry 1: After 3 days
- Retry 2: After 5 days
- Retry 3: After 7 days
- Final: Cancel subscription

### Programmatic Retry

Force a retry on a specific invoice:

```typescript
// Manually retry payment on an open invoice
try {
  const invoice = await stripe.invoices.pay('in_xxx');
  console.log(`Payment succeeded: ${invoice.status}`); // 'paid'
} catch (error) {
  if (error.type === 'StripeCardError') {
    console.log(`Payment failed: ${error.message}`);
    // Card declined, insufficient funds, etc.
  }
}
```

### Retry with Different Payment Method

```typescript
// Update payment method and retry
await stripe.invoices.pay('in_xxx', {
  payment_method: 'pm_new_xxx',
});
```

### Retry with Different Source

```typescript
// Retry with a specific source
await stripe.invoices.pay('in_xxx', {
  source: 'src_xxx',
});
```

---

## Failed Payment Emails

Stripe can automatically email customers when payments fail with a link to update their payment method.

### Enable in Dashboard

**Billing > Revenue recovery > Customer emails**

Available email triggers:
- **Failed payment notification** - Sent after each failed attempt
- **Expiring card notification** - Sent before a saved card expires
- **Upcoming renewal reminder** - Sent before the next billing cycle

### Custom Payment Update Page

```typescript
// Instead of Stripe's default email link, use a custom page:
// Dashboard > Revenue recovery > Customer emails > "Use custom link"
// Set to: https://example.com/update-payment

// Your custom page creates a portal session for payment method update:
app.get('/update-payment', async (req, res) => {
  const { customer_id } = req.query;

  const portalSession = await stripe.billingPortal.sessions.create({
    customer: customer_id as string,
    return_url: 'https://example.com/account',
    flow_data: {
      type: 'payment_method_update',
    },
  });

  res.redirect(portalSession.url);
});
```

---

## invoice.payment_failed Webhook

The primary webhook for handling payment failures programmatically.

### Basic Handler

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'invoice.payment_failed') {
    const invoice = event.data.object;

    const failureInfo = {
      invoiceId: invoice.id,
      customerId: invoice.customer as string,
      subscriptionId: invoice.subscription as string,
      amountDue: invoice.amount_due,
      attemptCount: invoice.attempt_count,
      nextPaymentAttempt: invoice.next_payment_attempt,
      // Payment failure details from the PaymentIntent
      lastPaymentError: invoice.last_finalization_error,
    };

    console.log('Payment failed:', failureInfo);

    if (invoice.attempt_count === 1) {
      // First failure - gentle reminder
      await sendPaymentFailedEmail(failureInfo, 'first_attempt');
    } else if (invoice.attempt_count >= 3) {
      // Multiple failures - escalate
      await sendPaymentFailedEmail(failureInfo, 'urgent');
      await createSupportTicket(failureInfo);
    }

    // If this is the last attempt (no more retries scheduled)
    if (!invoice.next_payment_attempt) {
      await handleFinalFailure(failureInfo);
    }
  }

  res.json({ received: true });
});
```

### Detailed Failure Analysis

```typescript
async function analyzePaymentFailure(invoiceId: string) {
  const invoice = await stripe.invoices.retrieve(invoiceId, {
    expand: ['payment_intent', 'charge'],
  });

  const paymentIntent = invoice.payment_intent as Stripe.PaymentIntent;

  if (paymentIntent) {
    const error = paymentIntent.last_payment_error;

    if (error) {
      switch (error.code) {
        case 'card_declined':
          // Generic decline - may succeed on retry
          return { action: 'retry', reason: 'Card declined by bank' };

        case 'insufficient_funds':
          // Wait and retry later
          return { action: 'retry_later', reason: 'Insufficient funds' };

        case 'expired_card':
          // Need new payment method
          return { action: 'update_payment', reason: 'Card expired' };

        case 'incorrect_cvc':
        case 'incorrect_number':
          // Need new payment method
          return { action: 'update_payment', reason: 'Invalid card details' };

        case 'authentication_required':
          // Customer needs to authenticate (3DS)
          return { action: 'authenticate', reason: '3D Secure required' };

        default:
          return { action: 'investigate', reason: error.message };
      }
    }
  }

  return { action: 'unknown', reason: 'No payment error details available' };
}
```

---

## Payment Recovery Automation

Build an automated recovery pipeline.

### Recovery Workflow

```typescript
interface RecoveryState {
  customerId: string;
  subscriptionId: string;
  invoiceId: string;
  attemptCount: number;
  firstFailedAt: Date;
  lastAttemptAt: Date;
  status: 'active' | 'escalated' | 'resolved' | 'churned';
}

async function handlePaymentFailure(invoice: Stripe.Invoice) {
  const customerId = invoice.customer as string;
  const subscriptionId = invoice.subscription as string;

  // Day 0: First failure
  if (invoice.attempt_count === 1) {
    // Send in-app notification
    await createInAppNotification(customerId, {
      type: 'payment_failed',
      message: 'Your payment failed. Please update your payment method.',
      action_url: await getPortalUrl(customerId, 'payment_method_update'),
    });

    // Send email
    await sendEmail(customerId, 'payment-failed-gentle', {
      amount: formatCurrency(invoice.amount_due, invoice.currency),
      updateUrl: await getPortalUrl(customerId, 'payment_method_update'),
    });
  }

  // Day 3: Second failure
  if (invoice.attempt_count === 2) {
    // More urgent email
    await sendEmail(customerId, 'payment-failed-urgent', {
      amount: formatCurrency(invoice.amount_due, invoice.currency),
      daysUntilCancellation: getDaysUntilCancellation(invoice),
    });

    // Show banner in app
    await setCustomerFlag(customerId, 'show_payment_banner', true);
  }

  // Day 7: Third+ failure
  if (invoice.attempt_count >= 3) {
    // Restrict features (soft lock)
    await restrictFeatures(customerId, subscriptionId);

    // Final warning email
    await sendEmail(customerId, 'payment-failed-final-warning', {
      cancellationDate: getCancellationDate(invoice),
    });
  }

  // Final failure (no more retries)
  if (!invoice.next_payment_attempt) {
    await handleChurn(customerId, subscriptionId, invoice.id);
  }
}

async function getPortalUrl(
  customerId: string,
  flowType: 'payment_method_update' | 'subscription_cancel'
): Promise<string> {
  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${process.env.APP_URL}/account`,
    flow_data: { type: flowType },
  });
  return session.url;
}

function formatCurrency(amount: number, currency: string): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency,
  }).format(amount / 100);
}
```

### Win-Back After Churn

```typescript
async function handleChurn(
  customerId: string,
  subscriptionId: string,
  invoiceId: string,
) {
  // Log churn event
  await logChurnEvent(customerId, subscriptionId, invoiceId);

  // Remove feature access
  await revokeAccess(customerId);

  // Schedule win-back email (7 days after churn)
  await scheduleEmail(customerId, 'win-back', {
    delay: 7 * 86400,
    offerCoupon: 'comeback_20pct', // 20% discount to return
    resubscribeUrl: `${process.env.APP_URL}/resubscribe?customer=${customerId}`,
  });
}
```

---

## Subscription Status After Failed Retries

Configure what happens when all retry attempts are exhausted.

### Dashboard Configuration

**Billing > Revenue recovery > Retries > "If all retries fail"**

Options:

| Setting | Status | Invoices | Recovery |
|---------|--------|----------|----------|
| **Cancel subscription** | `canceled` | Open invoices voided | Must create new subscription |
| **Mark subscription as unpaid** | `unpaid` | Invoices remain open | Pay latest invoice to reactivate |
| **Leave subscription as past due** | `past_due` | Invoices remain open, retries stop | Manual intervention needed |

### Handling Each Status

```typescript
// For 'unpaid' subscriptions: pay the latest invoice to reactivate
async function reactivateUnpaid(subscriptionId: string, paymentMethodId: string) {
  const subscription = await stripe.subscriptions.retrieve(subscriptionId, {
    expand: ['latest_invoice'],
  });

  if (subscription.status !== 'unpaid') {
    throw new Error('Subscription is not in unpaid status');
  }

  const latestInvoice = subscription.latest_invoice as Stripe.Invoice;

  // Pay the outstanding invoice with new payment method
  await stripe.invoices.pay(latestInvoice.id, {
    payment_method: paymentMethodId,
  });

  // Subscription automatically returns to 'active'
}

// For 'canceled' subscriptions: create a new subscription
async function resubscribe(customerId: string, priceId: string) {
  return stripe.subscriptions.create({
    customer: customerId,
    items: [{ price: priceId }],
    payment_behavior: 'default_incomplete',
    expand: ['latest_invoice.payment_intent'],
  });
}
```

---

## 3D Secure / Authentication Failures

When SCA (Strong Customer Authentication) is required but customer is not present.

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'invoice.payment_action_required') {
    const invoice = event.data.object;

    // Customer must authenticate - send them to the hosted invoice page
    await sendEmail(invoice.customer as string, 'authentication-required', {
      hostedInvoiceUrl: invoice.hosted_invoice_url,
      amount: formatCurrency(invoice.amount_due, invoice.currency),
    });
  }

  res.json({ received: true });
});
```

### Client-Side Authentication Recovery

```typescript
// When customer clicks the email link or visits your app:
async function handleAuthenticationRequired(subscriptionId: string) {
  const subscription = await stripe.subscriptions.retrieve(subscriptionId, {
    expand: ['latest_invoice.payment_intent'],
  });

  const invoice = subscription.latest_invoice as Stripe.Invoice;
  const paymentIntent = invoice.payment_intent as Stripe.PaymentIntent;

  if (paymentIntent.status === 'requires_action') {
    // Return client_secret to frontend for 3DS authentication
    return {
      requiresAction: true,
      clientSecret: paymentIntent.client_secret,
    };
  }

  return { requiresAction: false };
}

// Frontend: Complete 3DS authentication
// const { error } = await stripe.confirmCardPayment(clientSecret);
```

---

## Customer Communication Strategies

### Email Sequence

| Day | Attempt | Email Type | Tone |
|-----|---------|-----------|------|
| 0 | 1st failure | Gentle notification | "Your payment didn't go through" |
| 3 | 2nd failure | Urgent reminder | "Action needed: update payment method" |
| 7 | 3rd failure | Warning | "Your account is at risk of cancellation" |
| 10 | 4th+ failure | Final notice | "Last chance to keep your account" |
| 14 | All retries exhausted | Churn notification | "Your account has been downgraded" |
| 21 | Win-back | Re-engagement | "We miss you! Here's 20% off to come back" |

### In-App Notifications

```typescript
// Gradually escalate in-app messaging
async function getPaymentBanner(customerId: string): Promise<Banner | null> {
  const subscriptions = await stripe.subscriptions.list({
    customer: customerId,
    status: 'past_due',
    limit: 1,
  });

  if (subscriptions.data.length === 0) return null;

  const sub = subscriptions.data[0];
  const invoice = await stripe.invoices.retrieve(
    sub.latest_invoice as string
  );

  const daysSinceFailure = Math.floor(
    (Date.now() / 1000 - invoice.created) / 86400
  );

  if (daysSinceFailure < 3) {
    return {
      type: 'warning',
      message: 'Payment failed. Please update your payment method.',
      dismissible: true,
    };
  } else if (daysSinceFailure < 7) {
    return {
      type: 'error',
      message: 'Your subscription is at risk. Update payment method to avoid service interruption.',
      dismissible: false,
    };
  } else {
    return {
      type: 'critical',
      message: 'Your account will be canceled soon. Update payment immediately.',
      dismissible: false,
      blocking: true, // block access to features
    };
  }
}
```

---

## Revenue Recovery Dashboard

### Track Recovery Metrics

```typescript
// Get recovery statistics for a time period
async function getRecoveryMetrics(startDate: number, endDate: number) {
  // Invoices that failed but were eventually paid
  const recovered = await stripe.invoices.list({
    created: { gte: startDate, lte: endDate },
    status: 'paid',
    limit: 100,
  });

  const recoveredInvoices = recovered.data.filter(
    (inv) => inv.attempt_count > 1
  );

  // Invoices that are still unpaid/voided
  const failed = await stripe.invoices.list({
    created: { gte: startDate, lte: endDate },
    status: 'void',
    limit: 100,
  });

  return {
    totalRecovered: recoveredInvoices.reduce((sum, inv) => sum + inv.amount_paid, 0),
    recoveredCount: recoveredInvoices.length,
    failedCount: failed.data.length,
    recoveryRate: recoveredInvoices.length /
      (recoveredInvoices.length + failed.data.length),
  };
}
```

---

## Common Pitfalls

1. **Smart Retries timing is not predictable.** The ML model decides when to retry. You cannot control the exact retry time. If you need precise timing, use custom retry schedules instead.

2. **`invoice.payment_failed` fires on every attempt.** Each retry that fails triggers this webhook. Check `attempt_count` to differentiate first failure from subsequent retries.

3. **`next_payment_attempt` is null on final failure.** When all retries are exhausted, `next_payment_attempt` is `null`. Use this to detect when recovery has failed.

4. **Updating payment method does not trigger retry.** When a customer updates their payment method, Stripe does not automatically retry the failed invoice. You must either wait for the next scheduled retry or manually call `stripe.invoices.pay()`.

5. **`past_due` subscriptions still generate invoices.** A subscription in `past_due` status continues to create invoices each billing cycle. This can lead to multiple unpaid invoices stacking up.

6. **Failed payment emails require customer email.** If the customer object does not have an `email` field set, Stripe cannot send automated dunning emails.

7. **Auto-advance on open invoices.** When a subscription is canceled due to failed payments, open and draft invoices have `auto_advance` set to `false`, pausing automatic collection. If you want to still collect, set `auto_advance: true` manually.

8. **Test dunning with test clocks.** Use Stripe Test Clocks to simulate time progression and test your full dunning flow without waiting days/weeks for retries.
