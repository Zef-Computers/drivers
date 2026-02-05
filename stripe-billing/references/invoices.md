# Invoices

Complete guide to Stripe invoice lifecycle, customization, manual invoicing, and payment collection.

## Table of Contents

- [Overview](#overview)
- [Invoice Lifecycle](#invoice-lifecycle)
- [Invoice Statuses](#invoice-statuses)
- [Creating Invoices](#creating-invoices)
  - [Automatic (Subscription-Generated)](#automatic-subscription-generated)
  - [Manual / One-Off Invoices](#manual--one-off-invoices)
- [Invoice Items](#invoice-items)
- [Custom Fields and Branding](#custom-fields-and-branding)
- [Collection Methods](#collection-methods)
- [Hosted Invoice Page](#hosted-invoice-page)
- [Invoice PDF](#invoice-pdf)
- [Finalizing Invoices](#finalizing-invoices)
- [Voiding Invoices](#voiding-invoices)
- [Marking as Uncollectible](#marking-as-uncollectible)
- [Out-of-Band Payments](#out-of-band-payments)
- [Upcoming Invoice Preview](#upcoming-invoice-preview)
- [Webhook Events](#webhook-events)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Invoices are statements of amounts owed by a customer. They track payment status from draft through paid or finalized. Stripe generates invoices automatically for subscriptions and supports manual/one-off invoices for custom billing.

Key concepts:
- Subscriptions automatically generate invoices each billing cycle
- Invoices can be charged automatically or sent for manual payment
- Each invoice has a hosted page, downloadable PDF, and unique number
- Minimum charge thresholds exist (amounts below minimum auto-transition to `paid`)

---

## Invoice Lifecycle

```
  ┌─────────┐     finalize      ┌────────┐     payment      ┌────────┐
  │  draft  │ ──────────────>   │  open  │ ──────────────>   │  paid  │
  └─────────┘                   └────────┘                   └────────┘
       │                            │
       │ delete                     ├── void ──────> ┌────────────┐
       v                            │                │   void     │
   (removed)                        │                └────────────┘
                                    │
                                    └── mark ──────> ┌────────────────┐
                                        uncollectible│ uncollectible  │
                                                     └────────────────┘
```

### Timeline

1. **Draft** - Invoice created, fully editable. For subscription invoices with `charge_automatically`, this phase lasts approximately 1 hour before auto-finalization.
2. **Open** - Invoice finalized, awaiting payment. Limited editing (memo, metadata only).
3. **Terminal** - One of: `paid`, `void`, or `uncollectible`.

---

## Invoice Statuses

| Status | Description | Editable? | Reversible? |
|--------|-------------|-----------|-------------|
| `draft` | Not yet finalized, can be fully edited or deleted | Yes (all fields) | Can be deleted |
| `open` | Finalized, awaiting payment | Limited (memo, metadata) | Can be voided |
| `paid` | Payment succeeded | No | Can unapply payments |
| `void` | Canceled, maintains audit trail | No | No |
| `uncollectible` | Written off as bad debt | No | Can transition back to open |

---

## Creating Invoices

### Automatic (Subscription-Generated)

Subscriptions automatically create invoices. No manual action needed.

```typescript
// When you create a subscription, Stripe auto-generates invoices
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_xxx' }],
  // collection_method defaults to 'charge_automatically'
});

// Access the latest invoice
const invoice = await stripe.invoices.retrieve(
  subscription.latest_invoice as string,
  { expand: ['payment_intent'] }
);
```

### Manual / One-Off Invoices

Create invoices outside of subscriptions for custom billing.

```typescript
// Step 1: Create invoice items (line items)
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 5000, // $50
  currency: 'usd',
  description: 'Consulting - 2 hours',
});

await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 2500, // $25
  currency: 'usd',
  description: 'Design review',
});

// Step 2: Create the invoice (pulls in pending invoice items)
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  collection_method: 'send_invoice',
  days_until_due: 30,
  auto_advance: true,
  description: 'January 2025 Services',
});

// Step 3: Finalize and send
const finalizedInvoice = await stripe.invoices.finalizeInvoice(invoice.id);
await stripe.invoices.sendInvoice(finalizedInvoice.id);
```

### One-Off Invoice with Inline Items

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  collection_method: 'charge_automatically',
  auto_advance: true,
  pending_invoice_items_behavior: 'exclude', // don't include pending items
});

// Add items directly to the invoice
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id, // attach to specific invoice
  price: 'price_one_time_xxx',
  quantity: 3,
});

await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: invoice.id,
  amount: 1500,
  currency: 'usd',
  description: 'Overage charges',
});

// Finalize to trigger payment
await stripe.invoices.finalizeInvoice(invoice.id);
```

---

## Invoice Items

### Price-Based Items

```typescript
// Using an existing Price object
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  price: 'price_xxx',
  quantity: 2,
});
```

### Amount-Based Items

```typescript
// Custom amount without a Price
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: 7500, // $75
  currency: 'usd',
  description: 'Premium support - March 2025',
});
```

### Negative Items (Credits)

```typescript
// Apply a credit/discount
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  amount: -1000, // -$10 credit
  currency: 'usd',
  description: 'Service credit - downtime compensation',
});
```

### List Pending Items

```typescript
// View pending invoice items (not yet attached to an invoice)
const pendingItems = await stripe.invoiceItems.list({
  customer: 'cus_xxx',
  pending: true,
});
```

---

## Custom Fields and Branding

### Custom Fields on Invoice

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  custom_fields: [
    { name: 'Purchase Order', value: 'PO-12345' },
    { name: 'Project', value: 'Website Redesign' },
    { name: 'Department', value: 'Marketing' },
    // Maximum 4 custom fields
  ],
  footer: 'Thank you for your business! Payment terms: Net 30.',
  description: 'Monthly consulting services for Q1 2025',
});
```

### Invoice Rendering Options

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  rendering: {
    amount_tax_display: 'include_inclusive_tax', // or 'exclude_tax'
    pdf: {
      page_size: 'letter', // 'letter' | 'a4' | 'auto'
    },
  },
});
```

### Invoice Numbering

```typescript
// Custom invoice number (max 26 characters)
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  number: 'INV-2025-0042',
});
// If omitted, Stripe auto-assigns sequential numbers
```

---

## Collection Methods

### Charge Automatically

Stripe charges the customer's saved payment method when the invoice is finalized.

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  collection_method: 'charge_automatically', // default
  auto_advance: true, // auto-finalize draft after ~1 hour
});
```

### Send Invoice

Customer receives the invoice and pays via the hosted invoice page.

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  collection_method: 'send_invoice',
  days_until_due: 30, // required for send_invoice
  auto_advance: true,
});

