# Customer Portal

Complete guide to configuring and using Stripe's self-service customer portal for subscription management.

## Table of Contents

- [Overview](#overview)
- [Portal Configuration](#portal-configuration)
- [Creating Portal Sessions](#creating-portal-sessions)
- [Portal Features](#portal-features)
  - [Subscription Updates](#subscription-updates)
  - [Subscription Cancellation](#subscription-cancellation)
  - [Payment Method Management](#payment-method-management)
  - [Invoice History](#invoice-history)
- [Deep Links (Portal Flows)](#deep-links-portal-flows)
- [Branding](#branding)
- [Business Information](#business-information)
- [Multiple Configurations](#multiple-configurations)
- [Webhook Events](#webhook-events)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

The Stripe customer portal is a hosted UI where customers can self-manage their subscriptions, payment methods, and invoices. It reduces support burden and provides a professional billing management experience.

Key features:
- Update subscription plans (upgrade/downgrade)
- Cancel subscriptions
- Update payment methods
- View and download invoices
- Configurable per use case with multiple configurations
- Deep links for targeted flows

---

## Portal Configuration

Create a portal configuration to control available features.

### Via API

```typescript
const configuration = await stripe.billingPortal.configurations.create({
  business_profile: {
    headline: 'Manage your subscription',
    privacy_policy_url: 'https://example.com/privacy',
    terms_of_service_url: 'https://example.com/terms',
  },
  features: {
    subscription_update: {
      enabled: true,
      default_allowed_updates: ['price', 'quantity', 'promotion_code'],
      proration_behavior: 'create_prorations',
      products: [
        {
          product: 'prod_xxx',
          prices: ['price_basic', 'price_pro', 'price_enterprise'],
        },
      ],
    },
    subscription_cancel: {
      enabled: true,
      mode: 'at_period_end', // 'at_period_end' | 'immediately'
      cancellation_reason: {
        enabled: true,
        options: [
          'too_expensive',
          'missing_features',
          'switched_service',
          'unused',
          'customer_service',
          'too_complex',
          'low_quality',
          'other',
        ],
      },
    },
    payment_method_update: {
      enabled: true,
    },
    invoice_history: {
      enabled: true,
    },
    customer_update: {
      enabled: true,
      allowed_updates: ['email', 'address', 'phone', 'tax_id'],
    },
  },
});

// Store configuration.id for creating portal sessions
```

### Update Configuration

```typescript
await stripe.billingPortal.configurations.update('bpc_xxx', {
  features: {
    subscription_cancel: {
      enabled: true,
      mode: 'immediately', // change from at_period_end to immediate
    },
  },
});
```

---

## Creating Portal Sessions

Generate a session URL for a specific customer.

### Basic Session

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account', // where to go when they click "Back"
});

// Redirect customer to portalSession.url
```

### Session with Specific Configuration

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  configuration: 'bpc_xxx', // use specific configuration
  return_url: 'https://example.com/account',
});
```

### Server Endpoint

```typescript
app.post('/api/create-portal-session', async (req, res) => {
  const { customerId } = req.body;

  // Verify the customer belongs to the authenticated user
  const customer = await stripe.customers.retrieve(customerId);
  if (!customer || customer.deleted) {
    return res.status(404).json({ error: 'Customer not found' });
  }

  const portalSession = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${process.env.APP_URL}/account`,
  });

  res.json({ url: portalSession.url });
});
```

### Client-Side Redirect

```typescript
async function redirectToPortal() {
  const response = await fetch('/api/create-portal-session', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ customerId: currentUser.stripeCustomerId }),
  });

  const { url } = await response.json();
  window.location.href = url;
}
```

---

## Portal Features

### Subscription Updates

Allow customers to change plans, quantities, or apply promotion codes.

```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      // What customers can change:
      default_allowed_updates: [
        'price',           // switch between plans
        'quantity',        // change seat count
        'promotion_code',  // apply coupon codes
      ],
      // Proration behavior when switching plans:
      proration_behavior: 'create_prorations', // or 'none', 'always_invoice'
      // Available products and their prices:
      products: [
        {
          product: 'prod_basic',
          prices: ['price_basic_monthly', 'price_basic_annual'],
        },
        {
          product: 'prod_pro',
          prices: ['price_pro_monthly', 'price_pro_annual'],
        },
        {
          product: 'prod_enterprise',
          prices: ['price_enterprise_monthly', 'price_enterprise_annual'],
        },
      ],
    },
  },
  // ... other features
});
```

### Subscription Cancellation

```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    subscription_cancel: {
      enabled: true,
      mode: 'at_period_end', // safer: customer retains access until period end
      // Collect cancellation reasons:
      cancellation_reason: {
        enabled: true,
        options: [
          'too_expensive',
          'missing_features',
          'switched_service',
          'unused',
          'customer_service',
          'too_complex',
          'low_quality',
          'other',
        ],
      },
    },
  },
});
```

### Payment Method Management

```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    payment_method_update: {
      enabled: true,
      // Customers can add new payment methods
      // New methods become default for future invoices
    },
  },
});
```

### Invoice History

```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    invoice_history: {
      enabled: true,
      // Customers can view past invoices and download PDFs
    },
  },
});
```

---

## Deep Links (Portal Flows)

Deep links guide customers directly to specific portal actions, bypassing the full portal navigation.

### Payment Method Update Flow

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
  flow_data: {
    type: 'payment_method_update',
    after_completion: {
      type: 'redirect',
      redirect: {
        return_url: 'https://example.com/payment-updated',
      },
    },
  },
});
```

