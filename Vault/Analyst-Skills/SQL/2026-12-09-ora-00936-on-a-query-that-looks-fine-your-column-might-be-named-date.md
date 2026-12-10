---
title: ORA-00936 on a query that looks fine? Your column might be named DATE
date: '2026-12-09'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date-6ka
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]'
- '[[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]'
- '[[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]'
status: unread
---

> **TL;DR:** You inherit a table from an old system, write a plain SELECT , and Oracle answers ORA-00936: missing expression . There is no trailing comma, no empty WHERE . One cause that is easy to miss: a column is literally named D…

## What’s new and why it matters
You inherit a table from an old system, write a plain SELECT , and Oracle answers ORA-00936: missing expression . There is no trailing comma, no empty WHERE . One cause that is easy to miss: a column is literally named DATE (created with double quotes), and DATE is a reserved word. I reproduced it on Oracle Database 23ai Free (23.26.3). All output below is real SQL*Plus output. Setup: a table with a column called "DATE" CREATE TABLE sales_log ( sale_id NUMBER , "DATE" DATE , amount NUMBER ) ; INSERT INTO sales_log VALUES ( 1 , DATE '2026-11-30' , 100 ) ; INSERT INTO sales_log VALUES ( 2 , DATE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date-6ka

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]
- [[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]
- [[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]