// After finalizing:
await stripe.invoices.finalizeInvoice(invoice.id);
await stripe.invoices.sendInvoice(invoice.id);
// Customer receives email with link to hosted invoice page
```

### Payment Settings

```typescript
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  collection_method: 'charge_automatically',
  payment_settings: {
    payment_method_types: ['card', 'us_bank_account', 'sepa_debit'],
    default_mandate: 'mandate_xxx', // for bank debit mandates
    payment_method_options: {
      card: {
        request_three_d_secure: 'automatic',
      },
      us_bank_account: {
        financial_connections: {
          permissions: ['payment_method'],
        },
      },
    },
  },
});
```

---

## Hosted Invoice Page

Every invoice has a Stripe-hosted page where customers can view and pay.

```typescript
const invoice = await stripe.invoices.retrieve('in_xxx');

// The hosted page URL
console.log(invoice.hosted_invoice_url);
// https://invoice.stripe.com/i/acct_xxx/in_xxx/...

// Even voided invoices show the hosted page with status messaging
```

### Redirect to Invoice Page

```typescript
// Server endpoint to redirect customer to their latest invoice
app.get('/invoice/:invoiceId', async (req, res) => {
  const invoice = await stripe.invoices.retrieve(req.params.invoiceId);

  if (invoice.hosted_invoice_url) {
    res.redirect(invoice.hosted_invoice_url);
  } else {
    res.status(404).send('Invoice not found');
  }
});
```

---

## Invoice PDF

```typescript
const invoice = await stripe.invoices.retrieve('in_xxx');

// PDF download URL (available after finalization)
console.log(invoice.invoice_pdf);
// https://pay.stripe.com/invoice/acct_xxx/in_xxx/.../pdf