### Subscription Cancel Flow

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
  flow_data: {
    type: 'subscription_cancel',
    subscription_cancel: {
      subscription: 'sub_xxx',
    },
    after_completion: {
      type: 'redirect',
      redirect: {
        return_url: 'https://example.com/subscription-canceled',
      },
    },
  },
});
```

### Subscription Update Flow

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
  flow_data: {
    type: 'subscription_update',
    subscription_update: {
      subscription: 'sub_xxx',
    },
    after_completion: {
      type: 'redirect',
      redirect: {
        return_url: 'https://example.com/plan-updated',
      },
    },
  },
});
```

### Subscription Update Confirm Flow

Pre-configure the update and let the portal handle confirmation:

```typescript
const portalSession = await stripe.billingPortal.sessions.create({
  customer: 'cus_xxx',
  return_url: 'https://example.com/account',
  flow_data: {
    type: 'subscription_update_confirm',
    subscription_update_confirm: {
      subscription: 'sub_xxx',
      items: [
        {
          id: 'si_xxx', // subscription item ID
          price: 'price_new_xxx', // new price
          quantity: 1,
        },
      ],
      discounts: [
        { coupon: 'upgrade_discount' }, // optional discount
      ],
    },
    after_completion: {
      type: 'redirect',
      redirect: {
        return_url: 'https://example.com/upgrade-confirmed',
      },
    },
  },
});
```

### After-Completion Options

| Type | Behavior |
|------|----------|
| `redirect` | Redirect to custom URL after action completes |
| `portal_homepage` | Return to portal main page |
| `hosted_confirmation` | Show Stripe-hosted confirmation page |

---

## Branding

Configure portal appearance in the Stripe Dashboard under Settings > Branding.

Key branding elements:
- **Logo** - Displayed at the top of the portal
- **Icon** - Favicon for the portal page
- **Brand color** - Primary accent color
- **Accent color** - Secondary color for buttons and links

```typescript
// Branding is configured at the account level, not per portal configuration
// Use the Dashboard: Settings > Branding > Customer Portal

// Business profile is set per configuration:
const config = await stripe.billingPortal.configurations.create({
  business_profile: {
    headline: 'Acme Corp - Manage Your Account',
    privacy_policy_url: 'https://acme.com/privacy',
    terms_of_service_url: 'https://acme.com/terms',
  },
  // ... features
});
```

