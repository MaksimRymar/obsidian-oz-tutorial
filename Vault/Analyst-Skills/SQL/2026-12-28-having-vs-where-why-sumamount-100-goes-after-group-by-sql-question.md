---
title: 'HAVING vs WHERE: Why SUM(amount) > 100 Goes After GROUP BY (SQL Question)'
date: '2026-12-28'
source: https://dev.to/no_by/having-vs-where-why-sumamount-100-goes-after-group-by-sql-question-2h98
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]'
status: unread
---

> **TL;DR:** The report that counts the wrong people A sales analyst is asked for a simple list: every customer whose total spending is above 100. She writes a GROUP BY customer_id , adds a WHERE SUM(amount) > 100 , and gets a syntax…

## What’s new and why it matters
The report that counts the wrong people A sales analyst is asked for a simple list: every customer whose total spending is above 100. She writes a GROUP BY customer_id , adds a WHERE SUM(amount) > 100 , and gets a syntax error. A colleague suggests moving the filter into the WHERE clause as WHERE amount > 100 , which runs but answers a different question. The difference between those two attempts is the difference between WHERE and HAVING . The practice question Given the following table: orders(customer_id, amount) 1, 50 1, 70 2, 30 2, 80 3, 100 Which query returns only customers whose total…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/no_by/having-vs-where-why-sumamount-100-goes-after-group-by-sql-question-2h98

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]
