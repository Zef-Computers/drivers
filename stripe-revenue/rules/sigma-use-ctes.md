---
title: Use CTEs for Complex Sigma Queries
impact: MEDIUM
impactDescription: Deeply nested subqueries are hard to debug, modify, and share with teammates
tags: sigma, sql, ctes, readability
---

## Use CTEs for Complex Sigma Queries

Use Common Table Expressions (CTEs with `WITH` clauses) instead of deeply nested subqueries for complex analytics. CTEs break logic into named, testable stages that are easier to understand, debug, and modify. This is especially important for shared Sigma queries that your finance or analytics team will maintain.

**Incorrect:**
```sql
-- Deeply nested subquery -- hard to debug and modify
SELECT segment, count(*), sum(avg_spend) / 100.0
FROM (
  SELECT customer_id, avg(total) AS avg_spend,
    CASE WHEN avg(total) > 100000 THEN 'enterprise'
         WHEN avg(total) > 10000 THEN 'mid-market'
         ELSE 'smb' END AS segment
  FROM (
    SELECT customer_id, sum(amount) AS total
    FROM charges
    WHERE status = 'succeeded'
      AND created >= current_date - interval '12' month
    GROUP BY customer_id, date_trunc('month', created)
  ) monthly
  GROUP BY customer_id
) segments
GROUP BY segment;
```

**Correct:**
```sql
WITH monthly_charges AS (
  SELECT
    customer_id,
    date_trunc('month', created) AS month,
    sum(amount) AS total_amount
  FROM charges
  WHERE status = 'succeeded'
    AND created >= current_date - interval '12' month
  GROUP BY 1, 2
),
customer_segments AS (
  SELECT
    customer_id,
    avg(total_amount) AS avg_monthly_spend,
    CASE
      WHEN avg(total_amount) > 100000 THEN 'enterprise'
      WHEN avg(total_amount) > 10000 THEN 'mid-market'
      ELSE 'smb'
    END AS segment
  FROM monthly_charges
  GROUP BY 1
)
SELECT
  segment,
  count(*) AS customer_count,
  sum(avg_monthly_spend) / 100.0 AS total_monthly_revenue
FROM customer_segments
GROUP BY 1
ORDER BY 3 DESC;
```

Reference: [Sigma SQL syntax](https://docs.stripe.com/sigma/queries)
