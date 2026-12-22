---
title: Analyzing 9,153 Real 2026 Building Permits (and the $74.3B Austin SQLite Double-Count
  Bug)
date: '2026-12-22'
source: https://dev.to/weio/analyzing-9153-real-2026-building-permits-and-the-743b-austin-sqlite-double-count-bug-1fj6
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]'
- '[[2026-08-18-the-duplicate-rows-query-you-re-google-every-six-weeks]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-10-21-free-sql-practice-why-sumdistinct-doesnt-fix-inflated-payment-totals]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** If you pull municipal building permit data from Austin's Socrata open data portal ( 3syk-w9eu ) and run SUM(total_job_valuation) , you are going to embarrass yourself in front of your stakeholders. We pulled 9,153 offici…

## What’s new and why it matters
If you pull municipal building permit data from Austin's Socrata open data portal ( 3syk-w9eu ) and run SUM(total_job_valuation) , you are going to embarrass yourself in front of your stakeholders. We pulled 9,153 official 2026 building permit records across Chicago, IL ( ydr8-5enu , permits >= $50,000 ) and Austin, TX ( 3syk-w9eu , Commercial Building Permits BP , 2026-01-01 through 2026-12-19 ) into a normalized SQLite database ( permits_2026.sqlite ) and ran the numbers. Here is the trap we caught immediately. The $74.3 Billion Austin Sub-Permit Inflation Bug In Austin's open data feed, pro…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/weio/analyzing-9153-real-2026-building-permits-and-the-743b-austin-sqlite-double-count-bug-1fj6

## Related notes
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]
- [[2026-08-18-the-duplicate-rows-query-you-re-google-every-six-weeks]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-10-21-free-sql-practice-why-sumdistinct-doesnt-fix-inflated-payment-totals]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
