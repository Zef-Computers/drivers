# stripe-billing

A comprehensive agent skill for implementing Stripe Billing. Covers subscriptions, invoicing, pricing models, usage-based billing, trials, customer portal, dunning, proration, coupons, and subscription schedules.

## What This Skill Covers

- **Pricing Models** - Flat-rate, per-unit, tiered (graduated and volume), package, and hybrid pricing
- **Subscription Lifecycle** - Create, update, cancel, pause, resume subscriptions via Checkout, Elements, or API
- **Usage-Based Billing** - Metered pricing, billing meters, usage records, aggregation methods, billing thresholds
- **Trials** - Free trials with/without payment method, trial conversion strategies, trial end behavior
- **Invoices** - Automatic and manual invoicing, hosted invoice page, collection methods, invoice customization
- **Customer Portal** - Self-service subscription management, deep links, multiple configurations
- **Dunning & Recovery** - Smart Retries, failed payment handling, retry schedules, revenue recovery automation
- **Coupons & Promotions** - Percentage and fixed discounts, promotion codes, stacking, redemption limits
- **Proration** - Mid-cycle upgrades/downgrades, proration behaviors, invoice previews
- **Subscription Schedules** - Phase-based automation, future price changes, introductory pricing periods

## Structure

```
stripe-billing/
  SKILL.md              # Main skill file with priority table, quick reference, and decision tree
  metadata.json         # Version, organization, and reference URLs
  README.md             # This file (human documentation)
  rules/                # Concise implementation rules with code examples
    _sections.md        # Section ordering and impact definitions
    _template.md        # Template for creating new rules
    sub-*.md            # Subscription lifecycle rules
    price-*.md          # Pricing model rules
    usage-*.md          # Usage-based billing rules
    trial-*.md          # Trial rules
    invoice-*.md        # Invoice rules
    portal-*.md         # Customer portal rules
    dunning-*.md        # Revenue recovery rules
    webhook-*.md        # Webhook rules
  references/           # Deep-dive reference documentation
    pricing-models.md   # Flat, tiered, per-unit, graduated, volume pricing
    subscription-lifecycle.md  # Create, update, cancel, pause, resume
    usage-based.md      # Metered billing, usage records, aggregation
    trials.md           # Free trials, trial conversion, trial management
    invoices.md         # Invoice lifecycle, customization, collection
    customer-portal.md  # Self-service configuration and customization
    dunning.md          # Smart retries, failed payment recovery
    coupons.md          # Coupons, promotion codes, discounts
    proration.md        # Mid-cycle changes, proration behavior
    schedules.md        # Subscription schedules, phases, automation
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
.claude/skills/stripe-billing/
```

## License

MIT
