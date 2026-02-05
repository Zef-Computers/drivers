# Rule Sections

Defines the ordering and impact levels for stripe-money-management rules.

## Sections

### 1. Payouts (payout-*)
**Impact: HIGH**
Payout configuration, balance checks, and failure handling. Incorrect payout management leads to cash flow issues, failed bank deposits, and poor connected account experience.

### 2. Refunds (refund-*)
**Impact: HIGH**
Refund creation, reason tracking, and failure handling. Missed failure webhooks mean customers never receive their money; missing reasons degrade analytics and dispute prevention.

### 3. Disputes (dispute-*)
**Impact: HIGH**
Dispute evidence submission, deadline management, and early fraud warning handling. Missing a deadline or submitting weak evidence means automatic loss and unrecoverable revenue.

### 4. Radar (radar-*)
**Impact: HIGH**
Fraud prevention data, 3DS rules, and Radar Sessions. Insufficient data degrades ML scoring; missing Radar Sessions removes device fingerprinting from fraud detection.

### 5. Balance (balance-*)
**Impact: MEDIUM**
Balance monitoring, reconciliation, and negative balance handling. Poor reconciliation leads to accounting discrepancies; unmonitored negative balances halt payouts.

### 6. Multi-Currency (currency-*)
**Impact: HIGH**
Zero-decimal currencies, minimum charge amounts, and amount formatting. Getting currency math wrong causes charges 100x too large/small or API rejections.
