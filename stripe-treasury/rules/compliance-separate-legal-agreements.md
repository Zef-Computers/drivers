---
title: Present Legal Agreements Separately, Not Bundled
impact: HIGH
impactDescription: Bundling Treasury ToS with platform terms violates regulatory requirements and invalidates user acceptance
tags: compliance, legal, terms-of-service
---

## Present Legal Agreements Separately, Not Bundled

Treasury Terms of Service must be presented separately from your platform's general terms. Users must have the opportunity to review and accept each agreement individually: Connected Account Agreement, Treasury ToS, and Issuing Terms (if applicable).

**Incorrect (bundled agreements):**
```tsx
function OnboardingStep() {
  return (
    <div>
      <input type="checkbox" id="terms" />
      <label htmlFor="terms">
        I agree to the Terms of Service, Privacy Policy, and Treasury Terms
      </label>
      {/* Single checkbox for all agreements -- not allowed */}
    </div>
  );
}
```

**Correct (separate agreements):**
```tsx
function OnboardingStep() {
  const [platformTerms, setPlatformTerms] = useState(false);
  const [treasuryTerms, setTreasuryTerms] = useState(false);
  const [issuingTerms, setIssuingTerms] = useState(false);

  return (
    <div>
      <div>
        <input type="checkbox" checked={platformTerms} onChange={(e) => setPlatformTerms(e.target.checked)} />
        <label>I agree to the <a href="/terms">Platform Terms of Service</a></label>
      </div>
      <div>
        <input type="checkbox" checked={treasuryTerms} onChange={(e) => setTreasuryTerms(e.target.checked)} />
        <label>I agree to the <a href="/treasury-terms">Treasury Terms of Service</a></label>
      </div>
      <div>
        <input type="checkbox" checked={issuingTerms} onChange={(e) => setIssuingTerms(e.target.checked)} />
        <label>I agree to the <a href="/issuing-terms">Issuing Terms of Service</a></label>
      </div>
    </div>
  );
}
```

Reference: [Treasury legal agreements](https://docs.stripe.com/treasury/compliance#legal-agreements)
