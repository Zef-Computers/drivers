# stripe-money-management

A comprehensive agent skill for managing Stripe money flows. Covers payouts, refunds, disputes, fraud prevention with Radar, balance operations, and multi-currency handling.

## What This Skill Covers

- **Payouts** - Standard, instant, and manual payouts; schedules; connected account payouts; failure handling
- **Refunds** - Full and partial refunds; by payment method; failure handling; cancellation; balance requirements
- **Disputes** - Dispute lifecycle; evidence submission by reason; Visa CE 3.0; early fraud warnings; inquiries vs chargebacks
- **Radar** - ML fraud scoring; custom rules engine; velocity checks; block/allow lists; manual reviews; Radar Sessions
- **Balance** - Available vs pending; balance transactions; fee details; reconciliation workflows; negative balance handling
- **Multi-Currency** - Presentment vs settlement currency; zero-decimal currencies; minimum charge amounts; exchange rates

## Structure

```
stripe-money-management/
  SKILL.md              # Main skill file with priority table, quick reference, and decision tree
  metadata.json         # Version, organization, and reference URLs
  README.md             # This file (human documentation)
  rules/                # Concise implementation rules with code examples
    _sections.md        # Section ordering and impact definitions
    _template.md        # Template for creating new rules
    payout-*.md         # Payout rules
    refund-*.md         # Refund rules
    dispute-*.md        # Dispute and chargeback rules
    radar-*.md          # Fraud prevention rules
    balance-*.md        # Balance management rules
    currency-*.md       # Multi-currency rules
  references/           # Deep-dive reference documentation
    payouts.md          # Payout types, schedules, failures, cross-border
    refunds.md          # Refund lifecycle, by payment method, failures
    disputes.md         # Dispute lifecycle, evidence fields, prevention
    radar.md            # ML scoring, rules engine, Radar for Fraud Teams
    balance.md          # Balance transactions, reconciliation, exports
    multi-currency.md   # Presentment/settlement currency, zero-decimal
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
.claude/skills/stripe-money-management/
```

## License

MIT
