# Rule Sections

Defines the ordering and impact levels for stripe-billing rules.

## Sections

### 1. Subscriptions (sub-*)
**Impact: HIGH**
Subscription creation, lifecycle management, and status handling. Getting these wrong leads to incorrect provisioning, failed payments, or broken upgrade/downgrade flows.

### 2. Pricing (price-*)
**Impact: HIGH**
Price configuration, lookup keys, and pricing model setup. Foundational to all billing - mistakes here affect every invoice and subscription.

### 3. Usage-Based (usage-*)
**Impact: HIGH**
Metered billing, usage records, and billing meters. Lost or duplicate usage data directly impacts revenue accuracy.

### 4. Trials (trial-*)
**Impact: MEDIUM**
Trial creation, conversion, and end behavior. Affects conversion rates and customer onboarding experience.

### 5. Invoices (invoice-*)
**Impact: HIGH**
Invoice lifecycle, webhook handling, and payment confirmation. Incorrect invoice handling causes fulfillment errors and revenue leakage.

### 6. Portal (portal-*)
**Impact: MEDIUM**
Customer portal configuration and session creation. Affects self-service capabilities and support burden.

### 7. Dunning (dunning-*)
**Impact: HIGH**
Failed payment recovery, Smart Retries, and dunning automation. Directly impacts involuntary churn and revenue recovery rates.

### 8. Webhooks (webhook-*)
**Impact: HIGH**
Webhook event handling for billing events. The backbone of reliable subscription state synchronization.