---

## Business Information

Display your business details on the portal.

```typescript
const config = await stripe.billingPortal.configurations.create({
  business_profile: {
    headline: 'Manage your Acme subscription',
    privacy_policy_url: 'https://acme.com/privacy',
    terms_of_service_url: 'https://acme.com/terms',
  },
  // ... features
});
```

Business name, address, and support contact are pulled from your Stripe account settings.

---

## Multiple Configurations

Use different configurations for different customer segments.

```typescript
// Configuration for individual customers
const individualConfig = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      products: [{
        product: 'prod_individual',
        prices: ['price_starter', 'price_pro'],
      }],
    },
    subscription_cancel: { enabled: true, mode: 'at_period_end' },
    payment_method_update: { enabled: true },
    invoice_history: { enabled: true },
  },
  business_profile: {
    headline: 'Manage your personal plan',
  },
});

// Configuration for team/enterprise customers
const teamConfig = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      default_allowed_updates: ['quantity'], // only allow seat changes
      products: [{
        product: 'prod_team',
        prices: ['price_team_monthly', 'price_team_annual'],
      }],
    },
    subscription_cancel: { enabled: false }, // teams must contact support
    payment_method_update: { enabled: true },
    invoice_history: { enabled: true },
  },
  business_profile: {
    headline: 'Manage your team plan',
  },
});

// Use the right configuration based on customer type
async function createPortalSession(customerId: string) {
  const customer = await stripe.customers.retrieve(customerId);
  const isTeam = customer.metadata.plan_type === 'team';

  return stripe.billingPortal.sessions.create({
    customer: customerId,
    configuration: isTeam ? teamConfig.id : individualConfig.id,
    return_url: 'https://example.com/account',
  });
}
```

---

## Webhook Events

Portal actions trigger standard subscription and payment method webhooks:

| Portal Action | Webhook Events |
|---------------|----------------|
| Update subscription | `customer.subscription.updated` |
| Cancel subscription | `customer.subscription.updated` (cancel_at_period_end) or `customer.subscription.deleted` |
| Update payment method | `payment_method.attached`, `customer.updated` |
| Apply promotion code | `customer.discount.created` or `customer.subscription.updated` |

### Portal-Specific Event

```typescript
// billing_portal.session.created - fires when a portal session is created
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'billing_portal.session.created') {
    const session = event.data.object;
    console.log(`Portal session created for customer: ${session.customer}`);
    console.log(`Configuration: ${session.configuration}`);
    console.log(`Portal URL: ${session.url}`);
  }

  res.json({ received: true });
});
```

---

## Common Pitfalls

1. **Portal sessions expire.** Portal session URLs are short-lived. Generate a new session each time the customer clicks "Manage Subscription." Do not cache or store portal URLs.

2. **Products and prices must be listed explicitly.** The portal only shows products/prices you explicitly list in the configuration. If you add a new plan, update the configuration to include it.

3. **Default configuration applies when none specified.** If you have a default configuration and create a session without specifying one, the default is used. You can only have one default configuration. Set `is_default_configuration: true` on the desired configuration.

4. **Cancellation reasons are optional.** Even if you enable cancellation reasons, customers can skip providing one. Do not rely on always having a reason.

5. **Portal does not support multi-subscription management.** If a customer has multiple active subscriptions, the portal shows all of them, but flow-based deep links target specific subscriptions.

6. **return_url vs flow redirect URL.** The top-level `return_url` is the "Back to [site]" link available anytime. The flow's `after_completion.redirect.return_url` is only used after the specific action completes. Use both for the best experience.

7. **Promotion codes must be active.** If you enable promotion code entry in subscription updates, ensure your promotion codes are set to `active: true` and have valid restrictions.

8. **Customer must exist with email.** Portal sessions require a valid customer ID. The customer should have an email address set for the best portal experience (email is shown in the portal header).

9. **Test in test mode first.** Create test portal configurations and sessions using test mode API keys. Portal behavior in test mode matches production exactly.
