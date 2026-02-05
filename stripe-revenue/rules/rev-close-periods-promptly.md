---
title: Close Accounting Periods Promptly
impact: MEDIUM
impactDescription: Open periods allow backdated transactions to modify already-reviewed numbers
tags: revenue-recognition, accounting-periods, month-end, audit
---

## Close Accounting Periods Promptly

Close Revenue Recognition accounting periods within 15-30 days of the period end. Leaving periods open indefinitely allows backdated transactions (refunds, disputes, credit notes) to silently modify numbers your finance team has already reviewed. Use auto-close if your workflow supports it.

**Incorrect:**
```
// January period still open in April
// A late refund from January modifies January's recognized revenue
// Finance team discovers the discrepancy during quarterly review
// Result: re-review, potential restatement, audit complications
```

**Correct:**
```
// Configure auto-close in Dashboard:
// Dashboard -> Revenue Recognition -> Settings -> Auto-close periods
// Set to auto-close 30 days after period end

// OR close manually each month:
// Dashboard -> Revenue Recognition -> Accounting periods
// Close each period after completing your monthly review

// If corrections are needed after close:
// Reopen the period (creates adjustment entries for audit trail)
// Make corrections
// Re-close the period
```

Reference: [Accounting periods](https://docs.stripe.com/revenue-recognition/accounting-periods)
