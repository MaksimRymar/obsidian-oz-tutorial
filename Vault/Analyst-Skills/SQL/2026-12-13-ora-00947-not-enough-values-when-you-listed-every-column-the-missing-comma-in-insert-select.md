---
title: 'ORA-00947 not enough values when you listed every column: the missing comma
  in INSERT ... SELECT'
date: '2026-12-13'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-00947-not-enough-values-when-you-listed-every-column-the-missing-comma-in-insert-select-57dm
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]'
- '[[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
status: unread
---

> **TL;DR:** An INSERT INTO ... SELECT backup job fails with ORA-00947: not enough values . Three target columns, three columns in the SELECT. Run the SELECT on its own and it works fine. The cause is one missing comma in the SELECT…

## What’s new and why it matters
An INSERT INTO ... SELECT backup job fails with ORA-00947: not enough values . Three target columns, three columns in the SELECT. Run the SELECT on its own and it works fine. The cause is one missing comma in the SELECT list. The next column name is read as a column alias. Reproduced on Oracle AI Database 26ai Free (23.26.3). Every output below is real SQL*Plus output. Setup CREATE TABLE emp ( emp_id NUMBER , emp_name VARCHAR2 ( 30 ) , dept_cd VARCHAR2 ( 10 ) ) ; CREATE TABLE emp_bak ( emp_id NUMBER , emp_name VARCHAR2 ( 30 ) , dept_cd VARCHAR2 ( 10 ) ) ; INSERT INTO emp VALUES ( 101 , 'Kim' ,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-00947-not-enough-values-when-you-listed-every-column-the-missing-comma-in-insert-select-57dm

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]
- [[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
