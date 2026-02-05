# Stripe Refunds Reference

Comprehensive guide to processing refunds: full, partial, by payment method, failures, lifecycle, metadata, and edge cases.

---

## Table of Contents

- [Refund Object Overview](#refund-object-overview)
- [Full Refunds](#full-refunds)
- [Partial Refunds](#partial-refunds)
- [Refund Reasons](#refund-reasons)
- [Refund by Payment Method](#refund-by-payment-method)
- [Refund Failures](#refund-failures)
- [Refund to Expired Card](#refund-to-expired-card)
- [Refund Cancellation](#refund-cancellation)
- [Reversals vs Refunds](#reversals-vs-refunds)
- [Refund Reference Numbers](#refund-reference-numbers)
- [Metadata on Refunds](#metadata-on-refunds)
- [Balance Requirements](#balance-requirements)
- [Email Notifications](#email-notifications)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Refund Object Overview

```typescript
// Refund object shape (key fields)
interface Refund {
  id: string;                      // "re_1ABC..."
  object: "refund";
  amount: number;                  // Amount refunded in smallest currency unit
  currency: string;                // "usd", "eur", etc.
  charge: string;                  // Charge ID this refund is against
  payment_intent: string | null;   // PaymentIntent ID (if applicable)
  status: "succeeded" | "pending" | "failed" | "canceled";
  reason: "duplicate" | "fraudulent" | "requested_by_customer" | null;
  receipt_number: string | null;
  metadata: Record<string, string>;
  created: number;                 // Unix timestamp
  failure_balance_transaction: string | null;
  failure_reason: string | null;
  destination_details: {
    card?: {
      reference: string;
      reference_status: "available" | "pending" | "unavailable";
      reference_type: "acquirer_reference_number" | "system_trace_audit_number";
      type: "refund" | "reversal";
    };
  };
}
```

### Refund Statuses

| Status | Description |
|--------|-------------|
| `succeeded` | Refund successfully processed and sent to customer |
| `pending` | Refund is being processed (common for non-card methods) |
| `failed` | Refund could not be processed (see failure reasons) |
| `canceled` | Refund was canceled before reaching the customer |

### Charge Refund Statuses

The parent Charge object reflects refunds with these statuses:

| Charge Status | Meaning |
|---------------|---------|
| `refunded` | Fully refunded |
| `partially_refunded` | One or more partial refunds issued |

---

## Full Refunds

A full refund returns the entire charge amount to the customer.

```typescript
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Full refund via PaymentIntent
const refund = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  reason: "requested_by_customer",
  metadata: {
    order_id: "order_789",
    refund_ticket: "ticket_456",
  },
});

console.log(refund.id);     // "re_1XYZ..."
console.log(refund.status); // "succeeded"
console.log(refund.amount); // Full charge amount
```

```typescript
// Full refund via Charge ID (legacy approach)
const refund = await stripe.refunds.create({
  charge: "ch_1ABC123def456",
});
```

---

## Partial Refunds

Partial refunds return a specified amount less than the total charge. Multiple partial refunds can be issued against a single charge, but the total of all refunds cannot exceed the original charge amount.

```typescript
// Partial refund of $5.00 on a $20.00 charge
const partialRefund = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  amount: 500,  // $5.00 in cents
  reason: "requested_by_customer",
  metadata: {
    item_returned: "item_sku_123",
    partial_reason: "single_item_return",
  },
});

console.log(partialRefund.amount); // 500
```

```typescript
// Multiple partial refunds on the same charge
const refund1 = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  amount: 500,  // $5.00
});

const refund2 = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  amount: 300,  // $3.00
});

// Total refunded: $8.00 out of original charge
// Further refunds allowed up to remaining amount
```

### Listing Refunds for a Charge

```typescript
// List all refunds for a specific PaymentIntent
const refunds = await stripe.refunds.list({
  payment_intent: "pi_1ABC123def456",
  limit: 100,
});

let totalRefunded = 0;
for (const refund of refunds.data) {
  totalRefunded += refund.amount;
  console.log(`${refund.id}: ${refund.amount} (${refund.status})`);
}
console.log(`Total refunded: ${totalRefunded}`);
```

---

## Refund Reasons

Stripe supports three refund reasons. Providing a reason helps with analytics and dispute prevention.

| Reason | Description | Use Case |
|--------|-------------|----------|
| `duplicate` | Charge was a duplicate | Customer charged twice for same item |
| `fraudulent` | Charge was fraudulent | Suspected unauthorized use of card |
| `requested_by_customer` | Customer requested refund | Return, cancellation, dissatisfaction |

```typescript
// Refund with reason
const refund = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  reason: "duplicate",
  metadata: {
    duplicate_of: "pi_1ORIGINAL_def456",
  },
});
```

**Important**: Setting `reason: "fraudulent"` adds the card fingerprint and customer email to your Radar block lists. Only use this for confirmed fraud.

---

## Refund by Payment Method

Refund timing and behavior varies significantly by payment method.

### Card Refunds

- **Processing time**: 5-10 business days to appear on customer's statement
- **Reversal optimization**: If issued shortly after the charge, may appear as a reversal (the original charge drops from the statement instead of a separate refund credit)
- **No processing fee refund**: Stripe fees from the original charge are not returned (except for reversals where no fee was charged)

```typescript
// Card refund - standard flow
const cardRefund = await stripe.refunds.create({
  payment_intent: "pi_card_charge_123",
});
// Customer sees credit in 5-10 business days
```

### ACH Debit Refunds

- **Processing time**: 3-5 business days
- **Timing varies by bank**: Each bank has different settlement cycles
- **Closed account risk**: If the customer's bank account was closed, the refund may fail

```typescript
// ACH refund
const achRefund = await stripe.refunds.create({
  payment_intent: "pi_ach_charge_123",
});
// Status may remain "pending" longer than card refunds
```

### SEPA Direct Debit Refunds

- **Processing time**: Up to 8 business weeks for the customer to see funds
- **Reversal window**: SEPA has a longer chargeback window

```typescript
// SEPA refund
const sepaRefund = await stripe.refunds.create({
  payment_intent: "pi_sepa_charge_123",
});
// Refund timeline is significantly longer than cards
```

### Bank Transfer Refunds

- **Customer info required**: Stripe collects banking information from the customer before processing
- **Cancelable while pending**: Can be canceled while waiting for customer banking info

```typescript
// Bank transfer refund - may require customer banking info
const bankTransferRefund = await stripe.refunds.create({
  payment_intent: "pi_bank_transfer_123",
});

// Check destination details for reference numbers
if (bankTransferRefund.destination_details) {
  console.log(bankTransferRefund.destination_details);
}
```

### Timing Summary

| Payment Method | Typical Customer-Visible Time |
|----------------|------------------------------|
| Card (reversal) | 1-3 business days |
| Card (refund) | 5-10 business days |
| ACH Debit | 3-5 business days |
| SEPA Direct Debit | Up to 8 weeks |
| iDEAL | 5-10 business days |
| Bancontact | 5-10 business days |

---

## Refund Failures

Refunds can fail for several reasons. When they do, the amount is returned to your Stripe balance.

### Failure Reasons

| Failure Reason | Description |
|----------------|-------------|
| `charge_for_pending_refund_disputed` | Customer disputed the charge while refund was pending |
| `declined` | Customer's bank declined the refund |
| `expired_or_canceled_card` | Card has expired or been canceled (rare - usually handled by issuer) |
| `insufficient_funds` | Your Stripe balance was insufficient (non-card payment methods) |
| `lost_or_stolen_card` | Card was reported lost or stolen |
| `merchant_request` | You canceled the refund |
| `unknown` | Unspecified failure reason |

### Handling Refund Failures

```typescript
// Webhook handler for refund failures
async function handleRefundFailed(event: Stripe.Event) {
  const refund = event.data.object as Stripe.Refund;

  console.error(`Refund ${refund.id} failed:`, {
    failureReason: refund.failure_reason,
    amount: refund.amount,
    currency: refund.currency,
    charge: refund.charge,
  });

  // The failed refund amount is returned to your balance
  // via the failure_balance_transaction
  if (refund.failure_balance_transaction) {
    const bt = await stripe.balanceTransactions.retrieve(
      refund.failure_balance_transaction
    );
    console.log("Amount returned to balance:", bt.amount);
  }

  switch (refund.failure_reason) {
    case "expired_or_canceled_card":
      // Usually the issuer handles routing to new card
      // But if it fails, consider alternative refund method
      await issueAlternativeRefund(refund);
      break;
    case "insufficient_funds":
      // Top up balance and retry
      await scheduleRefundRetry(refund);
      break;
    case "charge_for_pending_refund_disputed":
      // Dispute takes precedence - handle via dispute flow
      console.log("Customer filed dispute, refund superseded");
      break;
    default:
      await escalateToSupport(refund);
  }
}
```

### Failure Timeline

Failed refunds can take up to 30 days from the post date to return funds to your Stripe balance.

---

## Refund to Expired Card

When a refund is issued to a card that has since expired or been replaced:

- The customer's card issuer typically routes the refund to the replacement card
- This happens automatically; no action needed from you
- In rare cases, the issuer may not be able to route, resulting in a failed refund
- The customer should contact their bank if they do not see the refund

```typescript
// No special handling needed - Stripe sends the refund to the card on file
// The issuer handles routing to replacement cards
const refund = await stripe.refunds.create({
  payment_intent: "pi_with_expired_card_123",
  // Works even if the card has expired since the original charge
});
```

---

## Refund Cancellation

Card refunds support cancellation for a short window before processing.

```typescript
// Cancel a refund (only works for card refunds in a short window)
try {
  const canceledRefund = await stripe.refunds.cancel("re_1ABC123def456");
  console.log(canceledRefund.status); // "canceled"
} catch (error) {
  // Refund may already be processed and no longer cancelable
  console.error("Cannot cancel refund:", error.message);
}
```

### Cancelable States

- Bank transfer refunds can be canceled while collecting customer banking info
- Card refunds have a very short cancellation window
- Once a refund transitions to `succeeded`, it cannot be canceled

---

## Reversals vs Refunds

When a refund is issued shortly after the original charge (before the charge has settled), Stripe may process it as a **reversal** instead of a separate refund.

### Key Differences

| Aspect | Refund | Reversal |
|--------|--------|----------|
| Customer sees | Separate credit on statement | Original charge disappears |
| Fees | Stripe fees NOT returned | No fees charged (or fees returned) |
| Timeline | 5-10 business days | Usually faster |
| Reference number | ARN/STAN generated | No reference number available |

```typescript
// Check if a refund was processed as a reversal
const refund = await stripe.refunds.retrieve("re_1ABC123def456");

if (refund.destination_details?.card?.type === "reversal") {
  console.log("Processed as reversal - original charge will drop from statement");
} else {
  console.log("Processed as refund - credit will appear separately");
}
```

**Tip for IC+ users**: Reversals may result in lower network costs compared to refunds.

---

## Refund Reference Numbers

Reference numbers help customers trace refunds with their bank.

### Types

| Type | Full Name | Description |
|------|-----------|-------------|
| ARN | Acquirer Reference Number | Standard card network reference |
| STAN | System Trace Audit Number | Alternative card reference |
| RRN | Retrieval Reference Number | Alternative card reference |

### Availability

- Available up to **7 business days** after initiating the refund
- Not available for reversals (since the original charge is removed)
- Check `destination_details.card.reference_status` for availability

```typescript
// Retrieve refund reference number
const refund = await stripe.refunds.retrieve("re_1ABC123def456");

const cardDetails = refund.destination_details?.card;
if (cardDetails) {
  console.log("Reference type:", cardDetails.reference_type);
  console.log("Reference status:", cardDetails.reference_status);

  if (cardDetails.reference_status === "available") {
    console.log("Reference number:", cardDetails.reference);
    // Provide this to the customer for bank inquiries
  } else if (cardDetails.reference_status === "pending") {
    // Check again later (up to 7 business days)
    console.log("Reference number not yet available");
  }
}
```

---

## Metadata on Refunds

Metadata helps track refund context for reconciliation and audit trails.

```typescript
// Create refund with rich metadata
const refund = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
  amount: 1500,
  reason: "requested_by_customer",
  metadata: {
    order_id: "order_789",
    return_id: "return_456",
    return_reason: "wrong_size",
    agent_id: "support_agent_42",
    ticket_id: "zendesk_12345",
    refund_policy: "30_day_return",
  },
});

// Update metadata after creation
await stripe.refunds.update("re_1ABC123def456", {
  metadata: {
    return_tracking: "1Z999AA1012345678",
    item_received: "true",
  },
});
```

---

## Balance Requirements

Refunds are drawn from your available Stripe balance (excluding pending amounts).

### Insufficient Balance Behavior

| Payment Method | Behavior When Insufficient Balance |
|----------------|-----------------------------------|
| Card | Refund held as `pending` until balance is sufficient |
| Non-card (ACH, SEPA, etc.) | Refund fails immediately |

### Resolving Negative Balance

```typescript
// Check your balance before issuing large refunds
const balance = await stripe.balance.retrieve();
const availableUsd = balance.available.find((b) => b.currency === "usd");

const refundAmount = 50000; // $500.00
if (availableUsd && availableUsd.amount >= refundAmount) {
  const refund = await stripe.refunds.create({
    payment_intent: "pi_1ABC123def456",
    amount: refundAmount,
  });
} else {
  console.log("Insufficient available balance for refund");
  console.log("Available:", availableUsd?.amount ?? 0);
  console.log("Needed:", refundAmount);
  // Options:
  // 1. Wait for pending payments to settle
  // 2. Top up via external bank transfer
  // 3. Process a smaller partial refund now
}
```

---

## Email Notifications

Stripe can automatically email customers about refunds when ALL of these conditions are met:

1. The original charge was created on a Customer object in your account
2. The Customer has an email address stored
3. "Email customers for refunds" is enabled in Dashboard email settings

```typescript
// Ensure customer has email for refund notifications
const customer = await stripe.customers.update("cus_1ABC123", {
  email: "customer@example.com",
});

// Customer will receive email notification when refund is processed
const refund = await stripe.refunds.create({
  payment_intent: "pi_1ABC123def456",
});
```

---

## Webhooks

| Event | Description |
|-------|-------------|
| `refund.created` | Refund has been initiated |
| `refund.updated` | Refund status, metadata, or details changed |
| `refund.failed` | Refund could not be processed |
| `charge.refunded` | Charge has been fully or partially refunded |
| `charge.refund.updated` | Refund on a charge was updated (incl. failures) |

### Comprehensive Webhook Handler

```typescript
async function handleRefundWebhook(event: Stripe.Event) {
  switch (event.type) {
    case "refund.created": {
      const refund = event.data.object as Stripe.Refund;
      console.log(`Refund ${refund.id} created for ${refund.amount}`);
      // Update your order management system
      await updateOrderStatus(refund.payment_intent!, "refund_initiated");
      break;
    }

    case "refund.updated": {
      const refund = event.data.object as Stripe.Refund;
      if (refund.status === "succeeded") {
        console.log(`Refund ${refund.id} succeeded`);
        await updateOrderStatus(refund.payment_intent!, "refunded");
      }
      break;
    }

    case "refund.failed": {
      const refund = event.data.object as Stripe.Refund;
      console.error(`Refund ${refund.id} failed: ${refund.failure_reason}`);
      await alertOperations({
        refundId: refund.id,
        amount: refund.amount,
        failureReason: refund.failure_reason,
      });
      break;
    }

    case "charge.refunded": {
      const charge = event.data.object as Stripe.Charge;
      if (charge.refunded) {
        console.log(`Charge ${charge.id} fully refunded`);
      } else {
        console.log(`Charge ${charge.id} partially refunded`);
        console.log(`Amount refunded: ${charge.amount_refunded}`);
      }
      break;
    }
  }
}
```

---

## Special Cases

### Uncaptured PaymentIntents

Charges in `requires_capture` status cannot be refunded. You must cancel the PaymentIntent instead.

```typescript
// Cannot refund an uncaptured charge - must cancel instead
try {
  await stripe.refunds.create({
    payment_intent: "pi_uncaptured_123",
  });
} catch (error) {
  // This will fail if the charge is uncaptured
  console.log("Cannot refund uncaptured charge, canceling instead");

  await stripe.paymentIntents.cancel("pi_uncaptured_123");
  // This releases the authorization hold on the customer's card
}
```

### Refunding a Disputed Charge

You cannot issue a standard refund while a dispute is open. The dispute process takes precedence.

```typescript
// Check for active disputes before refunding
const charge = await stripe.charges.retrieve("ch_1ABC123def456");

if (charge.disputed) {
  console.log("Cannot refund - active dispute. Accept the dispute instead.");
  // If you want to return funds, accept (do not challenge) the dispute
} else {
  const refund = await stripe.refunds.create({
    charge: "ch_1ABC123def456",
  });
}
```

---

## Common Pitfalls

1. **Refunding more than charged**: The total of all refunds on a charge cannot exceed the original charge amount. Stripe throws an error if you attempt this. Always check `charge.amount_refunded` before issuing additional partial refunds.

2. **Confusing pending vs available balance**: Refunds draw from your `available` balance only. A large pending balance does not help when processing refunds. For non-card methods, the refund fails immediately if balance is insufficient.

3. **Expecting instant customer visibility**: Card refunds take 5-10 business days to appear on the customer's statement. SEPA can take up to 8 weeks. Set customer expectations accordingly.

4. **Not providing refund reasons**: While optional, reasons (`duplicate`, `fraudulent`, `requested_by_customer`) help with Stripe analytics, dispute prevention, and Radar learning. Always provide a reason.

5. **Using `fraudulent` reason incorrectly**: Setting reason to `fraudulent` adds the card fingerprint and email to your Radar block lists. Only use for confirmed fraud, not for general refund requests.

6. **Ignoring refund.failed webhooks**: Refund failures return the amount to your balance but the customer has not received their money. You must handle this and find an alternative way to refund (e.g., store credit, manual bank transfer, retry after issue resolution).

7. **Attempting to refund uncaptured charges**: Use `paymentIntents.cancel()` instead of `refunds.create()` for uncaptured authorizations.

8. **Not checking for active disputes**: You cannot refund a charge that has an active dispute. Handle the dispute first (accept or challenge), then process the refund if needed.

9. **Reference number timing**: ARNs are not available immediately. They take up to 7 business days. Do not promise customers an immediate tracking number.

10. **Canceling refunds too late**: The cancellation window for card refunds is very short. For bank transfer refunds, cancellation is possible while collecting customer info. Once a refund succeeds, it cannot be reversed.
