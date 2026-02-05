---
title: Handle trial_will_end Webhook for Pre-Trial-End Actions
impact: MEDIUM
impactDescription: Without handling this event, customers are not reminded about upcoming charges, leading to surprise bills and higher churn
tags: trial, webhook, notification, conversion
---

## Handle trial_will_end Webhook for Pre-Trial-End Actions

Listen for `customer.subscription.trial_will_end` (fires 3 days before trial ends) to send reminders, prompt for payment method collection, and improve trial conversion rates.

**Incorrect (no trial end handling):**
```typescript
// Only handling post-trial events - customer is surprised by charge
app.post('/webhooks', async (req, res) => {
  switch (event.type) {
    case 'invoice.paid':
      // Customer's first awareness is seeing the charge
      break;
  }
});
```

**Correct (proactive trial end handling):**
```typescript
app.post('/webhooks', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body, req.headers['stripe-signature']!, webhookSecret
  );

  if (event.type === 'customer.subscription.trial_will_end') {
    const subscription = event.data.object;

    if (!subscription.default_payment_method) {
      // No payment method - send urgent reminder with portal link
      const portal = await stripe.billingPortal.sessions.create({
        customer: subscription.customer as string,
        return_url: 'https://example.com/account',
        flow_data: { type: 'payment_method_update' },
      });
      await sendTrialEndingEmail(subscription.customer, portal.url);
    } else {
      // Payment method on file - confirm upcoming charge
      await sendTrialEndConfirmation(subscription.customer);
    }
  }
  res.json({ received: true });
});
```

Reference: [Trial end reminders](https://docs.stripe.com/billing/subscriptions/trials#remind-customers)
