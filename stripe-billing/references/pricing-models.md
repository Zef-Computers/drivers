# Pricing Models

Comprehensive guide to Stripe's pricing models: flat-rate, per-unit, tiered, package, and hybrid pricing.

## Table of Contents

- [Overview](#overview)
- [Products and Prices](#products-and-prices)
- [Flat-Rate Pricing](#flat-rate-pricing)
- [Per-Unit Pricing](#per-unit-pricing)
- [Tiered Pricing: Graduated](#tiered-pricing-graduated)
- [Tiered Pricing: Volume](#tiered-pricing-volume)
- [Package Pricing](#package-pricing)
- [Hybrid Pricing (Base + Usage)](#hybrid-pricing-base--usage)
- [Recurring Intervals](#recurring-intervals)
- [Multi-Currency Prices](#multi-currency-prices)
- [Price Migration Strategies](#price-migration-strategies)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe pricing is built on two core API resources:

- **Products** describe what you sell (name, description, metadata)
- **Prices** define how much and how often to charge (amount, currency, interval, tiers)

A single Product can have multiple Prices (e.g., monthly and annual billing, different currencies, different tiers).

---

## Products and Prices

### Create a Product

```typescript
const product = await stripe.products.create({
  name: 'Pro Plan',
  description: 'Full access to all features',
  metadata: {
    feature_tier: 'pro',
  },
});
// product.id => 'prod_xxx'
```

### Create a Recurring Price

```typescript
const price = await stripe.prices.create({
  product: product.id,
  unit_amount: 2900, // $29.00 in cents
  currency: 'usd',
  recurring: {
    interval: 'month', // 'day' | 'week' | 'month' | 'year'
    interval_count: 1, // every 1 month
  },
  lookup_key: 'pro_monthly', // stable reference for client-side
});
```

### Create Product and Price Together

```typescript
const price = await stripe.prices.create({
  product_data: {
    name: 'Starter Plan',
    metadata: { feature_tier: 'starter' },
  },
  unit_amount: 900,
  currency: 'usd',
  recurring: { interval: 'month' },
});
```

### Using lookup_key for Price References

Instead of hardcoding price IDs, use `lookup_key` for stable client-side references:

```typescript
// Create with transfer_lookup_key to claim the key from any existing price
const newPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 3900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly',
  transfer_lookup_key: true, // moves key from old price to this one
});

// Retrieve by lookup key
const prices = await stripe.prices.list({
  lookup_keys: ['pro_monthly', 'enterprise_monthly'],
});
```

---

## Flat-Rate Pricing

A single fixed amount per billing period. Best for simple SaaS tiers.

```typescript
// Basic: $9/mo, Pro: $29/mo, Enterprise: $99/mo
const basicPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'basic_monthly',
});

const proPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly',
});
```

### Annual Discount Pattern

```typescript
// Monthly: $29/mo ($348/yr)
// Annual: $290/yr (save ~17%)
const proAnnual = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 29000, // $290.00
  currency: 'usd',
  recurring: { interval: 'year' },
  lookup_key: 'pro_annual',
});
```

---

## Per-Unit Pricing

Charge per seat, license, or unit. The quantity is specified at subscription creation and can be updated.

```typescript
// $10/seat/month
const perSeatPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 1000, // $10 per seat
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'team_per_seat',
});

// Subscribe with 5 seats
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: perSeatPrice.id, quantity: 5 }], // 5 * $10 = $50/mo
});

// Update to 8 seats (prorations apply by default)
await stripe.subscriptions.update(subscription.id, {
  items: [{
    id: subscription.items.data[0].id,
    quantity: 8,
  }],
});
```

### Transform Quantity (Package Units)

Charge per block of units rather than individual units:

```typescript
// $5 per 10 messages (round up)
const packagePrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 500, // $5 per block
  currency: 'usd',
  recurring: { interval: 'month' },
  transform_quantity: {
    divide_by: 10,
    round: 'up', // 'up' | 'down'
  },
});

// 25 messages => ceil(25/10) = 3 blocks => $15
```

---

## Tiered Pricing: Graduated

Each tier applies only to units within that tier's range. Different rates stack across tiers.

Example: First 5 units at $10, next 10 units at $8, rest at $5.

```typescript
const graduatedPrice = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  recurring: { interval: 'month' },
  billing_scheme: 'tiered',
  tiers_mode: 'graduated', // each tier only applies to its range
  tiers: [
    {
      up_to: 5,
      unit_amount: 1000, // $10 per unit for first 5
    },
    {
      up_to: 15,
      unit_amount: 800, // $8 per unit for units 6-15
    },
    {
      up_to: 'inf',
      unit_amount: 500, // $5 per unit for 16+
    },
  ],
});

// 12 units = (5 * $10) + (7 * $8) = $50 + $56 = $106
```

### Graduated with Flat Fee per Tier

```typescript
const graduatedWithFlat = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  recurring: { interval: 'month' },
  billing_scheme: 'tiered',
  tiers_mode: 'graduated',
  tiers: [
    {
      up_to: 100,
      unit_amount: 50,    // $0.50 per unit
      flat_amount: 1000,  // + $10 flat fee for this tier
    },
    {
      up_to: 'inf',
      unit_amount: 30,    // $0.30 per unit
      flat_amount: 0,
    },
  ],
});
```

---

## Tiered Pricing: Volume

The total quantity determines the per-unit price for ALL units. One tier applies to the entire order.

Example: 1-10 units at $10 each, 11-50 at $8 each, 51+ at $5 each.

```typescript
const volumePrice = await stripe.prices.create({
  product: 'prod_xxx',
  currency: 'usd',
  recurring: { interval: 'month' },
  billing_scheme: 'tiered',
  tiers_mode: 'volume', // total quantity determines rate for ALL units
  tiers: [
    {
      up_to: 10,
      unit_amount: 1000, // $10/unit if total <= 10
    },
    {
      up_to: 50,
      unit_amount: 800, // $8/unit if total 11-50
    },
    {
      up_to: 'inf',
      unit_amount: 500, // $5/unit if total > 50
    },
  ],
});

// 12 units = 12 * $8 = $96 (all units at $8 tier)
// vs graduated: (10 * $10) + (2 * $8) = $116
```

---

## Package Pricing

Charge per group/bundle of units. Uses `transform_quantity` on a standard price.

```typescript
// $25 per 100 API calls (rounded up)
const apiPrice = await stripe.prices.create({
  product: 'prod_api',
  unit_amount: 2500, // $25 per package
  currency: 'usd',
  recurring: { interval: 'month' },
  transform_quantity: {
    divide_by: 100,
    round: 'up',
  },
});

// 250 calls => ceil(250/100) = 3 packages => $75
// 101 calls => ceil(101/100) = 2 packages => $50
```

---

## Hybrid Pricing (Base + Usage)

Combine a flat platform fee with usage-based charges by adding multiple prices to one subscription.

```typescript
// Base platform fee: $49/month flat
const baseFee = await stripe.prices.create({
  product: 'prod_platform',
  unit_amount: 4900,
  currency: 'usd',
  recurring: { interval: 'month' },
});

// Usage: $0.01 per API call (metered)
const usagePrice = await stripe.prices.create({
  product: 'prod_api_calls',
  currency: 'usd',
  recurring: {
    interval: 'month',
    usage_type: 'metered',
  },
  unit_amount: 1, // $0.01
});

// Create subscription with both prices
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: baseFee.id },       // $49 flat
    { price: usagePrice.id },    // + metered usage
  ],
});
```

### Base + Tiered Usage

```typescript
// Base: $29/month
// Usage: Graduated tiers on API calls
const tieredUsage = await stripe.prices.create({
  product: 'prod_api_calls',
  currency: 'usd',
  recurring: {
    interval: 'month',
    usage_type: 'metered',
  },
  billing_scheme: 'tiered',
  tiers_mode: 'graduated',
  tiers: [
    { up_to: 1000, unit_amount: 0 },       // first 1000 free (included in base)
    { up_to: 10000, unit_amount: 1 },       // $0.01 per call
    { up_to: 'inf', unit_amount: 0.5 },     // $0.005 per call at scale (use unit_amount_decimal)
  ],
});

const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: baseFee.id },
    { price: tieredUsage.id },
  ],
});
```

---

## Recurring Intervals

Supported intervals with `interval_count`:

| Interval | interval_count | Result |
|----------|---------------|--------|
| `day` | 1 | Daily |
| `day` | 15 | Every 15 days |
| `week` | 1 | Weekly |
| `week` | 2 | Biweekly |
| `month` | 1 | Monthly |
| `month` | 3 | Quarterly |
| `month` | 6 | Semi-annually |
| `year` | 1 | Annually |

```typescript
// Quarterly billing
const quarterlyPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 7500, // $75 per quarter
  currency: 'usd',
  recurring: {
    interval: 'month',
    interval_count: 3,
  },
});
```

**Note:** All items in a subscription must share the same billing interval. You cannot mix monthly and annual prices in the same subscription.

---

## Multi-Currency Prices

### Option 1: Separate Prices per Currency

```typescript
const priceUsd = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900,
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly_usd',
});

const priceEur = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2700,
  currency: 'eur',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly_eur',
});
```

### Option 2: Multi-Currency Price (Single Price Object)

```typescript
const price = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 2900,
  currency: 'usd',
  recurring: { interval: 'month' },
  currency_options: {
    eur: { unit_amount: 2700 },
    gbp: { unit_amount: 2300 },
    jpy: { unit_amount: 4000 }, // JPY has no decimal places
  },
});

// Stripe auto-selects currency based on customer's currency
```

---

## Price Migration Strategies

### Strategy 1: Grandfather Existing, New Price for New Subscribers

```typescript
// Create new price, use lookup_key transfer
const newPrice = await stripe.prices.create({
  product: 'prod_xxx',
  unit_amount: 3900, // increased from $29 to $39
  currency: 'usd',
  recurring: { interval: 'month' },
  lookup_key: 'pro_monthly',
  transfer_lookup_key: true, // new signups get new price
});
// Existing subscribers stay on old price automatically
```

### Strategy 2: Migrate All Subscribers at Period End

```typescript
// List all subscriptions on the old price
const subscriptions = await stripe.subscriptions.list({
  price: 'price_old_xxx',
  limit: 100,
});

for (const sub of subscriptions.data) {
  const item = sub.items.data[0];

  // Schedule price change at next billing period
  await stripe.subscriptions.update(sub.id, {
    items: [{
      id: item.id,
      price: 'price_new_xxx',
    }],
    proration_behavior: 'none', // don't prorate, apply at next renewal
    billing_cycle_anchor: 'unchanged',
  });
}
```

### Strategy 3: Use Subscription Schedules for Future Price Changes

```typescript
// Attach schedule to existing subscription
const schedule = await stripe.subscriptionSchedules.create({
  from_subscription: 'sub_xxx',
});

// Add future phase with new price
await stripe.subscriptionSchedules.update(schedule.id, {
  phases: [
    {
      items: [{ price: 'price_old_xxx', quantity: 1 }],
      start_date: schedule.phases[0].start_date,
      end_date: Math.floor(Date.now() / 1000) + 30 * 86400, // 30 days
    },
    {
      items: [{ price: 'price_new_xxx', quantity: 1 }],
      iterations: 1, // or leave open
    },
  ],
});
```

---

## Common Pitfalls

1. **Amounts are in smallest currency unit.** For USD, `unit_amount: 2900` means $29.00, not $2,900. For JPY (zero-decimal currency), `unit_amount: 4000` means 4000 JPY.

2. **Cannot update Price amounts.** Prices are immutable once created. To change an amount, create a new Price and migrate subscribers. Use `lookup_key` with `transfer_lookup_key` to make this seamless.

3. **Mixing billing intervals in a subscription is not allowed.** All subscription items must share the same recurring interval. Use separate subscriptions for different intervals.

4. **Tiered pricing requires `billing_scheme: 'tiered'`.** If you forget this, Stripe defaults to `per_unit` billing scheme and ignores tiers.

5. **Volume vs. Graduated confusion.** Graduated applies different rates per tier range (stacking). Volume applies a single rate to all units based on total quantity. Choosing the wrong one leads to unexpected charges.

6. **`unit_amount_decimal` for sub-cent pricing.** For prices like $0.005/unit, use `unit_amount_decimal: '0.5'` (string) instead of `unit_amount`. The `unit_amount` field only supports integers.

7. **Deactivate old Prices instead of deleting.** Set `active: false` on old prices. Deleted prices cannot be referenced, but deactivated prices remain visible for historical invoices.

8. **Test with Stripe CLI.** Use `stripe prices create` and `stripe listen --forward-to` to validate pricing configuration before deploying.
