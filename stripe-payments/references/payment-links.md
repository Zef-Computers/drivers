# Stripe Payment Links

> Complete reference for Payment Links: creating via API and Dashboard, customization, quantities, shipping, tax, after-completion behavior, and integration patterns.

---

## Table of Contents

1. [Overview](#overview)
2. [Creating via Dashboard](#creating-via-dashboard)
3. [Creating via API](#creating-via-api)
4. [Customization Options](#customization-options)
5. [Quantities and Adjustable Items](#quantities-and-adjustable-items)
6. [Shipping Configuration](#shipping-configuration)
7. [Tax Configuration](#tax-configuration)
8. [Discounts and Promotion Codes](#discounts-and-promotion-codes)
9. [After Completion Behavior](#after-completion-behavior)
10. [Sharing and Distribution](#sharing-and-distribution)
11. [Managing Payment Links](#managing-payment-links)
12. [Webhooks for Payment Links](#webhooks-for-payment-links)
13. [Limitations](#limitations)
14. [When to Use Payment Links vs Other Approaches](#when-to-use-payment-links-vs-other-approaches)
15. [Common Pitfalls](#common-pitfalls)

---

## Overview

Payment Links are shareable URLs that open a Stripe-hosted payment page. They require zero or minimal development effort (complexity: 1/5) and can be created entirely from the Dashboard.

| Feature | Details |
|---------|---------|
| Complexity | 1/5 |
| Payment methods | 40+ (dynamic) |
| Localization | 30+ languages |
| Subscriptions | Supported |
| One-time payments | Supported |
| Tax | Stripe Tax integration |
| Promotion codes | Supported |
| Shipping | Configurable rates |
| Receipts | Automatic email |
| QR codes | Auto-generated |
| Embeddable | Buy buttons available |

---

## Creating via Dashboard

1. Navigate to **Stripe Dashboard > Payment Links**
2. Click **New** or **Create payment link**
3. Add products/prices (or create inline)
4. Configure:
   - Quantities (fixed or adjustable)
   - Shipping options
   - Tax settings
   - Promotion codes
   - Custom fields
   - After-completion redirect
5. Click **Create link**
6. Copy the URL or generate a QR code

---

## Creating via API

### Basic Payment Link

```typescript
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Using an existing Price object
const paymentLink = await stripe.paymentLinks.create({
  line_items: [
    {
      price: 'price_xxx',
      quantity: 1,
    },
  ],
});

console.log(paymentLink.url);
// https://buy.stripe.com/xxx
```

### Payment Link with All Options

```typescript
const paymentLink = await stripe.paymentLinks.create({
  // Line items (required)
  line_items: [
    {
      price: 'price_xxx',
      quantity: 1,
      adjustable_quantity: {
        enabled: true,
        minimum: 1,
        maximum: 10,
      },
    },
  ],

  // After completion behavior
  after_completion: {
    type: 'redirect',
    redirect: {
      url: 'https://example.com/thank-you',
    },
  },

  // Promotion codes
  allow_promotion_codes: true,

  // Tax
  automatic_tax: { enabled: true },

  // Billing address
  billing_address_collection: 'required', // 'auto' or 'required'

  // Custom fields
  custom_fields: [
    {
      key: 'company_name',
      label: { type: 'custom', custom: 'Company name' },
      type: 'text',
      optional: true,
    },
  ],

  // Custom text
  custom_text: {
    submit: { message: 'Your order will ship within 2-3 business days.' },
    after_submit: { message: 'Thank you for your purchase!' },
  },

  // Customer creation
  customer_creation: 'always', // 'always' or 'if_required'

  // Metadata
  metadata: {
    campaign: 'summer_sale',
    source: 'email_newsletter',
  },

  // Phone number collection
  phone_number_collection: { enabled: true },

  // Shipping address collection
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB', 'DE', 'FR'],
  },

  // Shipping options
  shipping_options: [
    { shipping_rate: 'shr_standard_xxx' },
    { shipping_rate: 'shr_express_xxx' },
  ],

  // Payment intent data
  payment_intent_data: {
    metadata: {
      order_source: 'payment_link',
    },
    statement_descriptor: 'MYSTORE',
  },

  // Subscription data (for recurring prices)
  // subscription_data: {
  //   trial_period_days: 7,
  // },

  // Consent collection
  consent_collection: {
    terms_of_service: 'required',
  },

  // Invoice creation (for one-time payments)
  invoice_creation: {
    enabled: true,
    invoice_data: {
      description: 'Order from Payment Link',
      footer: 'Thank you for your business',
    },
  },
});

console.log(paymentLink.url);
```

### Using Inline Price Data

Note: Payment Links require pre-created Price objects. You cannot use inline `price_data` like with Checkout Sessions. Create a Price first:

```typescript
// Step 1: Create or retrieve a Price
const price = await stripe.prices.create({
  unit_amount: 2499,
  currency: 'usd',
  product_data: {
    name: 'Premium Widget',
  },
});

// Step 2: Create the Payment Link
const paymentLink = await stripe.paymentLinks.create({
  line_items: [
    {
      price: price.id,
      quantity: 1,
    },
  ],
});
```

---

## Customization Options

### Available Customizations

| Option | Capability |
|--------|-----------|
| Fonts | 20 preset fonts |
| Border radius | 3 predefined options |
| Logo | Custom logo upload |
| Background | Custom background color/image |
| Button color | Custom primary button color |
| Custom text | Submit button and after-submit messages |
| Custom fields | Text and dropdown fields |
| Branding | Via Stripe Dashboard branding settings |

### Custom Text Messages

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  custom_text: {
    // Message above the submit button
    submit: {
      message: 'By purchasing, you agree to our Terms of Service.',
    },
    // Message shown after successful submission
    after_submit: {
      message: 'Check your email for order confirmation within 5 minutes.',
    },
    // Message near shipping address
    shipping_address: {
      message: 'Please ensure your shipping address is correct.',
    },
    // Message near terms of service
    terms_of_service_acceptance: {
      message: 'I agree to the [Terms of Service](https://example.com/tos)',
    },
  },
});
```

### Branding Configuration

Branding is configured in the Stripe Dashboard under **Settings > Branding**:

- **Icon**: Displayed in the checkout header
- **Logo**: Shown on the payment page
- **Brand color**: Used for buttons and accents
- **Accent color**: Used for links and highlights

---

## Quantities and Adjustable Items

### Fixed Quantity

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [
    {
      price: 'price_xxx',
      quantity: 3, // Customer must buy exactly 3
    },
  ],
});
```

### Adjustable Quantity

```typescript
const paymentLink = await stripe.paymentLinks.create({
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
});
```

### Multiple Items

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [
    {
      price: 'price_widget_xxx',
      quantity: 1,
      adjustable_quantity: { enabled: true, minimum: 1, maximum: 10 },
    },
    {
      price: 'price_gadget_xxx',
      quantity: 1,
      adjustable_quantity: { enabled: true, minimum: 0, maximum: 5 },
    },
  ],
});
```

---

## Shipping Configuration

### With Shipping Rates

```typescript
// Create shipping rates first
const standardShipping = await stripe.shippingRates.create({
  display_name: 'Standard Shipping',
  type: 'fixed_amount',
  fixed_amount: { amount: 500, currency: 'usd' },
  delivery_estimate: {
    minimum: { unit: 'business_day', value: 5 },
    maximum: { unit: 'business_day', value: 7 },
  },
});

const expressShipping = await stripe.shippingRates.create({
  display_name: 'Express Shipping',
  type: 'fixed_amount',
  fixed_amount: { amount: 1500, currency: 'usd' },
  delivery_estimate: {
    minimum: { unit: 'business_day', value: 1 },
    maximum: { unit: 'business_day', value: 3 },
  },
});

// Create Payment Link with shipping
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  shipping_address_collection: {
    allowed_countries: ['US', 'CA', 'GB'],
  },
  shipping_options: [
    { shipping_rate: standardShipping.id },
    { shipping_rate: expressShipping.id },
  ],
});
```

### Free Shipping

```typescript
const freeShipping = await stripe.shippingRates.create({
  display_name: 'Free Shipping',
  type: 'fixed_amount',
  fixed_amount: { amount: 0, currency: 'usd' },
  delivery_estimate: {
    minimum: { unit: 'business_day', value: 5 },
    maximum: { unit: 'business_day', value: 10 },
  },
});
```

---

## Tax Configuration

### Automatic Tax

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  automatic_tax: { enabled: true },
  // Tax requires either billing or shipping address
  shipping_address_collection: {
    allowed_countries: ['US', 'CA'],
  },
});
```

### Tax ID Collection

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  tax_id_collection: { enabled: true },
});
```

---

## Discounts and Promotion Codes

### Allow Customer-Entered Codes

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  allow_promotion_codes: true,
});
```

### Creating Promotion Codes

```typescript
// Create a coupon
const coupon = await stripe.coupons.create({
  percent_off: 15,
  duration: 'once',
});

// Create a promotion code for the coupon
const promoCode = await stripe.promotionCodes.create({
  coupon: coupon.id,
  code: 'SAVE15',
  max_redemptions: 100,
  expires_at: Math.floor(new Date('2026-12-31').getTime() / 1000),
});
```

---

## After Completion Behavior

### Redirect to Custom URL

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  after_completion: {
    type: 'redirect',
    redirect: {
      url: 'https://example.com/thank-you',
    },
  },
});
```

### Hosted Confirmation Page

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  after_completion: {
    type: 'hosted_confirmation',
    hosted_confirmation: {
      custom_message: 'Thank you for your purchase! You will receive an email confirmation shortly.',
    },
  },
});
```

---

## Sharing and Distribution

### Direct URL Sharing

```typescript
const paymentLink = await stripe.paymentLinks.create({
  line_items: [{ price: 'price_xxx', quantity: 1 }],
});

// Share the URL via email, SMS, social media
const shareUrl = paymentLink.url;
// https://buy.stripe.com/xxx
```

### URL with Prefilled Email

```typescript
// Append prefilled_email parameter
const urlWithEmail = `${paymentLink.url}?prefilled_email=jenny@example.com`;
```

### URL with UTM Tracking

```typescript
const trackedUrl = `${paymentLink.url}?utm_source=email&utm_medium=newsletter&utm_campaign=summer_sale`;
```

### QR Code Generation

QR codes are automatically generated in the Stripe Dashboard for each Payment Link. You can also generate them programmatically using the link URL as input to any QR code library.

### Embed as Buy Button

```html
<!-- Buy button generated from Dashboard -->
<a href="https://buy.stripe.com/xxx" target="_blank" rel="noopener noreferrer">
  <img
    src="https://buy.stripe.com/xxx/button"
    alt="Buy now"
    style="height: 44px;"
  />
</a>

<!-- Or create a custom button -->
<a
  href="https://buy.stripe.com/xxx"
  style="
    display: inline-block;
    background: #635BFF;
    color: white;
    padding: 12px 24px;
    border-radius: 6px;
    text-decoration: none;
    font-weight: 600;
  "
>
  Buy Now - $24.99
</a>
```

---

## Managing Payment Links

### List Payment Links

```typescript
const paymentLinks = await stripe.paymentLinks.list({
  limit: 10,
  active: true,
});

for (const link of paymentLinks.data) {
  console.log(`${link.url} - Active: ${link.active}`);
}
```

### Retrieve a Payment Link

```typescript
const paymentLink = await stripe.paymentLinks.retrieve('plink_xxx');
console.log(paymentLink.url);
console.log(paymentLink.active);
```

### Update a Payment Link

```typescript
const updated = await stripe.paymentLinks.update('plink_xxx', {
  active: false, // Deactivate the link
  // OR update other properties:
  // metadata: { campaign: 'fall_sale' },
  // after_completion: { type: 'hosted_confirmation' },
});
```

### Deactivate a Payment Link

```typescript
await stripe.paymentLinks.update('plink_xxx', {
  active: false,
});
// The URL will show a message that the link is no longer active
```

### Retrieve Line Items

```typescript
const lineItems = await stripe.paymentLinks.listLineItems('plink_xxx');
for (const item of lineItems.data) {
  console.log(`${item.description} - ${item.quantity}x`);
}
```

---

## Webhooks for Payment Links

Payment Links generate the same webhook events as Checkout Sessions:

| Event | When |
|-------|------|
| `checkout.session.completed` | Customer completes payment |
| `checkout.session.async_payment_succeeded` | Delayed payment confirmed |
| `checkout.session.async_payment_failed` | Delayed payment failed |
| `payment_intent.succeeded` | Payment is confirmed |
| `payment_intent.payment_failed` | Payment fails |

### Identifying Payment Link Source in Webhooks

```typescript
app.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature'] as string,
    process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object as Stripe.Checkout.Session;

    // Check if this came from a Payment Link
    if (session.payment_link) {
      console.log(`Payment from link: ${session.payment_link}`);
      // session.payment_link contains the plink_xxx ID
    }

    // Access metadata
    console.log('Metadata:', session.metadata);
  }

  res.json({ received: true });
});
```

---

## Limitations

| Limitation | Details |
|-----------|---------|
| Partial payments | Not supported (customer pays full amount) |
| Payment plans | Not supported (use Checkout for installments) |
| Dynamic pricing | Cannot compute prices dynamically |
| Per-link purchase limits | Cannot restrict total number of purchases |
| Quantity editing | Customers can only adjust if `adjustable_quantity` is enabled |
| UI customization | Limited to 20 fonts, 3 border radius options, logo/colors |
| Inline price creation | Must use pre-created Price objects (no `price_data`) |
| Complex business logic | No server-side logic during checkout |
| Customer accounts | No sign-in or account management |
| Inventory management | No built-in inventory tracking |

---

## When to Use Payment Links vs Other Approaches

### Use Payment Links When

- You need a quick, no-code solution
- Selling to unknown customers via shareable URLs
- Sharing payment collection via email, SMS, or social media
- Creating reusable purchase links for products
- You want QR codes for physical/digital distribution
- You do not need custom UI or complex business logic

### Use Checkout Sessions When

- You need embedded checkout on your site
- You need complex business logic (inventory checks, dynamic pricing)
- You need full control over the session lifecycle
- You want server-side session creation with dynamic parameters

### Use Payment Element When

- You need a fully custom UI
- You need granular control over the payment flow
- You need to collect additional data during payment
- You have specific UX requirements

---

## Common Pitfalls

1. **Expecting inline price data**: Payment Links require pre-created Price objects. You cannot use `price_data` like with Checkout Sessions.

2. **Not using webhooks for fulfillment**: Payment Links redirect to a confirmation page, but you must use webhooks to reliably trigger fulfillment.

3. **Ignoring deactivation**: Old Payment Links remain active indefinitely. Deactivate links for discontinued products or expired promotions.

4. **Not tracking link sources**: Use metadata and UTM parameters to track which links generate sales.

5. **Missing shipping configuration**: If you sell physical goods, configure both `shipping_address_collection` and `shipping_options`.

6. **Forgetting tax configuration**: If you need to collect tax, enable `automatic_tax` and ensure addresses are collected.

7. **Not testing promotion codes**: Create test promotion codes and verify they work with your Payment Links before sharing.

8. **Sharing live links in test mode**: Payment Links created in test mode only work with test cards. Ensure you create links in live mode for production use.
