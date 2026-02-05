# Rule Sections

Defines the ordering and impact levels for stripe-revenue rules.

## Sections

### 1. Tax (tax-*)
**Impact: HIGH**
Stripe Tax configuration, registration, and calculation patterns. Getting these wrong results in incorrect tax collection, compliance violations, and potential penalties.

### 2. Revenue Recognition (rev-*)
**Impact: HIGH**
ASC 606 / IFRS 15 revenue recognition setup and configuration. Incorrect setup leads to misstated financials, failed audits, and restatement risk.

### 3. Reporting (report-*)
**Impact: MEDIUM**
Financial report generation and reconciliation patterns. Errors here cause delayed month-end close and reconciliation failures.

### 4. Sigma (sigma-*)
**Impact: MEDIUM**
SQL query patterns for Stripe data analytics. Poor query practices lead to timeouts, incorrect metrics, and wasted time.

### 5. Data Pipeline (pipeline-*)
**Impact: HIGH**
Webhook sync, data export, and reconciliation patterns. Failures here cause data loss, duplicates, and inconsistent financial records.
