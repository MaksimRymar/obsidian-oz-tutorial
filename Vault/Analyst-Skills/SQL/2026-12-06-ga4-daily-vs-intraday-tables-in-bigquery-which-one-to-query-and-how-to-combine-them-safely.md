---
title: 'GA4 daily vs intraday tables in BigQuery: which one to query (and how to combine
  them safely)'
date: '2026-12-06'
source: https://dev.to/logicalweb/ga4-daily-vs-intraday-tables-in-bigquery-which-one-to-query-and-how-to-combine-them-safely-gjc
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
status: unread
---

> **TL;DR:** The GA4 BigQuery export gives you two table families: events_YYYYMMDD (daily, finalised) and events_intraday_YYYYMMDD (streaming, preliminary). Most "why don't my numbers match?" incidents I get called into trace back to…

## What’s new and why it matters
The GA4 BigQuery export gives you two table families: events_YYYYMMDD (daily, finalised) and events_intraday_YYYYMMDD (streaming, preliminary). Most "why don't my numbers match?" incidents I get called into trace back to someone querying the wrong one — or, sneakier, querying events_* with a wildcard range that quietly includes today's intraday table. Here's the decision rule and the safe way to combine them. The rule Daily tables ( events_* ) are for final numbers. Yesterday and earlier, monthly reports, anything a stakeholder will quote. They're finalised — mostly. A few fields (new-user att…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/ga4-daily-vs-intraday-tables-in-bigquery-which-one-to-query-and-how-to-combine-them-safely-gjc

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
