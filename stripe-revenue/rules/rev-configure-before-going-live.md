---
title: Configure Revenue Recognition Before Going Live
impact: HIGH
impactDescription: Retroactive setup creates messy catch-up entries and complicates your first period close
tags: revenue-recognition, setup, asc-606, ifrs-15
---

## Configure Revenue Recognition Before Going Live

Set up Revenue Recognition rules, chart of accounts mapping, and accounting period start date before processing your first production charge. Retroactive configuration forces Stripe to reprocess all historical transactions, generates catch-up journal entries, and makes your first accounting period close significantly harder.

**Incorrect:**
```typescript
// Process charges for months, then enable Revenue Recognition later
const subscription = await stripe.subscriptions.create({
  customer: 'cus_xxx',
  items: [{ price: 'price_annual_pro' }],
});
// Months pass... then someone enables Revenue Recognition in Dashboard
// Result: messy retroactive entries, confused accounting team
```

**Correct:**
```typescript
// 1. Enable Revenue Recognition in Dashboard FIRST
//    Dashboard -> Settings -> Revenue Recognition
// 2. Set accounting period start date (fiscal year start)
// 3. Map chart of accounts to your GL account numbers
// 4. Configure treatment rules for your product types
// 5. THEN start processing charges

// Verify it is active before going live:
const report = await stripe.reporting.reportRuns.create({
  report_type: 'revenue_recognition.deferred_revenue_summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2026-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2026-02-01').getTime() / 1000),
  },
});
```

Reference: [Revenue Recognition setup](https://docs.stripe.com/revenue-recognition/get-started)
