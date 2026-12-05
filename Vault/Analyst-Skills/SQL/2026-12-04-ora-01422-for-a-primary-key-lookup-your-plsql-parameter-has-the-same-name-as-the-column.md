---
title: ORA-01422 for a primary key lookup? Your PL/SQL parameter has the same name
  as the column
date: '2026-12-04'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column-59mp
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#zendesk'
related:
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]'
- '[[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
status: unread
---

> **TL;DR:** The employee ID is the primary key, so the lookup can only ever find one row. And yet SELECT ... INTO fails with ORA-01422: exact fetch returned more than the requested number of rows . The cause: the parameter has the s…

## What’s new and why it matters
The employee ID is the primary key, so the lookup can only ever find one row. And yet SELECT ... INTO fails with ORA-01422: exact fetch returned more than the requested number of rows . The cause: the parameter has the same name as the column . I reproduced it on Oracle AI Database 26ai Free (23.26.3) and ran the check and the fix. All output below is real SQL*Plus output. Reproduce Three employees, and a function that returns a name for an ID. The parameter is called emp_id , same as the column. CREATE TABLE emp ( emp_id NUMBER PRIMARY KEY , ename VARCHAR2 ( 20 ) ) ; INSERT INTO emp VALUES (…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column-59mp

## Related notes
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]
- [[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
