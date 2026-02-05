# stripe-treasury

A comprehensive agent skill for building embedded financial services with Stripe Treasury. Covers the full Banking-as-a-Service (BaaS) stack: financial accounts, money movement, card issuing, crypto onramp, and compliance.

## What This Skill Covers

- **Financial Accounts** - Creating stored-value accounts, feature activation, balance types, account lifecycle
- **Money Movement** - InboundTransfer, OutboundPayment, OutboundTransfer, ReceivedCredit, ReceivedDebit, CreditReversal, IntraStripe flows
- **Financial Addresses** - ABA routing numbers, receiving funds via ACH and wire, address lifecycle
- **Card Issuing** - Cardholders, virtual/physical cards, spending controls, real-time authorization webhooks, disputes
- **Crypto Onramp** - Fiat-to-crypto widget integration, session management, supported currencies
- **Compliance** - KYC, FDIC deposit insurance, marketing rules, required disclosures, prohibited terminology
- **Transactions** - Transaction and TransactionEntry objects, reconciliation patterns, balance reporting

## Structure

```
stripe-treasury/
  SKILL.md              # Main skill file with priority table, quick reference, and money movement map
  metadata.json         # Version, organization, and reference URLs
  README.md             # This file (human documentation)
  rules/                # Concise implementation rules with code examples
    _sections.md        # Section ordering and impact definitions
    _template.md        # Template for creating new rules
    account-*.md        # Financial account rules
    money-*.md          # Money movement rules
    issuing-*.md        # Card issuing rules
    crypto-*.md         # Crypto onramp rules
    compliance-*.md     # Compliance rules
    webhook-*.md        # Webhook rules
  references/           # Deep-dive reference documentation
    financial-accounts.md   # Account lifecycle, features, balances
    money-movement.md       # All money movement objects and flows
    financial-addresses.md  # ABA routing, receiving funds
    issuing.md              # Cards, spending controls, authorizations
    crypto-onramp.md        # Fiat-to-crypto widget
    compliance.md           # KYC, FDIC, regulatory requirements
    transactions.md         # Transaction objects, reconciliation
```

## How to Use

### Quick Implementation
Start with `SKILL.md` for the money movement map, decision tree, and quick reference. Follow the rules in `rules/` for correct implementation patterns.

### Deep Reference
When you need comprehensive details on a specific topic, consult the corresponding file in `references/`.

### Rules
Each rule in `rules/` provides:
- A brief explanation of why the pattern matters
- An **Incorrect** code example showing the common mistake
- A **Correct** code example showing the proper approach
- A reference link to official Stripe documentation

## Prerequisites

Treasury requires Stripe Connect. Your platform must:
1. Be an approved Treasury platform (apply via Stripe dashboard)
2. Use Connect with connected accounts
3. Financial accounts are created per connected account

## Installation

Copy this directory into your `.claude/skills/` folder or reference it from your Claude configuration:

```
.claude/skills/stripe-treasury/
```

## License

MIT
