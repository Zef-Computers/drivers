# Coupons & Promotion Codes

Complete guide to creating and managing coupons, promotion codes, and discounts for subscriptions and invoices.

## Table of Contents

- [Overview](#overview)
- [Coupon Types](#coupon-types)
  - [Percentage Discount](#percentage-discount)
  - [Fixed Amount Discount](#fixed-amount-discount)
- [Coupon Duration](#coupon-duration)
- [Creating Coupons](#creating-coupons)
- [Promotion Codes](#promotion-codes)
- [Applying Discounts](#applying-discounts)
  - [To Subscriptions](#to-subscriptions)
  - [To Invoices](#to-invoices)
  - [To Checkout Sessions](#to-checkout-sessions)
  - [Via Customer Portal](#via-customer-portal)
- [Stacking Multiple Discounts](#stacking-multiple-discounts)
- [Redemption Limits](#redemption-limits)
- [Product-Specific Coupons](#product-specific-coupons)
- [Multi-Currency Coupons](#multi-currency-coupons)
- [Managing Coupons](#managing-coupons)
- [Webhook Events](#webhook-events)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe discounts use two objects:

- **Coupons** - Define the discount (amount/percentage, duration, restrictions). Internal objects not shared directly with customers.
- **Promotion Codes** - Customer-facing codes that map to coupons. Share these with customers (e.g., "SAVE20", "WELCOME50").

Key capabilities:
- Percentage or fixed amount discounts
- Once, repeating, or forever duration
- Stackable (up to 20 discounts per resource)
- Applicable to subscriptions, invoices, and checkout sessions
- Product-specific restrictions

---

## Coupon Types

### Percentage Discount

```typescript
// 20% off coupon
const coupon = await stripe.coupons.create({
  percent_off: 20,
  duration: 'repeating',
  duration_in_months: 3,
  name: '20% Off for 3 Months', // display name
});
```

### Fixed Amount Discount

```typescript
// $10 off coupon (single currency)
const coupon = await stripe.coupons.create({
  amount_off: 1000, // $10.00
  currency: 'usd',
  duration: 'once',
  name: '$10 Off First Month',
});
```

---

## Coupon Duration

| Duration | Behavior | Required Params |
|----------|----------|-----------------|
| `once` | Applies to first invoice only | None |
| `repeating` | Applies for N months | `duration_in_months` |
| `forever` | Applies to all future invoices | None |

```typescript
// Once: first invoice only
const onceCoupon = await stripe.coupons.create({
  percent_off: 50,
  duration: 'once',
  name: '50% Off First Month',
});

// Repeating: 6 months
const repeatingCoupon = await stripe.coupons.create({
  percent_off: 25,
  duration: 'repeating',
  duration_in_months: 6,
  name: '25% Off for 6 Months',
});

// Forever: all future invoices
const foreverCoupon = await stripe.coupons.create({
  percent_off: 10,
  duration: 'forever',
  name: 'Loyalty 10% Discount',
});
```

---

## Creating Coupons

### Full Coupon with All Options

```typescript
const coupon = await stripe.coupons.create({
  // Discount type (use one):
  percent_off: 25,
  // amount_off: 500, // alternative: $5 off
  // currency: 'usd', // required with amount_off

  // Duration:
  duration: 'repeating',
  duration_in_months: 3,

  // Display name:
  name: 'Summer Sale 25%',

  // Optional: Custom ID (otherwise auto-generated)
  id: 'SUMMER25',

  // Limits:
  max_redemptions: 100, // max 100 total uses across all customers
  redeem_by: Math.floor(new Date('2025-09-01').getTime() / 1000), // expiration date

  // Product restrictions:
  applies_to: {
    products: ['prod_xxx', 'prod_yyy'], // only these products
  },

  // Metadata:
  metadata: {
    campaign: 'summer_2025',
    source: 'marketing',
  },
});
```

---

## Promotion Codes

Customer-facing codes that reference a coupon. Multiple promotion codes can reference the same coupon.

### Create Promotion Codes

```typescript
// Create the underlying coupon
const coupon = await stripe.coupons.create({
  percent_off: 25,
  duration: 'repeating',
  duration_in_months: 3,
  name: '25% Off 3 Months',
});

// Create multiple promotion codes for the same coupon
const fallPromo = await stripe.promotionCodes.create({
  coupon: coupon.id,
  code: 'FALL2025',     // customer-facing code (case-insensitive)
  active: true,
});

const springPromo = await stripe.promotionCodes.create({
  coupon: coupon.id,
  code: 'SPRING2025',
  active: true,
});

// Both 'FALL2025' and 'SPRING2025' give 25% off for 3 months
```

### Promotion Code Restrictions

```typescript
const restrictedPromo = await stripe.promotionCodes.create({
  coupon: coupon.id,
  code: 'WELCOME50',
  active: true,
  restrictions: {
    // Only for new customers (no previous payments or trials)
    first_time_transaction: true,

    // Minimum order amount
    minimum_amount: 5000, // $50 minimum
    minimum_amount_currency: 'usd',

    // Limit total redemptions
    // max_redemptions: 500, // cannot exceed coupon's max_redemptions
  },

  // Restrict to specific customer
  // customer: 'cus_xxx',

  // Expiration (cannot exceed coupon's redeem_by)
  expires_at: Math.floor(new Date('2025-12-31').getTime() / 1000),

  // Limit total redemptions of this specific code
  max_redemptions: 200,
});
```

---

## Applying Discounts

### To Subscriptions

```typescript
// Apply coupon when creating subscription
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  discounts: [
    { coupon: 'SUMMER25' },
  ],
});

// Apply promotion code
const subscription2 = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  discounts: [
    { promotion_code: 'promo_xxx' }, // promotion code ID (not the code string)
  ],
});
```

### Add Discount to Existing Subscription

```typescript
// Add discount (replaces existing discounts)
await stripe.subscriptions.update('sub_xxx', {
  discounts: [
    { coupon: 'loyalty_10' },
  ],
});

// Remove all discounts
await stripe.subscriptions.update('sub_xxx', {
  discounts: [], // empty array removes all
});
```

### To Invoices

```typescript
// Apply discount to a one-off invoice
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  discounts: [
    { coupon: 'SAVE20' },
  ],
});
```

### To Checkout Sessions

```typescript
// Pre-apply discount in Checkout
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  discounts: [
    { coupon: 'LAUNCH50' },
  ],
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});

// Or let customers enter promotion codes
const session2 = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{ price: 'price_xxx', quantity: 1 }],
  allow_promotion_codes: true, // shows promotion code input field
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
});
```

### Via Customer Portal

Enable promotion code entry in portal configuration:

```typescript
const config = await stripe.billingPortal.configurations.create({
  features: {
    subscription_update: {
      enabled: true,
      default_allowed_updates: ['price', 'quantity', 'promotion_code'], // include promotion_code
      products: [/* ... */],
    },
  },
});
```

---

## Stacking Multiple Discounts

Apply up to 20 discounts to a single subscription or invoice.

```typescript
// Stack multiple discounts
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }], // $100/month
  discounts: [
    { coupon: 'partner_10pct' },     // 10% off
    { promotion_code: 'promo_xxx' }, // $5 off
  ],
});
// Calculation order matters:
// percent_off applied first, then amount_off
// $100 -> 10% off = $90 -> $5 off = $85
```

### Stacking Rules

- Maximum 20 discount entries per resource
- Each entry must be unique (no duplicate coupons)
- Cannot stack a coupon with a promotion code derived from the same coupon
- Order matters: percentage discounts are applied before fixed amount discounts

---

## Redemption Limits

### Coupon-Level Limits

```typescript
const coupon = await stripe.coupons.create({
  percent_off: 30,
  duration: 'once',
  max_redemptions: 50, // only 50 customers can use this coupon total
  redeem_by: Math.floor(new Date('2025-12-31').getTime() / 1000), // expires Dec 31
});
```

### Promotion Code Limits

```typescript
const promo = await stripe.promotionCodes.create({
  coupon: coupon.id,
  code: 'VIP30',
  max_redemptions: 10, // this specific code limited to 10 uses
  // Cannot exceed the coupon's max_redemptions
  restrictions: {
    first_time_transaction: true, // only for first-time customers
  },
});
```

### Check Redemption Count

```typescript
const coupon = await stripe.coupons.retrieve('SUMMER25');
console.log(`Times redeemed: ${coupon.times_redeemed}`);
console.log(`Max redemptions: ${coupon.max_redemptions}`);
console.log(`Valid: ${coupon.valid}`); // false if max reached or past redeem_by
```

---

## Product-Specific Coupons

Restrict coupons to specific products.

```typescript
// Coupon only applies to the Pro product
const coupon = await stripe.coupons.create({
  percent_off: 20,
  duration: 'once',
  applies_to: {
    products: ['prod_pro'], // only discounts this product
  },
});

// On a subscription with multiple items, the discount only applies to matching products:
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: 'price_pro' },       // 20% off (product matches)
    { price: 'price_addon' },     // full price (product doesn't match)
  ],
  discounts: [{ coupon: coupon.id }],
});
```

---

## Multi-Currency Coupons

For fixed-amount coupons, specify amounts per currency.

```typescript
const coupon = await stripe.coupons.create({
  amount_off: 1000,
  currency: 'usd',
  duration: 'once',
  name: '$10 Off (Multi-Currency)',
  currency_options: {
    eur: { amount_off: 900 },  // 9 EUR
    gbp: { amount_off: 800 },  // 8 GBP
    jpy: { amount_off: 1500 }, // 1500 JPY
  },
});
```

---

## Managing Coupons

### List Coupons

```typescript
const coupons = await stripe.coupons.list({
  limit: 20,
});

for (const coupon of coupons.data) {
  console.log(`${coupon.id}: ${coupon.name} - ${coupon.valid ? 'Active' : 'Expired'}`);
  console.log(`  Redeemed: ${coupon.times_redeemed}/${coupon.max_redemptions || 'unlimited'}`);
}
```

### Deactivate a Promotion Code

```typescript
// Deactivate (customers can no longer use it, but existing discounts remain)
await stripe.promotionCodes.update('promo_xxx', {
  active: false,
});
```

### Delete a Coupon

```typescript
// Delete coupon (cannot be used for new subscriptions,
// but existing applied discounts remain active)
await stripe.coupons.del('SUMMER25');
```

### Update Coupon (Limited)

```typescript
// Only the name and metadata can be updated
await stripe.coupons.update('SUMMER25', {
  name: 'Summer Sale 25% (Extended)',
  metadata: { extended: 'true' },
});
// Cannot change: percent_off, amount_off, duration, max_redemptions
```

---

## Webhook Events

| Event | When |
|-------|------|
| `coupon.created` | New coupon created |
| `coupon.updated` | Coupon name/metadata updated |
| `coupon.deleted` | Coupon deleted |
| `customer.discount.created` | Discount applied to customer |
| `customer.discount.updated` | Customer discount modified |
| `customer.discount.deleted` | Customer discount removed |
| `promotion_code.created` | New promotion code created |
| `promotion_code.updated` | Promotion code updated (e.g., deactivated) |

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  if (event.type === 'customer.discount.created') {
    const discount = event.data.object;
    console.log(`Discount applied to ${discount.customer}`);
    console.log(`Coupon: ${discount.coupon.id}`);
    console.log(`Discount: ${discount.coupon.percent_off
      ? `${discount.coupon.percent_off}% off`
      : `$${(discount.coupon.amount_off! / 100).toFixed(2)} off`
    }`);
  }

  res.json({ received: true });
});
```

---

## Common Pitfalls

1. **Promotion codes are case-insensitive.** "SAVE20" and "save20" are the same code. You cannot create two active promotion codes with the same case-insensitive string.

2. **Coupon deletion does not remove existing discounts.** Deleting a coupon prevents new applications but does not remove it from existing subscriptions or invoices. Existing discounts continue to apply.

3. **Only coupon `name` is editable.** You cannot change `percent_off`, `amount_off`, `duration`, or `max_redemptions` after creation. Create a new coupon for different terms.

4. **`amount_off` coupons require `currency`.** When creating a fixed-amount coupon, `currency` is required. Percentage coupons do not need a currency.

5. **Promotion code restrictions apply only to specific contexts.** `minimum_amount` restrictions only apply to subscription initial payments, not renewal invoices. Restrictions cannot be applied to subscription items or invoice items directly.

6. **Stacking order affects final amount.** Percentage discounts are applied before fixed-amount discounts. A 20% coupon + $5 coupon on a $100 charge = ($100 * 0.8) - $5 = $75, not ($100 - $5) * 0.8 = $76.

7. **`first_time_transaction` checks all transactions.** This restriction checks if the customer has ever initiated a PaymentIntent or subscribed to a trial, not just paid subscriptions. A customer who started and canceled a free trial is not "first time."

8. **`allow_promotion_codes` and `discounts` are mutually exclusive in Checkout.** You cannot pre-apply a discount AND let customers enter promotion codes in the same Checkout session. Choose one approach.

9. **Proration line items are not discountable.** When a subscription change generates proration items, those items have `discountable: false` by default. Coupons only apply to non-proration line items.
