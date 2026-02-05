# Subscription Schedules

Complete guide to subscription schedules for automating future subscription changes using phases.

## Table of Contents

- [Overview](#overview)
- [Creating a Schedule](#creating-a-schedule)
  - [New Subscription via Schedule](#new-subscription-via-schedule)
  - [Wrapping an Existing Subscription](#wrapping-an-existing-subscription)
- [Phases](#phases)
  - [Phase Configuration](#phase-configuration)
  - [Phase Transitions](#phase-transitions)
  - [Phase Limits](#phase-limits)
- [Updating Schedules](#updating-schedules)
- [Trials in Schedules](#trials-in-schedules)
- [Proration in Schedules](#proration-in-schedules)
- [End Behavior](#end-behavior)
- [Releasing a Schedule](#releasing-a-schedule)
- [Canceling a Schedule](#canceling-a-schedule)
- [Invoice Previews](#invoice-previews)
- [Backdating](#backdating)
- [Migrating Existing Subscriptions](#migrating-existing-subscriptions)
- [Metadata in Phases](#metadata-in-phases)
- [Webhook Events](#webhook-events)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Subscription schedules automate future subscription changes using time-based phases. Each phase defines what the customer is subscribed to and for how long.

Use cases:
- Scheduled plan upgrades/downgrades
- Introductory pricing periods
- Automatic price increases after promotional periods
- Complex billing arrangements with multiple phases
- Onboarding flows (trial -> discount -> full price)

Key concepts:
- A schedule creates and manages a subscription
- Only one phase is active at a time
- Maximum 10 current or future phases
- Phase transitions happen automatically at the `end_date`

---

## Creating a Schedule

### New Subscription via Schedule

```typescript
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  end_behavior: 'release', // 'release' | 'cancel'
  phases: [
    {
      items: [{ price: 'price_starter', quantity: 1 }],
      duration: { value: 3, unit: 'month' }, // 3 months on starter
    },
    {
      items: [{ price: 'price_pro', quantity: 1 }],
      duration: { value: 9, unit: 'month' }, // then 9 months on pro
    },
    {
      items: [{ price: 'price_enterprise', quantity: 1 }],
      // No end_date/duration = runs until end_behavior triggers
      iterations: 1, // or use iterations for repeating
    },
  ],
});

// schedule.subscription contains the created subscription ID
console.log(`Subscription: ${schedule.subscription}`);
console.log(`Current phase: ${schedule.current_phase}`);
```

### Schedule with Explicit Dates

```typescript
const now = Math.floor(Date.now() / 1000);

const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: now,
  end_behavior: 'release',
  phases: [
    {
      items: [{ price: 'price_starter' }],
      start_date: now,
      end_date: now + 90 * 86400, // 90 days
    },
    {
      items: [{ price: 'price_pro' }],
      start_date: now + 90 * 86400,
      end_date: now + 365 * 86400, // rest of the year
    },
  ],
});
```

### Wrapping an Existing Subscription

```typescript
// Add a schedule to an existing subscription
const schedule = await stripe.subscriptionSchedules.create({
  from_subscription: 'sub_xxx', // existing subscription ID
});

// The current subscription becomes the first phase
// Now add future phases:
await stripe.subscriptionSchedules.update(schedule.id, {
  phases: [
    {
      // Current phase (must include current subscription state)
      items: [{ price: 'price_current', quantity: 1 }],
      start_date: schedule.phases[0].start_date,
      end_date: Math.floor(Date.now() / 1000) + 30 * 86400, // 30 days from now
    },
    {
      // Future phase: upgrade to pro
      items: [{ price: 'price_pro', quantity: 1 }],
      iterations: 1, // or duration/end_date
    },
  ],
});
```

---

## Phases

### Phase Configuration

Each phase supports these parameters:

```typescript
interface Phase {
  items: Array<{
    price: string;
    quantity?: number;
    billing_thresholds?: { usage_gte: number };
    tax_rates?: string[];
  }>;

  // Duration (use one approach):
  duration?: { value: number; unit: 'day' | 'week' | 'month' | 'year' };
  start_date?: number;  // Unix timestamp
  end_date?: number;     // Unix timestamp
  iterations?: number;   // number of billing cycles

  // Trial:
  trial_end?: number; // Unix timestamp for trial end within this phase

  // Billing:
  collection_method?: 'charge_automatically' | 'send_invoice';
  default_payment_method?: string;
  billing_thresholds?: { amount_gte: number; reset_billing_cycle_anchor: boolean };
  invoice_settings?: { days_until_due: number };

  // Proration:
  proration_behavior?: 'create_prorations' | 'none' | 'always_invoice';

  // Discounts:
  discounts?: Array<{ coupon?: string; promotion_code?: string }>;

  // Metadata:
  metadata?: Record<string, string>;

  // Tax:
  default_tax_rates?: string[];
  automatic_tax?: { enabled: boolean };
}
```

### Phase Transitions

Transitions happen automatically when a phase's `end_date` is reached.

```typescript
// Example: Introductory offer -> Standard pricing
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  end_behavior: 'release',
  phases: [
    {
      // Phase 1: 50% off for 3 months
      items: [{ price: 'price_pro' }],
      duration: { value: 3, unit: 'month' },
      discounts: [{ coupon: 'intro_50pct' }],
    },
    {
      // Phase 2: Full price ongoing
      items: [{ price: 'price_pro' }],
      // No end = continues until schedule ends
    },
  ],
});
```

### Phase Limits

- Maximum **10** current or future phases per schedule
- Only **one** phase can be active at any time
- Past phases are retained for history but cannot be modified

---

## Updating Schedules

When updating a schedule, you must pass ALL current and future phases. Previously set parameters disappear unless included.

### Add a Future Phase

```typescript
const schedule = await stripe.subscriptionSchedules.retrieve('sub_sched_xxx');

// Must include current phase + new future phases
await stripe.subscriptionSchedules.update('sub_sched_xxx', {
  phases: [
    // Current phase (keep as-is)
    {
      items: [{ price: 'price_starter', quantity: 1 }],
      start_date: schedule.phases[0].start_date,
      end_date: schedule.phases[0].end_date,
    },
    // New future phase
    {
      items: [{ price: 'price_pro', quantity: 1 }],
      iterations: 1,
    },
  ],
});
```

### End Current Phase Immediately

```typescript
const schedule = await stripe.subscriptionSchedules.retrieve('sub_sched_xxx');

await stripe.subscriptionSchedules.update('sub_sched_xxx', {
  phases: [
    {
      // End current phase now
      items: [{ price: schedule.phases[0].items[0].price as string }],
      start_date: schedule.phases[0].start_date,
      end_date: 'now', // end immediately
    },
    {
      // Start new phase immediately
      items: [{ price: 'price_enterprise' }],
      iterations: 1,
    },
  ],
});
```

### Modify Future Phase

```typescript
const schedule = await stripe.subscriptionSchedules.retrieve('sub_sched_xxx');

await stripe.subscriptionSchedules.update('sub_sched_xxx', {
  phases: [
    // Keep current phase
    {
      items: [{ price: schedule.phases[0].items[0].price as string }],
      start_date: schedule.phases[0].start_date,
      end_date: schedule.phases[0].end_date,
    },
    // Modify the future phase
    {
      items: [{ price: 'price_enterprise', quantity: 5 }], // changed from pro to enterprise
      discounts: [{ coupon: 'upgrade_20pct' }],             // added discount
    },
  ],
});
```

---

## Trials in Schedules

```typescript
// Trial for entire first phase
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  end_behavior: 'release',
  phases: [
    {
      items: [{ price: 'price_pro' }],
      duration: { value: 14, unit: 'day' },
      trial_end: 'now_plus_14_days', // trial for entire phase
      // Or set trial_end equal to phase end_date for full-phase trial
    },
    {
      items: [{ price: 'price_pro' }],
      // Paid phase begins
    },
  ],
});
```

### Partial Trial Within a Phase

```typescript
const now = Math.floor(Date.now() / 1000);

const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: now,
  phases: [
    {
      items: [{ price: 'price_pro' }],
      start_date: now,
      end_date: now + 30 * 86400, // 30-day phase
      trial_end: now + 7 * 86400,  // 7-day trial within 30-day phase
    },
    {
      items: [{ price: 'price_pro' }],
      // Continue at full price
    },
  ],
});
```

---

## Proration in Schedules

### Schedule-Level Proration

Controls proration when you update the schedule (affecting the current phase).

```typescript
await stripe.subscriptionSchedules.update('sub_sched_xxx', {
  proration_behavior: 'create_prorations', // or 'none', 'always_invoice'
  phases: [/* ... */],
});
```

### Phase-Level Proration

Controls proration during phase transitions.

```typescript
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  phases: [
    {
      items: [{ price: 'price_starter' }],
      duration: { value: 3, unit: 'month' },
      proration_behavior: 'create_prorations', // prorate when transitioning away
    },
    {
      items: [{ price: 'price_pro' }],
      proration_behavior: 'none', // no proration entering this phase
    },
  ],
});
```

---

## End Behavior

What happens when the final phase completes.

### `release` (Default)

The subscription continues as a standalone subscription (no longer managed by the schedule).

```typescript
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  end_behavior: 'release',
  phases: [
    {
      items: [{ price: 'price_intro' }],
      duration: { value: 3, unit: 'month' },
    },
    {
      items: [{ price: 'price_standard' }],
      iterations: 1, // one billing cycle
    },
  ],
});
// After final phase: subscription continues at price_standard, unmanaged
```

### `cancel`

The subscription is automatically canceled when the final phase ends.

```typescript
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  end_behavior: 'cancel',
  phases: [
    {
      items: [{ price: 'price_seasonal' }],
      duration: { value: 3, unit: 'month' },
    },
  ],
});
// After 3 months: subscription canceled automatically
```

---

## Releasing a Schedule

Detach the schedule from the subscription without canceling it.

```typescript
// Release: subscription continues, schedule is removed
const released = await stripe.subscriptionSchedules.release('sub_sched_xxx');
// Subscription continues at current phase's configuration
// Future phases are discarded
```

---

## Canceling a Schedule

Cancel both the schedule and its subscription.

```typescript
// Cancel: both schedule and subscription are canceled
const canceled = await stripe.subscriptionSchedules.cancel('sub_sched_xxx');
// Subscription is immediately canceled
// Schedule status becomes 'canceled'
```

---

## Invoice Previews

Preview upcoming invoices for a schedule.

### Preview Existing Schedule

```typescript
const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  schedule: 'sub_sched_xxx',
});

console.log(`Next invoice: $${(preview.amount_due / 100).toFixed(2)}`);
for (const line of preview.lines.data) {
  console.log(`  ${line.description}: $${(line.amount / 100).toFixed(2)}`);
}
```

### Preview a New Schedule (Before Creating)

```typescript
const now = Math.floor(Date.now() / 1000);

const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  schedule_details: {
    end_behavior: 'release',
    phases: [
      {
        items: [{ price: 'price_starter' }],
        start_date: now,
        end_date: now + 90 * 86400,
      },
      {
        items: [{ price: 'price_pro' }],
        start_date: now + 90 * 86400,
      },
    ],
  },
});
```

---

## Backdating

Create schedules with phases that started in the past.

```typescript
const pastDate = Math.floor(Date.now() / 1000) - 30 * 86400; // 30 days ago
const now = Math.floor(Date.now() / 1000);

const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: pastDate,
  phases: [
    {
      items: [{ price: 'price_starter' }],
      start_date: pastDate,
      end_date: now,
    },
    {
      items: [{ price: 'price_pro' }],
      start_date: now,
      // ongoing
    },
  ],
});
// First phase covers the past 30 days (may generate a retroactive invoice)
// Second phase starts now
```

---

## Migrating Existing Subscriptions

### Single Subscription to Schedule

```typescript
async function migrateToSchedule(subscriptionId: string, futurePriceId: string) {
  // Wrap existing subscription in a schedule
  const schedule = await stripe.subscriptionSchedules.create({
    from_subscription: subscriptionId,
  });

  // Get current phase details
  const currentPhase = schedule.phases[0];

  // Add future price change
  await stripe.subscriptionSchedules.update(schedule.id, {
    end_behavior: 'release',
    phases: [
      {
        // Keep current plan until period end
        items: currentPhase.items.map((item) => ({
          price: typeof item.price === 'string' ? item.price : item.price.id,
          quantity: item.quantity,
        })),
        start_date: currentPhase.start_date,
        end_date: currentPhase.end_date,
      },
      {
        // Switch to new plan
        items: [{ price: futurePriceId }],
      },
    ],
  });

  return schedule;
}
```

### Batch Price Migration with Schedules

```typescript
async function batchPriceMigration(
  oldPriceId: string,
  newPriceId: string,
  effectiveDate: number,
) {
  const subscriptions = await stripe.subscriptions.list({
    price: oldPriceId,
    limit: 100,
  });

  const results = [];

  for (const sub of subscriptions.data) {
    try {
      // Wrap in schedule
      const schedule = await stripe.subscriptionSchedules.create({
        from_subscription: sub.id,
      });

      const currentPhase = schedule.phases[0];

      // Schedule price change at effective date
      await stripe.subscriptionSchedules.update(schedule.id, {
        end_behavior: 'release',
        phases: [
          {
            items: currentPhase.items.map((item) => ({
              price: typeof item.price === 'string' ? item.price : item.price.id,
              quantity: item.quantity,
            })),
            start_date: currentPhase.start_date,
            end_date: effectiveDate,
          },
          {
            items: [{ price: newPriceId }],
          },
        ],
      });

      results.push({ subscriptionId: sub.id, status: 'scheduled', scheduleId: schedule.id });
    } catch (error) {
      results.push({ subscriptionId: sub.id, status: 'failed', error: (error as Error).message });
    }
  }

  return results;
}

// Usage: migrate all users from old price to new price on March 1
await batchPriceMigration(
  'price_old',
  'price_new',
  Math.floor(new Date('2025-03-01').getTime() / 1000),
);
```

---

## Metadata in Phases

Phase metadata is applied to the subscription when the phase becomes active.

```typescript
const schedule = await stripe.subscriptionSchedules.create({
  customer: 'cus_xxx',
  start_date: 'now',
  phases: [
    {
      items: [{ price: 'price_starter' }],
      duration: { value: 3, unit: 'month' },
      metadata: {
        plan_tier: 'starter',
        onboarding: 'true',
      },
    },
    {
      items: [{ price: 'price_pro' }],
      metadata: {
        plan_tier: 'pro',
        onboarding: '', // empty string removes key from subscription
      },
    },
  ],
});
// When phase 1 is active: subscription.metadata = { plan_tier: 'starter', onboarding: 'true' }
// When phase 2 is active: subscription.metadata = { plan_tier: 'pro' } (onboarding removed)
```

**Note:** Non-billing metadata changes do not trigger proration.

---

## Webhook Events

| Event | When |
|-------|------|
| `subscription_schedule.created` | Schedule created |
| `subscription_schedule.updated` | Schedule phases or settings modified |
| `subscription_schedule.released` | Schedule released (subscription continues independently) |
| `subscription_schedule.canceled` | Schedule and subscription canceled |
| `subscription_schedule.completed` | Final phase completed |
| `subscription_schedule.aborted` | Schedule aborted due to error |
| `subscription_schedule.expiring` | Schedule will expire in 7 days |

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'subscription_schedule.completed': {
      const schedule = event.data.object;
      console.log(`Schedule ${schedule.id} completed`);
      console.log(`End behavior: ${schedule.end_behavior}`);

      if (schedule.end_behavior === 'release') {
        // Subscription continues independently
        console.log(`Subscription ${schedule.subscription} released`);
        // Clean up: remove schedule ID from your database
      }
      break;
    }

    case 'subscription_schedule.expiring': {
      const schedule = event.data.object;
      // Schedule will complete in 7 days
      // Opportunity to extend or modify
      console.log(`Schedule ${schedule.id} expiring in 7 days`);
      break;
    }

    case 'subscription_schedule.released': {
      const schedule = event.data.object;
      // Schedule detached from subscription
      // Discard the schedule ID in your system
      break;
    }
  }

  res.json({ received: true });
});
```

---

## Common Pitfalls

1. **Must pass ALL current and future phases when updating.** When calling `subscriptionSchedules.update`, any phase you omit is deleted. Always include all phases you want to keep.

2. **Maximum 10 phases.** You cannot have more than 10 current or future phases per schedule. Past phases do not count toward this limit but cannot be modified.

3. **Use the Subscription Schedule API when a schedule is attached.** If a subscription has an attached schedule, modify it through the schedule API, not the subscriptions API. Direct subscription modifications may cause unexpected phase splitting.

4. **First invoice is not immediately finalized.** When using `charge_automatically`, the first invoice of a schedule starts as `draft` and is finalized approximately 1 hour later. This is different from regular subscriptions.

5. **`from_subscription` creates a single-phase schedule.** When wrapping an existing subscription, the schedule has one phase matching the current subscription state. You must update the schedule to add future phases.

6. **Store schedule IDs alongside subscription IDs.** You need the schedule ID to manage the subscription while a schedule is attached. When a schedule is released, discard the schedule ID.

7. **Phase attribute inheritance.** Phase-level settings (billing_thresholds, collection_method, default_payment_method, invoice_settings) override schedule-level defaults only for that phase. Other phases revert to schedule defaults.

8. **Dashboard limitations.** The Stripe Dashboard does not support all schedule features (metadata, currencies, Connect parameters). Use the API for full control.

9. **Cannot modify past phases.** Only current and future phases can be updated. Past phases are read-only and preserved for historical reference.

10. **`end_date: 'now'` on current phase is irreversible.** Once you end the current phase, the next phase activates immediately. There is no undo. Always preview the impact before ending a phase early.
