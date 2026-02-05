# Stripe Disputes Reference

Comprehensive guide to handling disputes (chargebacks): lifecycle, evidence submission, compelling evidence by category, prevention strategies, Visa CE 3.0, early fraud warnings, and inquiries.

---

## Table of Contents

- [Dispute Object Overview](#dispute-object-overview)
- [Dispute Lifecycle](#dispute-lifecycle)
- [Early Fraud Warnings](#early-fraud-warnings)
- [Inquiries vs Disputes](#inquiries-vs-disputes)
- [Evidence Submission](#evidence-submission)
- [Evidence Fields Explained](#evidence-fields-explained)
- [Compelling Evidence by Dispute Reason](#compelling-evidence-by-dispute-reason)
- [Visa CE 3.0 (Compelling Evidence)](#visa-ce-30)
- [Prevention Strategies](#prevention-strategies)
- [Smart Disputes](#smart-disputes)
- [Dispute Fees](#dispute-fees)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Dispute Object Overview

```typescript
// Dispute object shape (key fields)
interface Dispute {
  id: string;                    // "dp_1ABC..."
  object: "dispute";
  amount: number;                // Disputed amount in smallest currency unit
  currency: string;
  charge: string;                // Charge ID
  payment_intent: string | null;
  status:
    | "warning_needs_response"   // Inquiry: needs your response
    | "warning_under_review"     // Inquiry: issuer reviewing
    | "warning_closed"           // Inquiry: resolved without escalation
    | "needs_response"           // Dispute: awaiting your evidence
    | "under_review"             // Dispute: issuer reviewing evidence
    | "won"                      // Dispute: resolved in your favor
    | "lost"                     // Dispute: resolved in customer's favor
    | "charge_refunded";         // Dispute: you accepted by refunding
  reason:
    | "fraudulent"
    | "product_not_received"
    | "product_unacceptable"
    | "duplicate"
    | "subscription_canceled"
    | "unrecognized"
    | "credit_not_processed"
    | "general";
  evidence: DisputeEvidence;
  evidence_details: {
    due_by: number | null;       // Unix timestamp - evidence deadline
    has_evidence: boolean;
    past_due: boolean;
    submission_count: number;
  };
  is_charge_refundable: boolean;
  balance_transactions: Stripe.BalanceTransaction[];
  metadata: Record<string, string>;
  created: number;
}
```

---

## Dispute Lifecycle

```
                    ┌──────────────────────┐
                    │   Charge Created     │
                    └──────────┬───────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                 │
    ┌─────────▼──────┐  ┌─────▼──────┐  ┌──────▼─────────┐
    │ Early Fraud    │  │  Inquiry   │  │    Dispute      │
    │ Warning (EFW)  │  │ (AmEx/     │  │  (Chargeback)   │
    │                │  │  Discover) │  │                  │
    └─────────┬──────┘  └─────┬──────┘  └──────┬──────────┘
              │               │                 │
              │    warning_needs_response       needs_response
              │               │                 │ (7-21 days)
              │    warning_under_review         │
              │               │          ┌──────┴──────┐
              │         ┌─────┴─────┐    │             │
              │         │           │    │  Submit     │  Accept
              │   warning_closed  Escalates  Evidence  │  Dispute
              │   (after 120 days) to full   │         │
              │                    dispute   │         │
              │                        under_review    lost
              │                              │
              │                        ┌─────┴─────┐
              │                        │           │
              │                       won         lost
              │                                    │
              │                              (rare) late_win
              │
         ~80% convert to
         fraud dispute if
         no action taken
```

### Status Transitions

| Status | Description | Typical Duration |
|--------|-------------|-----------------|
| `needs_response` | Full dispute filed; submit evidence or accept | 7-21 days deadline |
| `under_review` | Evidence submitted; issuer reviewing | 60-75 days |
| `won` | Issuer ruled in your favor; funds returned | Final |
| `lost` | Issuer ruled in customer's favor | Final |
| `warning_needs_response` | Inquiry from AmEx/Discover | Respond within deadline |
| `warning_under_review` | Inquiry response under review | Variable |
| `warning_closed` | Inquiry resolved without escalation | After 120 days |
| `charge_refunded` | You accepted by issuing refund | Final |

### Full Lifecycle Timeline

- **Evidence deadline**: 7-21 days from dispute creation (depends on card network)
- **Issuer review**: 60-75 days after evidence submission
- **Total process**: 2-3 months from start to resolution

---

## Early Fraud Warnings

Early Fraud Warnings (EFWs) are pre-dispute alerts from card networks (Visa, Mastercard, JCB) indicating a payment may be fraudulent.

### Key Facts

- Approximately 80% of EFWs convert to fraud disputes if no action is taken
- Not a dispute yet; no funds are held
- Proactive refunding can prevent the formal dispute

```typescript
// Handle early fraud warning webhook
async function handleEarlyFraudWarning(event: Stripe.Event) {
  const warning = event.data.object as Stripe.Radar.EarlyFraudWarning;

  console.log("Early fraud warning:", {
    chargeId: warning.charge,
    fraudType: warning.fraud_type,
    actionable: warning.actionable,
  });

  if (warning.actionable) {
    // Consider proactively refunding to prevent dispute
    const charge = await stripe.charges.retrieve(warning.charge as string);

    if (!charge.refunded && !charge.disputed) {
      // Proactive refund to avoid dispute fees
      const refund = await stripe.refunds.create({
        charge: warning.charge as string,
        reason: "fraudulent",
        metadata: {
          efw_id: warning.id,
          efw_fraud_type: warning.fraud_type,
        },
      });
      console.log(`Proactively refunded charge ${warning.charge}: ${refund.id}`);
    }
  }
}
```

### Webhook Event

- `radar.early_fraud_warning.created` - New EFW received

---

## Inquiries vs Disputes

| Aspect | Inquiry | Dispute (Chargeback) |
|--------|---------|---------------------|
| Networks | American Express, Discover | All networks |
| Funds held | No | Yes (immediately debited) |
| Status prefix | `warning_*` | Standard statuses |
| Escalation | Can escalate to full dispute | N/A |
| Resolution without action | Closes after 120 days | You lose by default |
| Fee | Usually none | Dispute fee charged |

```typescript
// Check if a dispute is an inquiry or full dispute
function isInquiry(dispute: Stripe.Dispute): boolean {
  return dispute.status.startsWith("warning_");
}

// Handle differently based on type
async function handleDispute(dispute: Stripe.Dispute) {
  if (isInquiry(dispute)) {
    console.log("This is an inquiry - no funds held yet");
    // Still respond with evidence to prevent escalation
  } else {
    console.log("This is a full dispute - funds already debited");
    // Respond with evidence or accept the dispute
  }
}
```

---

## Evidence Submission

### Submitting Evidence via API

```typescript
// Submit dispute evidence
const dispute = await stripe.disputes.update("dp_1ABC123def456", {
  evidence: {
    // Customer information
    customer_name: "Jenny Rosen",
    customer_email_address: "jenny@example.com",
    customer_purchase_ip: "192.168.1.1",

    // Product information
    product_description: "Annual Pro subscription - cloud storage service",

    // Proof of service/delivery
    receipt: "file_receipt_123",           // Stripe File ID
    shipping_tracking_number: "1Z999AA1012345678",
    shipping_carrier: "UPS",
    shipping_date: "2025-01-15",

    // Policy documentation
    refund_policy: "file_refund_policy_123",
    cancellation_policy: "file_cancel_policy_123",

    // Additional context
    uncategorized_text: "Customer accessed the service 47 times after purchase. "
      + "Login records and usage logs attached.",
  },
  submit: true,  // IMPORTANT: Set to true to finalize submission
});

console.log(dispute.status); // "under_review"
```

### Important: Submit Flag

- `submit: false` (default) - Saves evidence as draft; you can update later
- `submit: true` - Finalizes and submits to the card network. **Cannot add more evidence after submission**

```typescript
// Save evidence as draft first
await stripe.disputes.update("dp_1ABC123def456", {
  evidence: {
    customer_name: "Jenny Rosen",
    product_description: "Pro plan subscription",
  },
  submit: false,  // Draft mode
});

// Add more evidence later
await stripe.disputes.update("dp_1ABC123def456", {
  evidence: {
    customer_email_address: "jenny@example.com",
    receipt: "file_receipt_456",
  },
  submit: false,  // Still draft
});

// Final submission
await stripe.disputes.update("dp_1ABC123def456", {
  evidence: {},   // No new fields needed
  submit: true,   // Lock and submit
});
```

### Uploading Evidence Files

```typescript
import fs from "fs";

// Upload a file for dispute evidence
const file = await stripe.files.create({
  purpose: "dispute_evidence",
  file: {
    data: fs.readFileSync("/path/to/receipt.pdf"),
    name: "receipt.pdf",
    type: "application/pdf",
  },
});

// Use the file ID in evidence
await stripe.disputes.update("dp_1ABC123def456", {
  evidence: {
    receipt: file.id,  // "file_1ABC..."
  },
});
```

### File Constraints

| Constraint | Limit |
|-----------|-------|
| Total file size | 4.5 MB across all files combined |
| Mastercard page limit | 19 pages maximum combined |
| Files per evidence type | 1 file per field (combine related docs) |
| Prohibited formats | Audio, video files |
| Prohibited content | External links, requests for direct contact |

---

## Evidence Fields Explained

### Customer Information Fields

| Field | Type | Description |
|-------|------|-------------|
| `customer_name` | string | Name of the customer |
| `customer_email_address` | string | Customer's email used for purchase |
| `customer_purchase_ip` | string | IP address at time of purchase |
| `customer_signature` | File ID | Customer's signature (if collected) |
| `customer_communication` | File ID | Communication records with customer |

### Shipping / Delivery Fields

| Field | Type | Description |
|-------|------|-------------|
| `shipping_tracking_number` | string | Carrier tracking number |
| `shipping_carrier` | string | Name of shipping carrier |
| `shipping_date` | string | Date shipped (YYYY-MM-DD) |
| `shipping_address` | string | Shipping address used |
| `shipping_documentation` | File ID | Proof of shipping/delivery |

### Service / Product Fields

| Field | Type | Description |
|-------|------|-------------|
| `product_description` | string | Description of product/service |
| `service_date` | string | Date service was provided |
| `service_documentation` | File ID | Proof of service delivery |

### Policy Fields

| Field | Type | Description |
|-------|------|-------------|
| `refund_policy` | File ID | Your refund policy document |
| `refund_policy_disclosure` | string | How/when policy was shown to customer |
| `refund_refusal_explanation` | string | Why refund was not granted |
| `cancellation_policy` | File ID | Your cancellation policy |
| `cancellation_policy_disclosure` | string | How/when cancellation policy was shown |
| `cancellation_rebuttal` | string | Why cancellation claim is invalid |

### Receipt / Transaction Fields

| Field | Type | Description |
|-------|------|-------------|
| `receipt` | File ID | Transaction receipt |
| `duplicate_charge_id` | string | Original charge ID (for duplicate disputes) |
| `duplicate_charge_explanation` | string | Why charges are not duplicates |
| `duplicate_charge_documentation` | File ID | Evidence charges are separate |

### General Fields

| Field | Type | Description |
|-------|------|-------------|
| `uncategorized_text` | string | Free-form text for additional context |
| `uncategorized_file` | File ID | Additional supporting file |
| `access_activity_log` | string | Activity/access log text (for digital goods) |
| `billing_address` | string | Customer's billing address |

---

## Compelling Evidence by Dispute Reason

### Fraudulent (`fraudulent`)

The customer claims they did not authorize the payment.

**For physical products:**
```typescript
await stripe.disputes.update("dp_fraud_123", {
  evidence: {
    // Prove the real cardholder received the goods
    customer_name: "Jenny Rosen",
    customer_email_address: "jenny@example.com",
    customer_purchase_ip: "203.0.113.42",
    shipping_tracking_number: "1Z999AA1012345678",
    shipping_carrier: "UPS",
    shipping_date: "2025-01-15",
    shipping_address: "123 Main St, San Francisco, CA 94111",
    shipping_documentation: "file_delivery_proof_123", // Signed delivery confirmation
    // Show delivery to cardholder's billing address
    billing_address: "123 Main St, San Francisco, CA 94111",
    receipt: "file_receipt_123",
    uncategorized_text:
      "Package delivered to cardholder's verified billing address. "
      + "Delivery signed by 'J. Rosen' matching cardholder name. "
      + "Customer did not contact us about unauthorized use before filing dispute.",
  },
  submit: true,
});
```

**For digital products/services:**
```typescript
await stripe.disputes.update("dp_fraud_digital_123", {
  evidence: {
    customer_name: "Jenny Rosen",
    customer_email_address: "jenny@example.com",
    customer_purchase_ip: "203.0.113.42",
    product_description: "SaaS Pro Plan - cloud storage and collaboration",
    // Activity logs are critical for digital goods
    access_activity_log:
      "2025-01-15 10:30 UTC - Login from 203.0.113.42 (purchase IP)\n"
      + "2025-01-15 10:35 UTC - Uploaded 15 files\n"
      + "2025-01-16 09:00 UTC - Login from 203.0.113.42\n"
      + "2025-01-16 09:15 UTC - Shared folder with team@company.com\n"
      + "2025-01-20 14:00 UTC - Login from 203.0.113.42\n"
      + "2025-01-20 14:30 UTC - Downloaded report\n"
      + "Total logins after purchase: 47",
    service_date: "2025-01-15",
    service_documentation: "file_usage_logs_123",
    receipt: "file_receipt_123",
    uncategorized_text:
      "Customer actively used the service from the same IP address used for purchase. "
      + "47 logins recorded after purchase date.",
  },
  submit: true,
});
```

### Product Not Received (`product_not_received`)

The customer claims they did not receive the product.

```typescript
await stripe.disputes.update("dp_not_received_123", {
  evidence: {
    // Proof of delivery is the strongest evidence
    shipping_tracking_number: "1Z999AA1012345678",
    shipping_carrier: "UPS",
    shipping_date: "2025-01-15",
    shipping_address: "123 Main St, San Francisco, CA 94111",
    shipping_documentation: "file_delivery_proof_123", // Carrier delivery confirmation
    customer_name: "Jenny Rosen",
    customer_email_address: "jenny@example.com",
    product_description: "Widget Pro X - 2 units",
    receipt: "file_order_receipt_123",
    uncategorized_text:
      "Tracking shows delivery confirmed on 2025-01-18. "
      + "Signed by recipient at delivery address matching customer's provided shipping address.",
  },
  submit: true,
});
```

### Product Unacceptable (`product_unacceptable`)

The customer claims the product was defective, damaged, or not as described.

```typescript
await stripe.disputes.update("dp_unacceptable_123", {
  evidence: {
    product_description:
      "Widget Pro X - Premium aluminum widget, 12-month warranty. "
      + "Product listing explicitly states dimensions: 10x5x3 inches.",
    customer_communication: "file_email_thread_123", // Emails showing resolution attempts
    refund_policy: "file_refund_policy_123",
    refund_policy_disclosure:
      "Refund policy displayed on checkout page and included in order confirmation email.",
    refund_refusal_explanation:
      "Customer contacted us on 2025-02-01 about product. "
      + "We offered replacement or store credit per our policy. "
      + "Customer did not respond to our offer before filing dispute.",
    receipt: "file_receipt_123",
    uncategorized_text:
      "Product was delivered in described condition. Photos of product before "
      + "shipment attached. Customer was offered full replacement under warranty.",
    uncategorized_file: "file_product_photos_123",
  },
  submit: true,
});
```

### Duplicate (`duplicate`)

The customer claims they were charged multiple times for the same product or service.

```typescript
await stripe.disputes.update("dp_duplicate_123", {
  evidence: {
    duplicate_charge_id: "ch_original_charge_id",
    duplicate_charge_explanation:
      "These are two separate orders. Order #1001 placed on 2025-01-10 "
      + "for Widget A ($50). Order #1002 placed on 2025-01-12 for Widget B ($50). "
      + "Different products, different order dates.",
    duplicate_charge_documentation: "file_two_separate_orders_123",
    receipt: "file_receipt_for_disputed_charge_123",
    customer_communication: "file_order_confirmations_123",
    uncategorized_text:
      "Two separate order confirmation emails sent. Both orders shipped separately "
      + "with different tracking numbers.",
  },
  submit: true,
});
```

### Subscription Canceled (`subscription_canceled`)

The customer claims they canceled a subscription but were still charged.

```typescript
await stripe.disputes.update("dp_sub_canceled_123", {
  evidence: {
    cancellation_policy: "file_cancellation_policy_123",
    cancellation_policy_disclosure:
      "Cancellation policy shown during signup and linked in every monthly billing email.",
    cancellation_rebuttal:
      "Our records show no cancellation request was received before the billing date "
      + "of 2025-02-01. Customer's subscription was set to auto-renew. "
      + "Cancellation portal was accessible at all times via account settings.",
    customer_communication: "file_no_cancel_request_123",
    service_date: "2025-02-01",
    service_documentation: "file_usage_after_charge_123",
    uncategorized_text:
      "Customer actively used the service 12 times between the charge date (Feb 1) "
      + "and the dispute date (Feb 15). Usage logs attached.",
    access_activity_log:
      "2025-02-02 - 3 API calls\n2025-02-05 - 8 API calls\n"
      + "2025-02-10 - 15 API calls\n2025-02-14 - 6 API calls",
  },
  submit: true,
});
```

### Credit Not Processed (`credit_not_processed`)

The customer claims they returned the product or canceled and did not receive a refund.

```typescript
await stripe.disputes.update("dp_credit_not_processed_123", {
  evidence: {
    refund_policy: "file_refund_policy_123",
    refund_policy_disclosure:
      "Refund policy prominently displayed on checkout page and order confirmation.",
    refund_refusal_explanation:
      "Customer's return was received on 2025-01-25 but items showed signs of use "
      + "beyond our 30-day return window (purchased 2024-11-15). Per our policy, "
      + "returns after 30 days are eligible for store credit only.",
    customer_communication: "file_return_emails_123",
    receipt: "file_original_receipt_123",
    uncategorized_text:
      "Return received 71 days after purchase, exceeding 30-day return window. "
      + "Customer was offered store credit per policy but filed dispute instead.",
  },
  submit: true,
});
```

### Unrecognized (`unrecognized`)

The customer does not recognize the charge on their statement.

```typescript
await stripe.disputes.update("dp_unrecognized_123", {
  evidence: {
    // Show the customer did make this purchase
    customer_name: "Jenny Rosen",
    customer_email_address: "jenny@example.com",
    customer_purchase_ip: "203.0.113.42",
    billing_address: "123 Main St, San Francisco, CA 94111",
    receipt: "file_receipt_123",
    product_description: "Widget Pro subscription - monthly plan",
    // Help them recognize the charge
    uncategorized_text:
      "Charge appears as 'WIDGETPRO* MONTHLY' on statements. "
      + "Order placed via customer's account (jenny@example.com) from IP 203.0.113.42. "
      + "Payment method last four digits 4242 matches card on file.",
  },
  submit: true,
});
```

---

## Visa CE 3.0

Visa Compelling Evidence 3.0 applies to Visa disputes with reason code 10.4 (Card Absent Fraud). It provides a framework for winning fraud disputes by proving prior legitimate transactions from the same cardholder.

### How It Works

If you can show that the same payment method was used in previous undisputed transactions with matching data points (such as IP address and device fingerprint), the dispute is more likely to be resolved in your favor.

### CE 3.0 Requirements

To qualify, you need to provide evidence from at least two prior undisputed transactions with the same card that share:

- **IP address** matching the disputed transaction
- **Device fingerprint** or shipping address matching the disputed transaction
- Transactions must be older than 120 days before the dispute

### Automatic Handling

For Visa 10.4 disputes, Stripe automatically:
1. Evaluates CE 3.0 eligibility
2. Pre-populates qualifying transaction data
3. Marks required fields with "(Required for CE 3.0)"

```typescript
// For Visa CE 3.0 eligible disputes, Stripe pre-populates evidence
// Do NOT edit pre-populated CE 3.0 fields as it may affect eligibility

const dispute = await stripe.disputes.retrieve("dp_visa_fraud_123");

if (dispute.reason === "fraudulent") {
  // Check if evidence already has CE 3.0 data pre-populated
  console.log("Pre-populated evidence:", dispute.evidence);

  // Add your additional evidence WITHOUT modifying CE 3.0 fields
  await stripe.disputes.update("dp_visa_fraud_123", {
    evidence: {
      // Add supplementary evidence only
      customer_communication: "file_comms_123",
      uncategorized_text: "Additional context for the dispute.",
      // Do NOT overwrite pre-populated fields like:
      // customer_purchase_ip, etc. (if marked for CE 3.0)
    },
    submit: true,
  });
}
```

### 3D Secure and Liability Shift

For charges authenticated with 3D Secure, liability typically shifts to the card issuer. Stripe automatically provides evidence including the Electronic Commerce Indicator (ECI).

```typescript
// If a 3DS-authenticated charge is disputed, Stripe handles most evidence
// Check for liability shift
const charge = await stripe.charges.retrieve("ch_3ds_charge_123", {
  expand: ["payment_method_details"],
});

const threeDSecure = charge.payment_method_details?.card?.three_d_secure;
if (threeDSecure?.result === "authenticated") {
  console.log("3DS authenticated - liability shift applies");
  // Stripe auto-submits ECI and authentication evidence
}
```

---

## Prevention Strategies

### Statement Descriptor

Use a clear, recognizable statement descriptor to reduce "unrecognized" disputes.

```typescript
// Set a clear statement descriptor
const paymentIntent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: "usd",
  statement_descriptor: "MYSTORE ORDER",        // Max 22 chars
  statement_descriptor_suffix: "ORD1234",        // Appended to base descriptor
  payment_method: "pm_xxx",
  confirm: true,
});
```

### Collect Complete Customer Data

More data points = better fraud detection and stronger dispute evidence.

```typescript
// Provide maximum data for Radar and evidence
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: "usd",
  customer: "cus_123",
  receipt_email: "customer@example.com",
  shipping: {
    name: "Jenny Rosen",
    phone: "+15555555555",
    address: {
      line1: "123 Main St",
      city: "San Francisco",
      state: "CA",
      postal_code: "94111",
      country: "US",
    },
  },
  metadata: {
    order_id: "order_789",
    customer_ip: "203.0.113.42",
  },
  payment_method: "pm_xxx",
  confirm: true,
});
```

### Verifi and Ethoca Programs

Stripe integrates with Visa's Verifi (CDRN/RDR) and Mastercard/Ethoca alert programs:

- **Verifi CDRN**: Real-time alerts when a Visa cardholder initiates a dispute, giving you a chance to refund before it becomes a chargeback
- **Verifi RDR (Rapid Dispute Resolution)**: Automatically resolves eligible disputes by issuing refunds based on rules you configure
- **Ethoca Alerts**: Similar real-time alerts for Mastercard disputes

These are configured in the Stripe Dashboard under dispute prevention settings.

### Best Practices Summary

1. Use clear statement descriptors
2. Send order confirmation emails
3. Provide tracking numbers for physical goods
4. Log IP addresses and activity for digital goods
5. Make cancellation and refund processes easy and visible
6. Respond to customer complaints quickly (before they dispute)
7. Use 3D Secure for higher-risk transactions
8. Enable Radar for fraud prevention
9. Set up early fraud warning webhook handlers
10. Consider Verifi/Ethoca programs for automated resolution

---

## Smart Disputes

Stripe's Smart Disputes feature automatically collects evidence from your Stripe data to help respond to disputes.

### What It Auto-Collects

- Customer name and email
- IP address from the original charge
- Transaction receipt
- Shipping information (if provided on PaymentIntent)
- 3D Secure authentication data
- Prior transaction history with the same card/customer

### Using Smart Disputes

Smart Disputes works alongside manual evidence submission. Review auto-collected evidence in the Dashboard, add any additional evidence you have, then submit.

---

## Dispute Fees

| Scenario | Fee |
|----------|-----|
| Dispute filed | Non-refundable dispute fee (amount varies by country) |
| Evidence submitted | Additional "dispute countered" fee in some regions |
| You win | Fee refunded (only for Mexico-based businesses) |
| Customer withdraws | Fee refunded (only for Mexico-based businesses) |
| SEPA/Cartes Bancaires | No dispute fee |

### Unchallengeable Disputes

Some disputes cannot be challenged:
- **Cartes Bancaires** network disputes
- **Nigerian payment methods** disputes
- **Discover inquiries** that fail to resolve

---

## Webhooks

| Event | Description |
|-------|-------------|
| `charge.dispute.created` | New dispute filed against a charge |
| `charge.dispute.updated` | Dispute status or evidence changed |
| `charge.dispute.closed` | Dispute resolved (won, lost, or accepted) |
| `charge.dispute.funds_reinstated` | Won dispute - funds returned to your balance |
| `charge.dispute.funds_withdrawn` | Dispute filed - funds debited from your balance |
| `radar.early_fraud_warning.created` | Pre-dispute fraud alert received |

### Comprehensive Webhook Handler

```typescript
async function handleDisputeWebhook(event: Stripe.Event) {
  switch (event.type) {
    case "charge.dispute.created": {
      const dispute = event.data.object as Stripe.Dispute;
      console.log(`New dispute: ${dispute.id}`);
      console.log(`Reason: ${dispute.reason}`);
      console.log(`Amount: ${dispute.amount} ${dispute.currency}`);
      console.log(`Deadline: ${new Date(dispute.evidence_details.due_by! * 1000)}`);

      // Alert your team immediately
      await alertDisputeTeam({
        disputeId: dispute.id,
        chargeId: dispute.charge as string,
        reason: dispute.reason,
        amount: dispute.amount,
        currency: dispute.currency,
        deadline: dispute.evidence_details.due_by,
      });

      // Begin evidence collection
      await beginEvidenceCollection(dispute);
      break;
    }

    case "charge.dispute.updated": {
      const dispute = event.data.object as Stripe.Dispute;
      console.log(`Dispute ${dispute.id} updated: ${dispute.status}`);
      break;
    }

    case "charge.dispute.closed": {
      const dispute = event.data.object as Stripe.Dispute;
      const won = dispute.status === "won";
      console.log(`Dispute ${dispute.id} closed: ${dispute.status}`);

      if (won) {
        console.log("Funds will be reinstated");
      } else {
        console.log("Dispute lost - funds not returned");
        // Update your records, consider blocking customer if fraudulent
      }
      break;
    }

    case "radar.early_fraud_warning.created": {
      const efw = event.data.object as Stripe.Radar.EarlyFraudWarning;
      console.log(`EFW for charge ${efw.charge}: ${efw.fraud_type}`);
      // Consider proactive refund to prevent dispute
      break;
    }
  }
}
```

---

## Accepting a Dispute

If you agree with the customer's claim, you can accept the dispute.

```typescript
// Close a dispute by not submitting evidence (lose by default)
// Or explicitly accept by closing it:
const closedDispute = await stripe.disputes.close("dp_1ABC123def456");
console.log(closedDispute.status); // "lost"
```

---

## Retrieving Dispute Details

```typescript
// Get full dispute details
const dispute = await stripe.disputes.retrieve("dp_1ABC123def456", {
  expand: ["charge", "balance_transactions"],
});

console.log({
  id: dispute.id,
  status: dispute.status,
  reason: dispute.reason,
  amount: `${dispute.amount / 100} ${dispute.currency.toUpperCase()}`,
  evidenceDeadline: dispute.evidence_details.due_by
    ? new Date(dispute.evidence_details.due_by * 1000).toISOString()
    : "N/A",
  hasEvidence: dispute.evidence_details.has_evidence,
  submissionCount: dispute.evidence_details.submission_count,
});
```

### Listing Open Disputes

```typescript
// List all disputes needing response
const openDisputes = await stripe.disputes.list({
  limit: 100,
});

const needsResponse = openDisputes.data.filter(
  (d) => d.status === "needs_response" || d.status === "warning_needs_response"
);

for (const dispute of needsResponse) {
  const daysLeft = dispute.evidence_details.due_by
    ? Math.ceil((dispute.evidence_details.due_by * 1000 - Date.now()) / (1000 * 60 * 60 * 24))
    : "unknown";
  console.log(`${dispute.id}: ${dispute.reason} - ${daysLeft} days remaining`);
}
```

---

## Common Pitfalls

1. **Missing the evidence deadline**: You have 7-21 days depending on the card network. After the deadline, you cannot submit evidence and automatically lose. Set up alerts and monitor `charge.dispute.created` webhooks.

2. **Submitting too early without complete evidence**: Once you set `submit: true`, you cannot add more evidence. Use draft mode (`submit: false`) to build your case, then submit when ready.

3. **Ignoring early fraud warnings**: ~80% of EFWs escalate to disputes. A proactive refund on an EFW avoids the dispute fee and has no negative impact on your dispute rate.

4. **Providing irrelevant evidence**: Match your evidence to the dispute reason. Shipping tracking is irrelevant for a "duplicate" dispute. Product photos are irrelevant for "not received."

5. **Exceeding file size limits**: Combined evidence files cannot exceed 4.5 MB. Mastercard limits to 19 pages. Compress and combine documents before uploading.

6. **Modifying CE 3.0 pre-populated fields**: For Visa CE 3.0 eligible disputes, Stripe pre-populates certain fields. Editing these fields may disqualify you from CE 3.0 benefits.

7. **Expecting quick resolution**: The full dispute lifecycle takes 2-3 months. Plan accordingly and do not refund a charge that is actively disputed (the refund will fail).

8. **Not distinguishing inquiries from disputes**: Inquiries (warning_*) do not hold funds but can escalate. Respond to them just as seriously as full disputes.

9. **Unclear statement descriptors**: A significant percentage of "unrecognized" disputes happen because customers do not recognize the charge on their statement. Use clear, identifiable descriptors.

10. **Not tracking dispute rates**: Card networks have monitoring programs with dispute rate thresholds. Exceeding these (typically 0.9-1% dispute rate) can result in fines or account restrictions. Monitor proactively.

11. **Multiple disputes per payment**: A single payment can receive multiple disputes. Handle each one individually and track them by charge ID.

12. **Unchallengeable disputes**: Some dispute types (Cartes Bancaires, Nigerian payment methods) cannot be challenged. Accepting immediately saves time.
