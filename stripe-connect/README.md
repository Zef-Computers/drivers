# Stripe Connect Skill

An agent skill for building marketplace and platform payment flows with Stripe Connect.

## Description

This skill provides comprehensive guidance for implementing Stripe Connect, including connected account management, onboarding flows, charge routing, platform fees, payouts, OAuth integration, and compliance. It combines deep reference documentation with concise, actionable implementation rules.

## Structure

```
stripe-connect/
├── SKILL.md              # Main skill file loaded by the agent
├── metadata.json         # Version, organization, and source references
├── README.md             # This file
├── references/           # Deep reference documentation
│   ├── account-types.md  # Standard vs Express vs Custom accounts
│   ├── charge-flows.md   # Direct, destination, and SCT charges
│   ├── onboarding.md     # Account Links, embedded onboarding, KYC
│   ├── platform-fees.md  # Application fees, revenue splits
│   ├── payouts.md        # Payout schedules, instant payouts
│   ├── oauth.md          # OAuth flow for Standard accounts
│   └── compliance.md     # KYC, 1099 reporting, cross-border
└── rules/                # Concise implementation rules
    ├── _sections.md      # Rule categories and organization
    ├── _template.md      # Template for creating new rules
    ├── account-*.md      # Account type selection and creation rules
    ├── charge-*.md       # Charge flow and routing rules
    ├── onboard-*.md      # Onboarding implementation rules
    ├── fee-*.md          # Platform fee rules
    ├── payout-*.md       # Payout rules
    └── webhook-*.md      # Webhook rules
```

## Available References

| Reference | Description |
|-----------|-------------|
| `references/account-types.md` | Standard vs Express vs Custom: creation, capabilities, dashboard access, liability, migration |
| `references/charge-flows.md` | Direct, destination, and SCT charges: code examples, fund flows, refunds, disputes |
| `references/onboarding.md` | Account Links, embedded onboarding, refresh/return URLs, verification |
| `references/platform-fees.md` | Application fees, transfer amounts, fee calculation patterns, refunds |
| `references/payouts.md` | Payout schedules, instant payouts, manual payouts, cross-border, failures |
| `references/oauth.md` | OAuth authorization flow, token exchange, deauthorization, scopes |
| `references/compliance.md` | KYC requirements, identity verification, 1099 reporting, document uploads |

## Available Rules

Rules are organized by prefix:

- **account-** : Account type selection and creation
- **charge-** : Charge flow patterns and routing
- **onboard-** : Onboarding implementation
- **fee-** : Platform fee collection
- **payout-** : Payout configuration and monitoring
- **webhook-** : Webhook integration

Each rule contains a brief explanation, impact level, and Incorrect/Correct code examples.

## Installation

Add this skill to your Claude Code configuration:

```bash
# Copy to your skills directory
cp -r stripe-connect/ ~/.claude/skills/stripe-connect/

# Or add via the marketplace installer
stripe-skills install stripe-connect
```

## License

MIT
