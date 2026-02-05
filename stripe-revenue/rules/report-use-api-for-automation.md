---
title: Use Report Runs API for Automated Report Generation
impact: MEDIUM
impactDescription: Manual Dashboard downloads do not scale and break automated accounting workflows
tags: reporting, api, automation, report-runs
---

## Use Report Runs API for Automated Report Generation

Use the Report Runs API (`stripe.reporting.reportRuns.create()`) to generate financial reports programmatically instead of downloading them manually from the Dashboard. Reports are asynchronous -- always poll for completion or use the `reporting.report_run.succeeded` webhook. Manual downloads break automated month-end close processes.

**Incorrect:**
```typescript
// Manual process: download CSV from Dashboard every month
// Dashboard -> Reports -> Balance -> Export -> Download CSV
// Then manually upload to accounting system
// This breaks when someone forgets or is on vacation
```

**Correct:**
```typescript
// Automated: generate and download via API
const reportRun = await stripe.reporting.reportRuns.create({
  report_type: 'balance.summary.1',
  parameters: {
    interval_start: Math.floor(new Date('2026-01-01').getTime() / 1000),
    interval_end: Math.floor(new Date('2026-02-01').getTime() / 1000),
    currency: 'usd',
  },
});

// Poll until ready
let run = reportRun;
while (run.status === 'pending') {
  await new Promise(resolve => setTimeout(resolve, 5000));
  run = await stripe.reporting.reportRuns.retrieve(run.id);
}

if (run.status === 'succeeded') {
  const response = await fetch(run.result!.url!, {
    headers: { Authorization: `Bearer ${process.env.STRIPE_SECRET_KEY}` },
  });
  const csv = await response.text();
  await ingestToAccountingSystem(csv);
}
```

Reference: [Report Runs API](https://docs.stripe.com/reports/api)
