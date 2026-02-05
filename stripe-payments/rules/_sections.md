# Rule Sections

Defines the ordering and impact levels for stripe-payments rules.

## Sections

### 1. Setup (setup-*)
**Impact: HIGH**
Initial integration setup patterns. Getting these wrong creates foundational issues that propagate through the entire payment flow.

### 2. Payment Intents (intent-*)
**Impact: HIGH**
PaymentIntent creation, confirmation, and lifecycle management. Core to all custom payment flows.

### 3. Checkout Sessions (checkout-*)
**Impact: HIGH**
Checkout Session configuration and fulfillment. The recommended integration path for most applications.

### 4. Payment Element (element-*)
**Impact: MEDIUM**
Payment Element mounting, theming, and form submission. UI-layer concerns that affect customer experience.

### 5. Security (security-*)
**Impact: HIGH**
3D Secure, SCA compliance, client secret handling, and mandate collection. Critical for regulatory compliance and fraud prevention.

### 6. Error Handling (error-*)
**Impact: HIGH**
Error classification, decline codes, retry strategies, and user-facing messages. Essential for production reliability.

### 7. Webhooks (webhook-*)
**Impact: HIGH**
Webhook signature verification, event handling, and fulfillment logic. The backbone of reliable payment processing.
