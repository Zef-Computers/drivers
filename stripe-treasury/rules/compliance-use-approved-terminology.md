---
title: Use Approved Terminology -- Never Say "Bank Account"
impact: HIGH
impactDescription: Using prohibited terms like "bank account" or "FDIC insured" can result in platform suspension or regulatory action
tags: compliance, marketing, terminology, fdic
---

## Use Approved Terminology -- Never Say "Bank Account"

Treasury financial accounts are stored-value accounts, not bank accounts. Your platform is a technology provider, not a bank. Specific language is mandated for FDIC insurance disclosures. Violations can result in platform suspension.

**Incorrect (prohibited terminology):**
```tsx
function AccountPage() {
  return (
    <div>
      <h1>Your Bank Account</h1>
      <p>Your deposits are FDIC insured up to $250,000.</p>
      <p>Powered by {platformName}, your trusted bank.</p>
    </div>
  );
}
```

**Correct (approved terminology):**
```tsx
function AccountPage() {
  return (
    <div>
      <h1>Your Financial Account</h1>
      <p>
        Funds are eligible for FDIC pass-through insurance up to $250,000,
        held at {bankPartnerName}, Member FDIC.
      </p>
      <p>
        {platformName} is a technology company, not a bank.
        Banking services provided by {bankPartnerName}, Member FDIC.
        Money transmission services provided by Stripe, Inc.
      </p>
    </div>
  );
}
```

Reference: [Treasury compliance requirements](https://docs.stripe.com/treasury/compliance)
