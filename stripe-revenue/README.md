# stripe-revenue

A comprehensive agent skill for implementing Stripe Revenue Recognition, Tax, Sigma analytics, financial reporting, and data pipelines. Covers financial compliance (ASC 606 / IFRS 15), automatic tax collection, custom SQL reporting, and data export patterns.

## What This Skill Covers

- **Revenue Recognition** - ASC 606 / IFRS 15 compliance, revenue schedules, deferred revenue tracking, waterfall reports, journal entries
- **Stripe Tax** - Automatic tax calculation and collection, tax registrations, tax codes, exemptions, reverse charge
- **Sigma** - Custom SQL analytics on Stripe data, scheduled queries, common query patterns (MRR, churn, cohort analysis)
- **Reporting** - Built-in financial reports, Report Runs API, payout reconciliation, balance reports
- **Data Pipeline** - Warehouse exports (Snowflake, Redshift), webhook-based sync, API pagination, reconciliation systems

## Structure

```
stripe-revenue/
  SKILL.md              # Main skill file with priority table, quick reference, and decision tree
  metadata.json         # Version, organization, and reference URLs
  README.md             # This file (human documentation)
  rules/                # Concise implementation rules with code examples
    _sections.md        # Section ordering and impact definitions
    _template.md        # Template for creating new rules
    rev-*.md            # Revenue recognition rules
    tax-*.md            # Tax calculation and collection rules
    sigma-*.md          # Sigma SQL query rules
    report-*.md         # Financial reporting rules
    pipeline-*.md       # Data pipeline and sync rules
  references/           # Deep-dive reference documentation
    revenue-recognition.md  # ASC 606/IFRS 15, schedules, waterfall, journal entries
    tax.md                  # Tax calculation, registrations, codes, exemptions
    sigma.md                # SQL analytics, common queries, scheduled reports
    reporting.md            # Balance reports, payout reconciliation, Report Runs API
    data-pipeline.md        # Warehouse exports, webhook sync, bulk API patterns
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
.claude/skills/stripe-revenue/
```

## License

MIT