// The PDF reflects custom fields, footer, line items, and branding
```

---

## Finalizing Invoices

Transitions an invoice from `draft` to `open`. After finalization, the invoice is mostly immutable.

```typescript
// Manual finalization
const invoice = await stripe.invoices.finalizeInvoice('in_xxx', {
  auto_advance: true, // attempt payment after finalization
});
```

### Scheduled Finalization

```typescript
// Auto-finalize at a specific time
const invoice = await stripe.invoices.create({
  customer: 'cus_xxx',
  automatically_finalizes_at: Math.floor(Date.now() / 1000) + 7 * 86400, // 7 days from now
});
```

### Editing Before Finalization

```typescript
// While draft, you can update most fields
await stripe.invoices.update('in_xxx', {
  description: 'Updated description',
  footer: 'Updated footer',
  custom_fields: [{ name: 'PO', value: 'PO-99999' }],
  metadata: { project: 'alpha' },
  days_until_due: 45,
});

// Add more line items
await stripe.invoiceItems.create({
  customer: 'cus_xxx',
  invoice: 'in_xxx',
  amount: 3000,
  currency: 'usd',
  description: 'Additional services',
});

// Remove a line item
await stripe.invoiceItems.del('ii_xxx');
```

### Editing After Finalization (Limited)

```typescript
// After finalization, only these fields can be updated:
await stripe.invoices.update('in_xxx', {
  description: 'Updated memo',
  metadata: { note: 'Customer requested extension' },
  // custom_fields, footer, etc. cannot be changed
});
```

---

## Voiding Invoices

Cancel an invoice while maintaining the audit trail.

```typescript
const voidedInvoice = await stripe.invoices.voidInvoice('in_xxx');
// Status becomes 'void'
// Invoice number is preserved for record-keeping
// Hosted invoice page still accessible (shows void status)
// Webhook: invoice.voided
```

---

## Marking as Uncollectible

Write off an invoice as bad debt.

```typescript
const uncollectible = await stripe.invoices.markUncollectible('in_xxx');
// Status becomes 'uncollectible'
// Stops active collection attempts
// Useful for bad debt accounting
// Webhook: invoice.marked_uncollectible
```

---

## Out-of-Band Payments

Record payments received outside of Stripe (check, wire, cash).

```typescript
// Mark invoice as paid via out-of-band payment
await stripe.invoices.pay('in_xxx', {
  paid_out_of_band: true,
});
// Status becomes 'paid'
// No actual charge through Stripe
// Webhook: invoice.paid
```

---

## Upcoming Invoice Preview

Preview what the next invoice will look like without creating one.

### Current Subscription Invoice

```typescript
const upcoming = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
});

console.log(`Next invoice amount: $${(upcoming.amount_due / 100).toFixed(2)}`);
console.log(`Billing date: ${new Date(upcoming.period_end * 1000).toISOString()}`);

for (const line of upcoming.lines.data) {
  console.log(`  ${line.description}: $${(line.amount / 100).toFixed(2)}`);
}
```

### Preview Subscription Changes (Before Applying)

```typescript
// Preview what an upgrade would cost
const preview = await stripe.invoices.retrieveUpcoming({
  customer: 'cus_xxx',
  subscription: 'sub_xxx',
  subscription_items: [{
    id: 'si_xxx',
    price: 'price_new_xxx', // new price
  }],
  subscription_proration_behavior: 'create_prorations',
  subscription_proration_date: Math.floor(Date.now() / 1000),
});

// Show proration details
const prorationItems = preview.lines.data.filter(
  (line) => line.proration
);

