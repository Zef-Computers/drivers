# Stripe Radar Reference

Comprehensive guide to Stripe Radar: ML fraud scoring, rules engine, Radar for Fraud Teams, manual reviews, risk insights, velocity checks, and custom rules.

---

## Table of Contents

- [Overview](#overview)
- [ML Fraud Scoring](#ml-fraud-scoring)
- [Risk Levels and Risk Scores](#risk-levels-and-risk-scores)
- [Radar Rules Engine](#radar-rules-engine)
- [Rule Syntax and Operators](#rule-syntax-and-operators)
- [Rule Actions](#rule-actions)
- [Core Rule Attributes](#core-rule-attributes)
- [Custom Rules Examples](#custom-rules-examples)
- [Velocity Checks](#velocity-checks)
- [Block and Allow Lists](#block-and-allow-lists)
- [Radar for Fraud Teams](#radar-for-fraud-teams)
- [Manual Reviews Workflow](#manual-reviews-workflow)
- [Risk Insights](#risk-insights)
- [Radar Sessions](#radar-sessions)
- [Webhooks](#webhooks)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

Stripe Radar uses machine learning trained on data from millions of businesses on the Stripe network to detect and prevent fraud in real time. Every Stripe account gets Radar's basic ML protection. Advanced features (custom rules, manual reviews, risk score thresholds) require Radar for Fraud Teams.

### Tiers

| Tier | Features |
|------|----------|
| **Radar (included)** | ML scoring, basic block/allow rules, 3DS requests |
| **Radar for Fraud Teams** | Custom rules, adjustable thresholds, manual review queue, velocity checks, risk insights, lists management |

---

## ML Fraud Scoring

Radar evaluates every payment attempt using ML models that analyze hundreds of signals including:

- Card and payment method data
- Transaction patterns
- Customer behavior
- Device fingerprinting
- IP geolocation
- Network-wide fraud patterns

### Accessing Risk Data on Charges

```typescript
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Create a PaymentIntent and confirm it
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: "usd",
  payment_method: "pm_card_visa",
  confirm: true,
  automatic_payment_methods: { enabled: true, allow_redirects: "never" },
});

// Retrieve the charge to access Radar data
const charges = await stripe.charges.list({
  payment_intent: paymentIntent.id,
});

const charge = charges.data[0];
const outcome = charge.outcome;

console.log({
  riskLevel: outcome?.risk_level,   // "normal" | "elevated" | "highest"
  riskScore: outcome?.risk_score,   // 0-100 (Radar for Fraud Teams only)
  type: outcome?.type,              // "authorized" | "blocked" | "manual_review" etc.
  reason: outcome?.reason,          // Why this outcome was reached
  sellerMessage: outcome?.seller_message,  // Human-readable explanation
  networkStatus: outcome?.network_status,  // "approved_by_network" etc.
  rule: outcome?.rule,              // Rule that triggered (if applicable)
});
```

---

## Risk Levels and Risk Scores

### Risk Levels (All Radar Users)

| Level | Description | Typical Action |
|-------|-------------|----------------|
| `normal` | Low risk of fraud | Process payment |
| `elevated` | Moderate risk indicators | Consider 3DS or review |
| `highest` | Strong fraud indicators | Block or manual review |

### Risk Scores (Radar for Fraud Teams Only)

Numeric score from 0-100 where higher = more likely fraudulent.

| Score Range | Typical Risk Level | Guidance |
|-------------|-------------------|----------|
| 0-20 | `normal` | Safe to process |
| 21-65 | `elevated` | Consider additional verification |
| 65-75 | `elevated`/`highest` | Strong review candidate |
| 75-100 | `highest` | Block or require strong authentication |

```typescript
// Check risk score and take action
const charge = await stripe.charges.retrieve("ch_1ABC123def456");
const riskScore = charge.outcome?.risk_score;
const riskLevel = charge.outcome?.risk_level;

if (riskScore !== undefined) {
  if (riskScore >= 75) {
    console.log(`High fraud risk (${riskScore}): Block or investigate`);
  } else if (riskScore >= 40) {
    console.log(`Elevated risk (${riskScore}): Review recommended`);
  } else {
    console.log(`Low risk (${riskScore}): Safe to process`);
  }
}
```

---

## Radar Rules Engine

Rules let you customize Radar's behavior beyond ML defaults. Rules evaluate on every payment attempt.

### Rule Limits

| Constraint | Limit |
|-----------|-------|
| Transaction rules per account | 200 |
| Account rules per account | 100 |
| Historical testing | Last 6 months of data |

### Rule Processing Order

1. **Allow rules** - Evaluated first; override all other rules and risk assessments
2. **Block rules** - Evaluated next; prevent the payment
3. **3DS rules** - Request 3D Secure authentication
4. **Review rules** - Place payment in manual review queue

---

## Rule Syntax and Operators

### Basic Syntax

```
{action} if {attribute} {operator} {value}
```

### Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Equals | `:card_country: = 'US'` |
| `!=` | Not equals | `:card_funding: != 'prepaid'` |
| `>` | Greater than | `:amount_in_usd: > 50000` |
| `<` | Less than | `:risk_score: < 20` |
| `>=` | Greater or equal | `:amount_in_usd: >= 10000` |
| `<=` | Less or equal | `:risk_score: <= 30` |
| `in` | In a set or list | `:card_country: in ('US', 'CA', 'GB')` |
| `not in` | Not in a set or list | `:card_country: not in ('XX', 'YY')` |
| `in @list` | In a named list | `:email: in @blocked_emails` |
| `is_missing` | Attribute is null | `is_missing(:ip_country:)` |

### Compound Rules

Use `and` / `or` to combine conditions:

```
Block if :card_country: != 'US' and :risk_level: = 'elevated'
Block if :amount_in_usd: > 100000 or :risk_level: = 'highest'
```

### Negation

Use `not` for negation:

```
Block if not :is_3d_secure: and :risk_level: = 'elevated'
```

---

## Rule Actions

### Block

Prevents the payment from being processed. Customer receives a decline.

```
Block if :card_country: in ('XX', 'YY')
Block if :risk_level: = 'highest'
Block if :card_funding: = 'prepaid' and :amount_in_usd: > 50000
```

### Allow

Overrides all other rules and risk assessments. **Use with extreme caution** as it bypasses fraud protection.

```
Allow if :ip_country: = 'US' and :is_3d_secure_authenticated:
Allow if ::customer:trusted:: = 'true'
```

### Review

Places the payment in the manual review queue (Radar for Fraud Teams required). The payment is processed but flagged.

```
Review if :risk_level: = 'elevated' and :amount_in_usd: > 25000
Review if :is_disposable_email:
Review if :is_new_card_on_customer: and :amount_in_usd: > 10000
```

### Request 3D Secure

Triggers 3D Secure authentication challenge. Only applies to card payments that support 3DS.

```
Request 3D Secure if :risk_level: != 'normal'
Request 3D Secure if :amount_in_usd: > 10000
Request 3D Secure if :card_country: != :ip_country:
```

---

## Core Rule Attributes

### Risk Evaluation

| Attribute | Type | Description |
|-----------|------|-------------|
| `:risk_level:` | string | `'normal'`, `'elevated'`, `'highest'` |
| `:risk_score:` | number | 0-100 (Fraud Teams only) |
| `:account_risk_level:` | string | Platform-level risk assessment |

### Card Information

| Attribute | Type | Description |
|-----------|------|-------------|
| `:card_country:` | string | Card issuer country (ISO 2-letter) |
| `:card_funding:` | string | `'credit'`, `'debit'`, `'prepaid'`, `'unknown'` |
| `:card_brand:` | string | `'visa'`, `'mastercard'`, `'amex'`, etc. |
| `:is_new_card_on_customer:` | boolean | First time this card used on customer |
| `:seconds_since_card_first_seen:` | number | Seconds since card first appeared in system |

### Verification and Authentication

| Attribute | Type | Description |
|-----------|------|-------------|
| `:is_3d_secure:` | boolean | Card supports 3DS and customer did not fail |
| `:is_3d_secure_authenticated:` | boolean | Full 3DS authentication completed |
| `:has_liability_shift:` | boolean | Liability shifted to issuer |
| `:cvc_check:` | string | `'pass'`, `'fail'`, `'unavailable'`, `'unchecked'` |
| `:address_zip_check:` | string | Postal code check result |
| `:address_line1_check:` | string | Address line 1 check result |

### Payment Details

| Attribute | Type | Description |
|-----------|------|-------------|
| `:amount_in_usd:` | number | Transaction amount in USD cents |
| `:currency:` | string | Payment currency |
| `:payment_method_type:` | string | `'card'`, `'us_bank_account'`, etc. |
| `:is_off_session:` | boolean | Recurring/subscription payment |

### Geographic and Network

| Attribute | Type | Description |
|-----------|------|-------------|
| `:ip_country:` | string | Customer's IP geolocation country |
| `:ip_address:` | string | Customer's IP address |
| `:digital_wallet:` | string | `'apple_pay'`, `'android_pay'`, `'link'`, etc. |
| `:has_cryptogram:` | boolean | Google Pay cryptogram present |

### Email and Customer

| Attribute | Type | Description |
|-----------|------|-------------|
| `:email:` | string | Customer email address |
| `:email_domain:` | string | Domain part of email |
| `:is_disposable_email:` | boolean | Known disposable email provider |
| `:customer:` | string | Stripe Customer ID |

### Metadata (Custom Attributes)

Access custom metadata with double colons:

```
Block if ::order_type:: = 'high_value' and :risk_level: = 'elevated'
Review if ::customer:risk_tier:: = 'new'
```

---

## Custom Rules Examples

### Geographic Restrictions

```
# Only allow domestic transactions
Block if :card_country: != 'US'

# Block specific high-risk countries
Block if :card_country: in ('XX', 'YY', 'ZZ')

# Require 3DS for cross-border transactions
Request 3D Secure if :card_country: != :ip_country:
```

### Amount-Based Rules

```
# Block very large transactions
Block if :amount_in_usd: > 500000

# Review large transactions from new cards
Review if :amount_in_usd: > 25000 and is_missing(:seconds_since_card_first_seen:)

# Require 3DS for transactions over $100
Request 3D Secure if :amount_in_usd: > 10000
```

### Card Type Rules

```
# Block prepaid cards over threshold
Block if :card_funding: = 'prepaid' and :amount_in_usd: > 50000

# Review all prepaid card transactions
Review if :card_funding: = 'prepaid'

# Block specific card brands
Block if :card_brand: = 'discover' and :amount_in_usd: > 100000
```

### 3D Secure Enforcement

```
# Request 3DS for elevated risk
Request 3D Secure if :risk_level: != 'normal' and :amount_in_usd: > 2500

# Block if 3DS was requested but not completed (with exceptions)
Block if not :is_3d_secure: and :risk_level: != 'normal'
  and :amount_in_usd: > 2500 and not :is_off_session:
  and :digital_wallet: != 'apple_pay'
  and not (:digital_wallet: = 'android_pay' and :has_cryptogram:)

# Require full authentication (not just frictionless)
Block if :is_3d_secure: and not :is_3d_secure_authenticated:
```

### Email and Identity Rules

```
# Block disposable emails for high-value transactions
Block if :is_disposable_email: and :amount_in_usd: > 10000

# Review disposable emails on prepaid cards
Review if :is_disposable_email: and :card_funding: = 'prepaid'
```

### Metadata-Based Rules

```
# Require 3DS for specific product types
Request 3D Secure if ::product_category:: = 'electronics'
  and :amount_in_usd: > 20000

# Block flagged orders
Block if ::fraud_flag:: = 'true'

# Review first-time buyers of high-value items
Review if ::customer:order_count:: = '0' and :amount_in_usd: > 50000
```

### New Card Detection

```
# Request 3DS for never-before-seen cards
Request 3D Secure if is_missing(:seconds_since_card_first_seen:)

# Review new cards that bypass 3DS
Review if not :is_3d_secure: and not :is_off_session:
  and :digital_wallet: != 'apple_pay'
  and is_missing(:seconds_since_card_first_seen:)
```

---

## Velocity Checks

Velocity rules detect rapid-fire transactions that indicate card testing or fraud. These require Radar for Fraud Teams.

### Common Velocity Patterns

```
# Block if same card used more than 5 times in 1 hour
Block if :total_charges_per_card_number_hourly: > 5

# Review if same email has many charges today
Review if :total_charges_per_email_daily: > 10

# Block if same IP makes too many attempts
Block if :total_charges_per_ip_address_hourly: > 20

# Review if customer has high decline rate
Review if :decline_rate_per_card_number_daily: > 0.5
```

### Velocity Attributes

| Attribute | Description |
|-----------|-------------|
| `:total_charges_per_card_number_hourly:` | Charges on this card in the last hour |
| `:total_charges_per_card_number_daily:` | Charges on this card in the last 24 hours |
| `:total_charges_per_email_hourly:` | Charges for this email in the last hour |
| `:total_charges_per_email_daily:` | Charges for this email in the last 24 hours |
| `:total_charges_per_ip_address_hourly:` | Charges from this IP in the last hour |
| `:total_charges_per_ip_address_daily:` | Charges from this IP in the last 24 hours |
| `:decline_rate_per_card_number_daily:` | Decline rate for this card today (0-1) |
| `:decline_rate_per_ip_address_hourly:` | Decline rate for this IP in the last hour |

---

## Block and Allow Lists

Manage lists of values to use in rules. Available in Dashboard or via API.

### List Types

| List Type | Attribute Prefix | Example |
|-----------|-----------------|---------|
| Email | `:email:` | `Block if :email: in @blocked_emails` |
| Card fingerprint | `:card_fingerprint:` | `Block if :card_fingerprint: in @stolen_cards` |
| IP address | `:ip_address:` | `Block if :ip_address: in @blocked_ips` |
| Customer ID | `:customer:` | `Allow if :customer: in @trusted_customers` |
| Card BIN | `:card_bin:` | `Review if :card_bin: in @suspicious_bins` |

### Managing Lists via API

```typescript
// Add an email to a block list
await stripe.radar.valueListItems.create({
  value_list: "rsl_blocked_emails",  // List ID
  value: "fraudster@example.com",
});

// Remove from list
await stripe.radar.valueListItems.del("rsli_item_123");

// Create a new list
const list = await stripe.radar.valueLists.create({
  alias: "blocked_emails",
  name: "Blocked Email Addresses",
  item_type: "email",
});

// List all items in a list
const items = await stripe.radar.valueListItems.list({
  value_list: "rsl_blocked_emails",
  limit: 100,
});
```

### Using Lists in Rules

```
Block if :email: in @blocked_emails
Block if :card_fingerprint: in @stolen_cards
Allow if :customer: in @vip_customers
Review if :ip_address: in @suspicious_ips
Request 3D Secure if :card_country: in @enforce_3ds_countries
```

---

## Radar for Fraud Teams

Enhanced fraud management tier with additional capabilities.

### Features Beyond Basic Radar

| Feature | Description |
|---------|-------------|
| **Risk score** | Numeric 0-100 score (vs. just risk level) |
| **Adjustable thresholds** | Customize score boundaries for block/review |
| **Manual review queue** | Prioritized queue for human review |
| **Custom rules (200)** | Full rule syntax with all attributes |
| **Velocity attributes** | Rate-limiting by card, email, IP |
| **Risk insights** | Detailed factors driving each risk assessment |
| **Lists management** | Block/allow lists with API management |
| **Rule performance metrics** | Track dispute rates, false positives per rule |

### Setting Custom Thresholds

Configure in the Stripe Dashboard under Radar > Settings:

- **Block threshold**: Automatically block payments above this risk score
- **Review threshold**: Send payments above this score to manual review
- Both are adjustable to tune false positive vs. fraud detection tradeoff

---

## Manual Reviews Workflow

### How Payments Enter Review

1. Radar's ML score exceeds review threshold
2. A custom Review rule matches
3. Payment is processed but flagged in the review queue

### Review Queue (Dashboard)

The review queue shows:
- Risk level and score
- Customer name and email
- Payment method details
- Transaction amount and timestamp
- Risk insights (factors contributing to risk)
- Related payments from the same customer/card

### Review Actions

| Action | Effect |
|--------|--------|
| **Approve** | Closes review, payment stands |
| **Refund** | Refunds the payment (not reported as fraud) |
| **Refund and report fraud** | Refunds and adds card fingerprint + email to block lists |

### Programmatic Review Handling

```typescript
// List payments in review
const reviews = await stripe.reviews.list({
  limit: 20,
});

for (const review of reviews.data) {
  console.log({
    id: review.id,
    paymentIntent: review.payment_intent,
    reason: review.reason,      // "rule" | "manual" | "approved" | "refunded" etc.
    open: review.open,          // true if still pending review
    created: new Date(review.created * 1000),
  });
}

// Approve a review
const approvedReview = await stripe.reviews.approve("prv_1ABC123def456");
console.log(approvedReview.open); // false
```

### Review Assignment

Team members can claim reviews using the Dashboard. Assignment history is tracked in the review timeline for audit purposes.

### Webhook Events

```typescript
// Handle review events
async function handleReviewWebhook(event: Stripe.Event) {
  switch (event.type) {
    case "review.opened": {
      const review = event.data.object as Stripe.Review;
      console.log(`Payment ${review.payment_intent} placed in review`);
      console.log(`Reason: ${review.reason}`);
      // Notify fraud team
      await notifyFraudTeam(review);
      break;
    }

    case "review.closed": {
      const review = event.data.object as Stripe.Review;
      console.log(`Review ${review.id} closed: ${review.reason}`);
      if (review.reason === "refunded_as_fraud") {
        // Card and email added to block list automatically
        console.log("Reported as fraud - card blocked");
      }
      break;
    }
  }
}
```

---

## Risk Insights

Radar for Fraud Teams provides detailed factors that contributed to each payment's risk assessment.

### Accessing Risk Insights

```typescript
// Risk insights are available on the Charge outcome
const charge = await stripe.charges.retrieve("ch_1ABC123def456");

const outcome = charge.outcome;
if (outcome) {
  console.log("Risk level:", outcome.risk_level);
  console.log("Risk score:", outcome.risk_score);
  console.log("Seller message:", outcome.seller_message);

  // The seller_message includes risk insight details like:
  // "Elevated risk: The CVC check failed."
  // "Highest risk: Multiple risk signals detected including
  //  anonymous IP, new card, and high-risk country."
}
```

### Common Risk Factors

- CVC check failure
- Address/postal code mismatch
- Anonymous or proxy IP
- Card-country / IP-country mismatch
- Disposable email address
- Previously seen fraud patterns
- New or unseen card
- Unusual transaction amount
- Velocity anomalies
- Device fingerprint anomalies

---

## Radar Sessions

Radar Sessions provide enhanced fraud detection by collecting additional device and behavioral signals from the client side.

### Integration (Client-Side)

```typescript
// Include Stripe.js and create a Radar Session
// This is done on the frontend before the payment
import { loadStripe } from "@stripe/stripe-js";

const stripe = await loadStripe("pk_live_xxx");

// Radar Session is automatically created when using Stripe Elements
// For custom integrations, you can create one explicitly:
// stripe.createRadarSession() - included in Stripe.js

// The session data is automatically attached to the PaymentIntent
// when confirmed through Stripe.js
```

### How It Works

1. Stripe.js collects device fingerprint, browser signals, behavioral data
2. Data is sent to Stripe when a PaymentIntent is confirmed
3. Radar ML models incorporate these signals for better fraud detection
4. No additional server-side code needed

---

## Providing Data to Radar

Maximize Radar's accuracy by providing rich data on every payment.

```typescript
// Provide maximum data for best Radar performance
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000,
  currency: "usd",
  customer: "cus_123",

  // Shipping info used for address matching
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

  // Receipt email for customer matching
  receipt_email: "jenny@example.com",

  // Metadata used in custom rules
  metadata: {
    order_id: "order_789",
    product_category: "electronics",
    customer_risk_tier: "established",
    order_count: "15",
  },

  // Statement descriptor for customer recognition
  statement_descriptor: "MYSTORE ORDER",

  payment_method: "pm_xxx",
  confirm: true,
});
```

---

## Webhooks

| Event | Description |
|-------|-------------|
| `review.opened` | Payment placed in manual review queue |
| `review.closed` | Review completed (approved, refunded, or refunded_as_fraud) |
| `charge.succeeded` | Includes outcome with risk data |
| `charge.failed` | May include outcome if blocked by Radar |
| `radar.early_fraud_warning.created` | Pre-dispute fraud alert |

---

## Rule Performance Metrics

Track how your rules perform over time (Dashboard > Radar > Rules):

| Metric | Description |
|--------|-------------|
| **Allow rules** | Dispute rates on allowed payments, override volumes |
| **Block rules** | Estimated false positives, fraudulent payments prevented |
| **Review rules** | Approval rates, dispute rates after approval |
| **3DS rules** | Completion rates, conversion impact |

### Rule Audit History

Rules maintain a 180-day audit trail tracking:
- Creation, editing, and toggling events
- Who made changes
- Rule performance before and after changes

---

## Radar Assistant

AI-powered natural language rule generation:

```
Input: "Block Discover card payments over $1000"
Generated: Block if :card_brand: = 'discover' and :amount_in_usd: > 100000
```

Available in the Dashboard rule editor. Requires consent for training data usage.

---

## Common Pitfalls

1. **Overly aggressive Allow rules**: Allow rules bypass ALL other fraud protection including ML scoring. Only use for thoroughly verified, trusted scenarios. A single overly broad Allow rule can expose you to significant fraud.

2. **Not testing rules against historical data**: Before enabling a rule, use the 6-month historical data test to estimate impact. A rule that blocks 30% of legitimate transactions is worse than no rule.

3. **Ignoring false positive rates**: Block rules prevent fraud but also reject legitimate customers. Monitor block rule false positive rates and adjust thresholds. Every blocked legitimate transaction is lost revenue.

4. **Not providing shipping/billing data**: Radar's ML models use address data for risk scoring. Omitting `shipping` and billing information from PaymentIntents reduces scoring accuracy.

5. **Skipping Radar Sessions (client-side)**: Device fingerprinting significantly improves fraud detection. Always include Stripe.js on your checkout page to enable Radar Sessions.

6. **Not using metadata in rules**: Custom metadata enables business-specific fraud rules. Pass product category, customer history, and order context via metadata fields.

7. **Excessive velocity rule sensitivity**: Setting velocity thresholds too low (e.g., block after 2 charges per card per hour) can block legitimate subscription renewals and retry scenarios.

8. **Ignoring review queue SLAs**: Payments in review have already been processed. A payment sitting in review for days without action defeats the purpose. Set team SLAs for review response times.

9. **Not handling off-session payments in 3DS rules**: Subscription renewals and recurring charges happen `off_session` and cannot trigger 3DS. Always add `and not :is_off_session:` to 3DS rules that would otherwise block renewals.

10. **Digital wallet exceptions**: Apple Pay and Google Pay with cryptograms have inherent device-level authentication. Blocking these unnecessarily reduces conversion. Use the `:digital_wallet:` and `:has_cryptogram:` attributes to exempt them from aggressive rules.

11. **Not updating block lists**: Block lists (emails, cards, IPs) need regular maintenance. Stale lists can grow indefinitely and slow down rule evaluation.

12. **Relying solely on rules**: Rules are reactive (you write them after discovering patterns). Radar's ML is proactive and adaptive. Use rules to supplement ML, not replace it.
