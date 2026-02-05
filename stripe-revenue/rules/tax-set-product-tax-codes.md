---
title: Assign Specific Tax Codes to Products
impact: HIGH
impactDescription: Wrong tax code means incorrect tax rates -- SaaS and physical goods have very different treatments
tags: tax, products, tax-codes, classification
---

## Assign Specific Tax Codes to Products

Do not rely on the default tax code for all products. Different product types (SaaS, physical goods, digital downloads, services) have significantly different tax treatments across jurisdictions. A SaaS product (`txcd_10103001`) and tangible goods (`txcd_99999999`) may have a 10%+ rate difference in the same jurisdiction.

**Incorrect:**
```typescript
// No tax code -- uses account default, which may be wrong for this product type
const product = await stripe.products.create({
  name: 'Cloud Storage Pro',
});
```

**Correct:**
```typescript
const product = await stripe.products.create({
  name: 'Cloud Storage Pro',
  tax_code: 'txcd_10103001', // SaaS-specific tax code
});

// Common tax codes:
// txcd_10103001 - SaaS
// txcd_10101000 - Downloaded software
// txcd_99999999 - General tangible goods
// txcd_20030000 - General services
// txcd_10202000 - E-books / electronic publications
// txcd_10401100 - Digital audio/video
// txcd_00000000 - Nontaxable
```

Reference: [Tax codes](https://docs.stripe.com/tax/tax-codes)