for (const item of prorationItems) {
  console.log(`${item.description}: $${(item.amount / 100).toFixed(2)}`);
}
console.log(`Total due now: $${(preview.amount_due / 100).toFixed(2)}`);
```

---

## Webhook Events

### Invoice Event Reference

| Event | When | Action |
|-------|------|--------|
| `invoice.created` | New invoice created (draft) | Log, prepare for customization |
| `invoice.updated` | Invoice fields changed | Update internal records |
| `invoice.finalized` | Draft finalized to open | Ready for payment |
| `invoice.sent` | Invoice emailed to customer | Log delivery |
| `invoice.upcoming` | ~3 days before next auto-invoice | Preview, notify customer |
| `invoice.paid` | Payment succeeded | Confirm access, send receipt |
| `invoice.payment_succeeded` | Payment intent succeeded | Same as `invoice.paid` for most cases |
| `invoice.payment_failed` | Payment attempt failed | Notify customer, trigger dunning |
| `invoice.payment_action_required` | 3DS or action needed | Prompt customer to authenticate |
| `invoice.voided` | Invoice voided | Update records |
| `invoice.marked_uncollectible` | Marked as bad debt | Accounting adjustment |
| `invoice.deleted` | Draft invoice deleted | Clean up references |

### Webhook Handler Example

```typescript
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(
    req.body,
    req.headers['stripe-signature']!,
    process.env.STRIPE_WEBHOOK_SECRET!,
  );

  switch (event.type) {
    case 'invoice.paid': {
      const invoice = event.data.object;
      await recordPayment({
        invoiceId: invoice.id,
        customerId: invoice.customer as string,
        amount: invoice.amount_paid,
        paidAt: new Date(invoice.status_transitions.paid_at! * 1000),
      });
      break;
    }

    case 'invoice.payment_failed': {
      const invoice = event.data.object;
      const attemptCount = invoice.attempt_count;
      const nextAttempt = invoice.next_payment_attempt;

      await notifyPaymentFailed({
        customerId: invoice.customer as string,
        invoiceId: invoice.id,
        amount: invoice.amount_due,
        attemptCount,
        nextAttemptAt: nextAttempt ? new Date(nextAttempt * 1000) : null,
      });
      break;
    }

    case 'invoice.payment_action_required': {
      const invoice = event.data.object;
      // Customer needs to authenticate (3DS)
      await sendAuthenticationEmail({
        customerId: invoice.customer as string,
        hostedUrl: invoice.hosted_invoice_url,
      });
      break;
    }

    case 'invoice.upcoming': {
      const invoice = event.data.object;
      // Preview upcoming charge, allow customer to review
      await sendUpcomingInvoiceNotice({
        customerId: invoice.customer as string,
        amount: invoice.amount_due,
        periodEnd: invoice.period_end,
      });
      break;
    }
  }

  res.json({ received: true });
});
```

---

## Common Pitfalls

1. **Subscription invoices auto-finalize in ~1 hour.** For `charge_automatically` subscriptions, the draft invoice finalizes and charges within approximately 1 hour. If you need to modify the invoice (add items, change amounts), you must do so within this window.

2. **`send_invoice` requires `days_until_due`.** When using `collection_method: 'send_invoice'`, you must specify `days_until_due`. Without it, the API returns an error.

3. **Pending invoice items are pulled into the next invoice.** Any `invoiceItems` created without specifying an `invoice` parameter become "pending" and are automatically included in the customer's next invoice. Use `pending_invoice_items_behavior: 'exclude'` on the invoice to prevent this.

4. **Voiding is not deleting.** Voided invoices retain their invoice number and are visible for audit purposes. Only `draft` invoices can be deleted. Once finalized, void is the only option to cancel.

5. **`paid` status is terminal.** Once an invoice is `paid`, its status cannot change. If you need to reverse a charge, create a credit note or refund the payment intent separately.

6. **Invoice amounts below minimums.** Stripe has minimum charge amounts per currency (e.g., $0.50 USD). Invoices below this minimum automatically transition to `paid` and debit the customer's credit balance instead.

7. **Expanding nested objects.** Invoice objects contain IDs by default. Use `expand` to get full objects: `expand: ['payment_intent', 'subscription', 'customer']`.

8. **Auto-advance controls finalization timing.** Setting `auto_advance: false` keeps the invoice in `draft` indefinitely until you manually finalize it. This is useful for invoices that need human review.

9. **First subscription invoice editing window.** For `send_invoice` subscriptions, you can update the first invoice within 1 hour. For `charge_automatically`, the first invoice is finalized and charged immediately, leaving no editing window.

10. **Multi-currency invoices.** Each invoice can only have one currency. If a customer has invoice items in different currencies, they go on separate invoices.
