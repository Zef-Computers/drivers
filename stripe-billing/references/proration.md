# Proration

Complete guide to proration behavior on subscription changes, mid-cycle upgrades/downgrades, and invoice previews.

## Table of Contents

- [Overview](#overview)
- [How Proration Works](#how-proration-works)
- [proration_behavior Parameter](#proration_behavior-parameter)
- [Upgrades (Higher Price)](#upgrades-higher-price)
- [Downgrades (Lower Price)](#downgrades-lower-price)
- [Quantity Changes](#quantity-changes)
- [Adding / Removing Items](#adding--removing-items)
- [Preview Upcoming Invoice](#preview-upcoming-invoice)
- [Proration Date](#proration-date)
- [Billing Mode Impact](#billing-mode-impact)
- [Prorations and Discounts](#prorations-and-discounts)
- [Prorations and Usage-Based Billing](#prorations-and-usage-based-billing)
- [Handling Unpaid Invoices During Changes](#handling-unpaid-invoices-during-changes)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Proration adjusts charges when a subscription changes mid-billing cycle. Stripe calculates the unused portion of the old price (credit) and the remaining portion of the new price (debit), ensuring customers pay fairly for what they use.

Key facts:
- Stripe prorates to the **second**, not the day
- Proration generates invoice line items (credits and debits)
- Usage-based (metered) items are **not** subject to proration
- Prorations are controlled by the `proration_behavior` parameter

---

## How Proration Works

### Example: Upgrade Mid-Cycle

Customer on $10/month plan, upgrades to $20/month halfway through the cycle:

```
Day 1          Day 15 (upgrade)        Day 30
|--------------|------------------------|
  $10/month         $20/month

Credit: -$5.00 (unused half of $10 plan)
Debit:  +$10.00 (remaining half of $20 plan)
Net:    +$5.00 charged to customer
```

### How Invoice Items Are Generated

```typescript
// After an upgrade, the upcoming invoice shows:
const upcoming = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
});

// Line items:
// 1. Credit: "Unused time on Basic after 15 Jan 2025" = -$5.00 (proration: true)
// 2. Debit: "Remaining time on Pro after 15 Jan 2025" = +$10.00 (proration: true)
// 3. Next period: "Pro (Jan 30 - Feb 28)" = $20.00 (proration: false)
```

---

## proration_behavior Parameter

Controls how prorations are handled when updating a subscription.

### `create_prorations` (Default)

Generates proration invoice items. They are added to the next invoice unless specific conditions trigger immediate invoicing.

```typescript
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: 'si_xxx',
    price: 'price_pro',
  }],
  proration_behavior: 'create_prorations',
});
// Proration items added as pending invoice items
// Charged on next billing cycle invoice
```

### `always_invoice`

Calculates prorations AND immediately generates an invoice for the prorated amount.

```typescript
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: 'si_xxx',
    price: 'price_pro',
  }],
  proration_behavior: 'always_invoice',
});
// Invoice generated immediately for the proration difference
// Customer charged right away
```

### `none`

No proration at all. The new price takes effect at the next billing cycle.

```typescript
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: 'si_xxx',
    price: 'price_pro',
  }],
  proration_behavior: 'none',
});
// No credit for unused time on old plan
// New price charged in full at next billing cycle
```

### Comparison

| Behavior | Proration Items Created? | Invoice Timing |
|----------|------------------------|----------------|
| `create_prorations` | Yes | Next regular invoice |
| `always_invoice` | Yes | Immediately |
| `none` | No | New price at next cycle |

---

## Upgrades (Higher Price)

Customer pays the difference for the remaining period.

```typescript
// Immediate upgrade with immediate payment
const subscription = await stripe.subscriptions.retrieve('sub_xxx');

await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    price: 'price_enterprise', // $99/month (up from $29/month)
  }],
  proration_behavior: 'always_invoice', // charge now
});

// Customer is immediately charged the prorated difference
// (~$70 * remaining_days / total_days)
```

### Upgrade with Preview First

```typescript
async function previewUpgrade(subscriptionId: string, newPriceId: string) {
  const subscription = await stripe.subscriptions.retrieve(subscriptionId);
  const itemId = subscription.items.data[0].id;

  const preview = await stripe.invoices.retrieveUpcoming({
    customer: subscription.customer as string,
    subscription: subscriptionId,
    subscription_items: [{
      id: itemId,
      price: newPriceId,
    }],
    subscription_proration_behavior: 'always_invoice',
    subscription_proration_date: Math.floor(Date.now() / 1000),
  });

  // Extract proration items
  const prorationItems = preview.lines.data.filter((line) => line.proration);
  const prorationTotal = prorationItems.reduce((sum, item) => sum + item.amount, 0);

  return {
    immediateCharge: prorationTotal,
    nextInvoiceAmount: preview.lines.data
      .filter((line) => !line.proration)
      .reduce((sum, item) => sum + item.amount, 0),
    lineItems: preview.lines.data.map((line) => ({
      description: line.description,
      amount: line.amount,
      proration: line.proration,
    })),
  };
}

// Usage
const preview = await previewUpgrade('sub_xxx', 'price_enterprise');
console.log(`Charge now: $${(preview.immediateCharge / 100).toFixed(2)}`);
console.log(`Next month: $${(preview.nextInvoiceAmount / 100).toFixed(2)}`);
```

---

## Downgrades (Lower Price)

Customer receives a credit for overpayment on the remaining period.

```typescript
// Downgrade: credit applied to future invoices
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    price: 'price_basic', // $9/month (down from $29/month)
  }],
  proration_behavior: 'create_prorations',
});
// Credit of ~$20 * remaining_days / total_days added to next invoice
// Next invoice: $9 - credit = potentially $0 or negative (credit balance)
```

### Downgrade at Period End (No Proration)

```typescript
// Apply new price at next billing cycle, no proration
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: subscription.items.data[0].id,
    price: 'price_basic',
  }],
  proration_behavior: 'none',
});
// Customer keeps current plan until period end
// New price applies at next billing cycle
```

---

## Quantity Changes

Proration applies to seat/quantity changes.

```typescript
// Upgrade from 5 seats to 10 seats at $10/seat
await stripe.subscriptions.update('sub_xxx', {
  items: [{
    id: 'si_xxx',
    quantity: 10, // was 5
  }],
  proration_behavior: 'always_invoice',
});
// Charges: 5 additional seats * $10 * remaining_fraction
```

### Preview Quantity Change

```typescript
const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
  subscription_items: [{
    id: 'si_xxx',
    quantity: 10,
  }],
  subscription_proration_behavior: 'create_prorations',
});

const prorationAmount = preview.lines.data
  .filter((l) => l.proration)
  .reduce((sum, l) => sum + l.amount, 0);

console.log(`Adding 5 seats will cost: $${(prorationAmount / 100).toFixed(2)} now`);
```

---

## Adding / Removing Items

### Add a New Subscription Item

```typescript
// Add an add-on product mid-cycle
await stripe.subscriptions.update('sub_xxx', {
  items: [
    { id: 'si_existing' },                           // keep existing
    { price: 'price_addon', quantity: 1 },             // add new
  ],
  proration_behavior: 'always_invoice',
});
// Prorated charge for the add-on for remaining period
```

### Remove a Subscription Item

```typescript
// Remove an add-on mid-cycle
await stripe.subscriptions.update('sub_xxx', {
  items: [
    { id: 'si_addon', deleted: true },
  ],
  proration_behavior: 'create_prorations',
});
// Credit for unused portion of the removed item
```

---

## Preview Upcoming Invoice

Preview prorated amounts before making changes.

```typescript
async function previewSubscriptionChange(
  subscriptionId: string,
  changes: Array<{ id?: string; price?: string; quantity?: number; deleted?: boolean }>
) {
  const subscription = await stripe.subscriptions.retrieve(subscriptionId);
  const now = Math.floor(Date.now() / 1000);

  const preview = await stripe.invoices.retrieveUpcoming({
    customer: subscription.customer as string,
    subscription: subscriptionId,
    subscription_items: changes,
    subscription_proration_behavior: 'create_prorations',
    subscription_proration_date: now,
  });

  const prorations = preview.lines.data.filter((l) => l.proration);
  const recurring = preview.lines.data.filter((l) => !l.proration);

  return {
    prorationTotal: prorations.reduce((s, l) => s + l.amount, 0),
    recurringTotal: recurring.reduce((s, l) => s + l.amount, 0),
    prorations: prorations.map((l) => ({
      description: l.description,
      amount: l.amount,
    })),
    recurring: recurring.map((l) => ({
      description: l.description,
      amount: l.amount,
    })),
  };
}

// Preview upgrading to pro plan
const result = await previewSubscriptionChange('sub_xxx', [
  { id: 'si_xxx', price: 'price_pro' },
]);

console.log('Proration charges:', result.prorations);
console.log(`Due now: $${(result.prorationTotal / 100).toFixed(2)}`);
console.log(`Next cycle: $${(result.recurringTotal / 100).toFixed(2)}`);
```

---

## Proration Date

Control the exact timestamp used for proration calculations.

```typescript
// Set a specific proration date
const prorationDate = Math.floor(Date.now() / 1000);

// Preview with specific date
const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
  subscription_items: [{ id: 'si_xxx', price: 'price_new' }],
  subscription_proration_date: prorationDate,
});

// Apply change with the SAME proration date to match preview
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_new' }],
  proration_behavior: 'create_prorations',
  proration_date: prorationDate, // must match preview for consistent amounts
});
```

**Important:** Stripe prorates to the second. The prorated amount may change between preview and update if you do not pass the same `proration_date`. Always capture the timestamp at preview time and pass it when applying the change.

---

## Billing Mode Impact

Credit proration calculations differ based on `billing_mode`:

### Classic Mode (Default)

Credits are based on the current price, even if the customer never paid that rate.

```typescript
// Classic: Customer on $10/mo trial, upgrades to $20/mo at trial end
// Credit calculated on $10 price even though they never paid $10
```

### Flexible Mode

Credits are based on the last actually billed price, preventing phantom credits.

```typescript
// Flexible: Customer on $10/mo trial, upgrades to $20/mo at trial end
// No credit because they never paid anything
// This is more accurate for trial-to-paid transitions
```

---

## Prorations and Discounts

Proration line items are **not** discountable by default.

```typescript
// Proration items have discountable: false
// This means:
// - Existing subscription coupons do NOT reduce proration amounts
// - If you have a 50% off coupon on a subscription, proration debits
//   are calculated at full price

// However, existing discounts DO affect the credit calculation:
// Credit = (old_price * discount_factor) * remaining_time / total_time
```

### Manual Proration with Custom Amounts

```typescript
// Use add_invoice_items for custom proration logic
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_new' }],
  proration_behavior: 'none', // disable automatic proration
  add_invoice_items: [
    {
      price_data: {
        currency: 'usd',
        product: 'prod_xxx',
        unit_amount: -500, // custom $5 credit
      },
      quantity: 1,
    },
  ],
});
```

---

## Prorations and Usage-Based Billing

Usage-based (metered) prices are **not** subject to proration.

```typescript
// Only fixed recurring charges are prorated
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [
    { price: 'price_base' },     // $29/month - WILL be prorated on changes
    { price: 'price_metered' },  // usage-based - NOT prorated
  ],
});

// When upgrading the base price:
await stripe.subscriptions.update(subscription.id, {
  items: [
    { id: 'si_base', price: 'price_premium_base' },
    // metered item unchanged, no proration generated for it
  ],
  proration_behavior: 'always_invoice',
});
// Only the base price change generates proration items
```

---

## Handling Unpaid Invoices During Changes

When a customer modifies their subscription while having outstanding unpaid invoices, credits may be generated for unused time even though the previous period was not paid.

### Prevent Credits on Unpaid Invoices

```typescript
// Option 1: Disable proration entirely
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_new' }],
  proration_behavior: 'none',
});

// Option 2: Reset billing cycle (charges full amount immediately)
await stripe.subscriptions.update('sub_xxx', {
  items: [{ id: 'si_xxx', price: 'price_new' }],
  billing_cycle_anchor: 'now',
  proration_behavior: 'none',
});
```

### Check for Unpaid Invoices Before Changes

```typescript
async function safeSubscriptionUpdate(
  subscriptionId: string,
  newPriceId: string,
) {
  const subscription = await stripe.subscriptions.retrieve(subscriptionId);

  // Check for unpaid invoices
  const unpaidInvoices = await stripe.invoices.list({
    subscription: subscriptionId,
    status: 'open',
  });

  if (unpaidInvoices.data.length > 0) {
    // Pay outstanding invoices first
    for (const invoice of unpaidInvoices.data) {
      try {
        await stripe.invoices.pay(invoice.id);
      } catch (err) {
        throw new Error(
          `Cannot update subscription: unpaid invoice ${invoice.id}. ` +
          `Customer must resolve outstanding balance first.`
        );
      }
    }
  }

  // Now safe to update with proration
  return stripe.subscriptions.update(subscriptionId, {
    items: [{
      id: subscription.items.data[0].id,
      price: newPriceId,
    }],
    proration_behavior: 'always_invoice',
  });
}
```

---

## Common Pitfalls

1. **Proration amounts change between preview and update.** Stripe prorates to the second. If time passes between previewing and applying the change, the amounts will differ. Always pass the same `proration_date` to both the preview and the update call.

2. **`create_prorations` does not always invoice immediately.** It creates pending invoice items that are collected on the next regular invoice. Use `always_invoice` if you need immediate payment.

3. **Credits can exceed the next invoice amount.** When downgrading, the credit may be larger than the new plan's price. The excess becomes a customer credit balance that applies to future invoices. The customer is not automatically refunded.

4. **Proration items are not discountable.** Subscription-level coupons do not reduce proration charges. This is by design to ensure fair mid-cycle calculations.

5. **Billing cycle anchor reset triggers proration.** Setting `billing_cycle_anchor: 'now'` generates proration items by default. Combine with `proration_behavior: 'none'` if you want to reset the cycle without proration.

6. **Adding a trial to an active subscription generates proration.** When you add `trial_end` to an active (paid) subscription, it generates a credit proration for the remaining paid period. The customer effectively gets a refund for unused time as credit.

7. **Metered items are never prorated.** Usage-based prices are billed based on actual usage, so they do not generate proration credits or debits when other subscription items change.

8. **Cancel at specific date generates proration.** Using `cancel_at` with a mid-period date triggers a credit proration by default. Set `proration_behavior: 'none'` to prevent this.
