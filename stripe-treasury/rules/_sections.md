# Rule Sections

Defines the ordering and impact levels for stripe-treasury rules.

## Sections

### 1. Financial Accounts (account-*)
**Impact: HIGH**
Financial account creation, feature activation, and lifecycle management. Getting these wrong blocks all downstream money movement and card issuing operations.

### 2. Money Movement (money-*)
**Impact: HIGH**
Outbound payments, outbound transfers, inbound transfers, and balance checks. Mistakes can result in failed transfers, stuck funds, or compliance violations.

### 3. Card Issuing (issuing-*)
**Impact: HIGH**
Cardholder management, card creation, spending controls, and real-time authorization. Authorization webhook failures directly cause declined transactions.

### 4. Crypto Onramp (crypto-*)
**Impact: MEDIUM**
Fiat-to-crypto widget integration and session management. Errors degrade user experience but do not affect core financial operations.

### 5. Compliance (compliance-*)
**Impact: HIGH**
Marketing language, required disclosures, and regulatory terminology. Violations can result in platform suspension or regulatory action.

### 6. Webhooks (webhook-*)
**Impact: HIGH**
Event monitoring for money movement, feature activation, and card authorizations. Missing webhooks leads to stale application state and missed transactions.
