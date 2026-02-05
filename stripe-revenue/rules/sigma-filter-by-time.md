---
title: Always Include Time Filters in Sigma Queries
impact: MEDIUM
impactDescription: Queries without time filters scan the entire dataset and time out on large accounts
tags: sigma, sql, performance, queries
---

## Always Include Time Filters in Sigma Queries

Always add a `WHERE created >= ...` filter to Sigma queries. Without a time filter, the query scans your entire transaction history. On accounts with millions of transactions, this causes timeouts or extremely slow execution. Sigma's `created` column is the primary partition key -- filtering on it dramatically reduces scan time.

**Incorrect:**
```sql
-- Scans ALL historical data -- will time out on large accounts
SELECT count(*), sum(amount) / 100.0 AS total_revenue
FROM charges
WHERE status = 'succeeded';
```

**Correct:**
```sql
-- Scoped to last 30 days -- fast execution
SELECT count(*), sum(amount) / 100.0 AS total_revenue
FROM charges
WHERE created >= current_date - interval '30' day
  AND status = 'succeeded';
```

Reference: [Sigma performance](https://docs.stripe.com/sigma/queries)
