# stripe-payments

A comprehensive agent skill for implementing Stripe payment acceptance. Covers the full spectrum of Stripe payment integrations from no-code Payment Links to fully custom Payment Element flows.

## What This Skill Covers

- **Payment Intents** - Creating, confirming, capturing, and managing payment lifecycle
- **Checkout Sessions** - Hosted and embedded checkout with line items, tax, shipping, discounts
- **Payment Element** - Stripe.js UI component with appearance theming and layout options
- **Payment Links** - No-code shareable payment URLs with QR codes and buy buttons
- **Payment Methods** - Cards, wallets (Apple/Google Pay), bank debits, BNPL, vouchers
- **3D Secure / SCA** - Authentication flows, exemptions, off-session recovery, mandate collection
- **Error Handling** - Decline codes, retry strategies, user-facing messages, webhook errors

## Structure

```
stripe-payments/
  SKILL.md              # Main skill file with priority table, quick reference, and decision tree
  metadata.json         # Version, organization, and reference URLs
  README.md             # This file (human documentation)
  rules/                # Concise implementation rules with code examples
    _sections.md        # Section ordering and impact definitions
    _template.md        # Template for creating new rules
    setup-*.md          # Initial integration setup rules
    intent-*.md         # PaymentIntent rules
    checkout-*.md       # Checkout Session rules
    element-*.md        # Payment Element rules
    security-*.md       # Security and 3DS rules
    error-*.md          # Error handling rules
    webhook-*.md        # Webhook rules
  references/           # Deep-dive reference documentation
    payment-intents.md  # PaymentIntent API deep dive
    checkout.md         # Checkout Sessions complete reference
    payment-element.md  # Payment Element integration guide
    payment-links.md    # Payment Links reference
    payment-methods.md  # All payment method types
    3d-secure.md        # 3D Secure and SCA reference
    error-handling.md   # Error types, decline codes, retry strategies
```

## How to Use

### Quick Implementation
Start with `SKILL.md` for the decision tree and quick reference. Follow the rules in `rules/` for correct implementation patterns.

### Deep Reference
When you need comprehensive details on a specific topic, consult the corresponding file in `references/`.

### Rules
Each rule in `rules/` provides:
- A brief explanation of why the pattern matters
- An **Incorrect** code example showing the common mistake
- A **Correct** code example showing the proper approach
- A reference link to official Stripe documentation

## Installation

Copy this directory into your `.claude/skills/` folder or reference it from your Claude configuration:

```
.claude/skills/stripe-payments/
```

## License

MIT
