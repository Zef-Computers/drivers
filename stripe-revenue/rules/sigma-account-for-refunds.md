---
title: Account for Refunds in Revenue Queries
impact: HIGH
impactDescription: Ignoring refunds overstates revenue and produces inaccurate financial metrics
tags: sigma, sql, revenue, refunds, accuracy
---

## Account for Refunds in Revenue Queries

Always subtract `amount_refunded` from `amount` when calculating revenue in Sigma. The `charges` table includes both the original amount and the refunded amount. Using just `sum(amount)` produces gross revenue that overstates what you actually collected. For net revenue, use `sum(amount - amount_refunded)`.

**Incorrect:**
```sql
-- Gross revenue only -- overstates actual revenue
SELECT
  date_format(created, '%Y-%m') AS month,
  sum(amount) / 100.0 AS revenue
FROM charges
WHERE status = 'succeeded'
  AND created >= current_date - interval '12' month
GROUP BY 1
ORDER BY 1;
```

**Correct:**
```sql
-- Net revenue -- accounts for partial and full refunds
SELECT
  date_format(created, '%Y-%m') AS month,
  sum(amount) / 100.0 AS gross_revenue,
  sum(amount_refunded) / 100.0 AS refunded,
  sum(amount - amount_refunded) / 100.0 AS net_revenue
FROM charges
WHERE status = 'succeeded'
  AND created >= current_date - interval '12' month
GROUP BY 1
ORDER BY 1;
```

Reference: [Sigma common queries](https://docs.stripe.com/sigma/queries)
