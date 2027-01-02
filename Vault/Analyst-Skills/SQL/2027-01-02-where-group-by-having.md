---
title: 'WHERE وGROUP BY وHAVING: فلترة الأسطر وتجميعها وفلترة المجموعات'
date: '2027-01-02'
source: https://dev.to/abdeldjalilchougui/where-wgroup-by-whaving-fltr-lstr-wtjmyh-wfltr-lmjmwt-4k57
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-06-where-vs-group-by-vs-having-filtering-rows-grouping-them-filtering-groups]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-04-07-writing-sql-that-doesnt-come-back-to-haunt-you]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-04-07-postgresql-explain-analyze-reading-query-plans-like-a-pro]]'
status: unread
---

> **TL;DR:** ثلاث عبارات، استعلام واحد، ورسالة خطأ كلاسيكية: aggregate functions are not allowed in WHERE . الحل سهل بمجرد أن ترى أن العبارات الثلاث تعمل في مراحل مختلفة: WHERE تفلتر الأسطر ، قبل أي تجميع. GROUP BY تحول الأسطر المتبق…

## What’s new and why it matters
ثلاث عبارات، استعلام واحد، ورسالة خطأ كلاسيكية: aggregate functions are not allowed in WHERE . الحل سهل بمجرد أن ترى أن العبارات الثلاث تعمل في مراحل مختلفة: WHERE تفلتر الأسطر ، قبل أي تجميع. GROUP BY تحول الأسطر المتبقية إلى مجموعات ، سطر نتيجة لكل مجموعة. HAVING تفلتر المجموعات ، بعد حساب دوال التجميع (aggregates) مثل SUM و COUNT . جدول مثال واحد orders id | customer | city | status | amount ---+----------+---------+----------+------- 1 | Amina | Algiers | paid | 1200 2 | Karim | Oran | paid | 400 3 | Amina | Algiers | refunded | 800 4 | Sara | Algiers | paid | 2000 5 | Karim | Oran | paid…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abdeldjalilchougui/where-wgroup-by-whaving-fltr-lstr-wtjmyh-wfltr-lmjmwt-4k57

## Related notes
- [[2026-12-06-where-vs-group-by-vs-having-filtering-rows-grouping-them-filtering-groups]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-04-07-writing-sql-that-doesnt-come-back-to-haunt-you]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-04-07-postgresql-explain-analyze-reading-query-plans-like-a-pro]]
