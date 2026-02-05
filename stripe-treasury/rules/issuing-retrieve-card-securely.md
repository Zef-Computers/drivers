---
title: Use Sensitive Expand for Card Numbers (PCI Compliant)
impact: HIGH
impactDescription: Card numbers and CVCs are excluded by default for PCI compliance; incorrect retrieval exposes nothing or violates PCI
tags: issuing, card-details, security, pci
---

## Use Sensitive Expand for Card Numbers (PCI Compliant)

Virtual card details (number, CVC) require explicit expansion with `number` and `cvc`. These are intentionally omitted by default for security. Only retrieve full card details when the cardholder explicitly requests them, and never log or store them on your servers.

**Incorrect (retrieve without expand):**
```typescript
const card = await stripe.issuing.cards.retrieve(
  'ic_xxx',
  {},
  { stripeAccount: 'acct_xxx' }
);

// card.number is undefined
// card.cvc is undefined
console.log(card.number); // null
```

**Correct (expand sensitive fields when needed):**
```typescript
const card = await stripe.issuing.cards.retrieve(
  'ic_xxx',
  { expand: ['number', 'cvc'] },
  { stripeAccount: 'acct_xxx' }
);

// Only expose to the cardholder via secure channel
// Never log or persist these values
return {
  number: card.number,
  cvc: card.cvc,
  expMonth: card.exp_month,
  expYear: card.exp_year,
};
```

Reference: [Retrieve card details](https://docs.stripe.com/issuing/cards/virtual#retrieve-card-details)
