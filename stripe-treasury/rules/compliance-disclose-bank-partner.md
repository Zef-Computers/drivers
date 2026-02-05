---
title: Always Disclose the Bank Partner and Stripe's Role
impact: HIGH
impactDescription: Missing bank partner identification violates regulatory requirements and can trigger compliance review
tags: compliance, disclosures, bank-partner
---

## Always Disclose the Bank Partner and Stripe's Role

All marketing materials and product pages must identify three entities: your platform (technology provider), the bank partner (holds funds, Member FDIC), and Stripe (licensed money transmitter). This three-party disclosure is required on every page that references financial account features.

**Incorrect (hide bank partner):**
```tsx
function Footer() {
  return (
    <footer>
      <p>{platformName} provides financial services for your business.</p>
      {/* Missing: bank partner name, Stripe's role */}
    </footer>
  );
}
```

**Correct (full disclosure):**
```tsx
function Footer() {
  return (
    <footer className="legal-disclosures">
      <p>
        {platformName} is a technology company, not a bank or money transmitter.
        Banking services are provided by {bankPartnerName}, Member FDIC.
        Money transmission services are provided by Stripe, Inc.,
        a licensed money transmitter.
      </p>
      <p>
        Funds held in your {platformName} account are eligible for FDIC
        pass-through insurance up to $250,000.
      </p>
    </footer>
  );
}
```

Reference: [Platform disclosure obligations](https://docs.stripe.com/treasury/compliance#required-disclosures)
