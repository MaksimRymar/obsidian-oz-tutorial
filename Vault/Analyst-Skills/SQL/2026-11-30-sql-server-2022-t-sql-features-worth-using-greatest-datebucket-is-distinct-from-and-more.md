---
title: 'SQL Server 2022 T-SQL Features Worth Using: GREATEST, DATE_BUCKET, IS DISTINCT
  FROM and More'
date: '2026-11-30'
source: https://dev.to/lingamsuyambu/sql-server-2022-t-sql-features-worth-using-greatest-datebucket-is-distinct-from-and-more-2ijh
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]'
- '[[2026-11-15-sql-server-query-store-a-practical-beginners-guide]]'
- '[[2026-11-22-choosing-the-right-sql-server-data-types-and-why-it-matters-for-performance]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]'
- '[[2026-11-14-sql-server-statistics-explained-why-your-query-plans-go-wrong]]'
status: unread
---

> **TL;DR:** Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. SQL Server 2022 added a set of small T-SQL features that quietly remove years of workarounds. None of them are headline features, but yo…

## What’s new and why it matters
Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. SQL Server 2022 added a set of small T-SQL features that quietly remove years of workarounds. None of them are headline features, but you will use them every week once you know they exist. Most need database compatibility level 160 and are also available in Azure SQL Database. GREATEST and LEAST SELECT EmployeeID , GREATEST ( LastLogin , LastPayslipView , LastProfileEdit ) AS LastActivity , LEAST ( BasicPay , PayCap ) AS CappedPay FROM dbo . EmployeeActivity ; No more nested CASE expressions or VALUES tricks to…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lingamsuyambu/sql-server-2022-t-sql-features-worth-using-greatest-datebucket-is-distinct-from-and-more-2ijh

## Related notes
- [[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]
- [[2026-11-15-sql-server-query-store-a-practical-beginners-guide]]
- [[2026-11-22-choosing-the-right-sql-server-data-types-and-why-it-matters-for-performance]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]
- [[2026-11-14-sql-server-statistics-explained-why-your-query-plans-go-wrong]]
