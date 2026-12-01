---
title: Why your SELECT works but the same query in a procedure throws ORA-00942
date: '2026-12-01'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942-38jn
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-07-27-oracle-ora-01720-error-causes-and-solutions-complete-guide]]'
- '[[2026-06-29-oracle-ora-01031-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]'
- '[[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]'
- '[[2026-07-11-postgresql-42710-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
status: unread
---

> **TL;DR:** You run a SELECT in SQL*Plus and it works. You paste the exact same query into a stored procedure and it fails to compile with ORA-00942: table or view does not exist . The table is obviously there. Short answer: privile…

## What’s new and why it matters
You run a SELECT in SQL*Plus and it works. You paste the exact same query into a stored procedure and it fails to compile with ORA-00942: table or view does not exist . The table is obviously there. Short answer: privileges granted through a role are not visible inside definer's-rights PL/SQL (the default). I reproduced it on Oracle AI Database 26ai Free (23.26.3) in a container, checked the cause with a dictionary query, and applied the fix. Every output below is exactly what the database printed. Setup: grant SELECT through a role -- as lab_b (table owner) CREATE TABLE orders ( id NUMBER PRI…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942-38jn

## Related notes
- [[2026-07-27-oracle-ora-01720-error-causes-and-solutions-complete-guide]]
- [[2026-06-29-oracle-ora-01031-error-causes-and-solutions-complete-guide]]
- [[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]
- [[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]
- [[2026-07-11-postgresql-42710-error-causes-and-solutions-complete-guide]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
