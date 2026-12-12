---
title: 'MySQL ERROR 1055 when you want the latest row per group: MAX() does not bring
  the other columns with it'
date: '2026-12-11'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-20m6
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-09-my-latest-20-issues-query-read-200000-rows-even-with-an-index-on-projectid]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
status: unread
---

> **TL;DR:** You want each customer's latest order and its amount, so you write MAX(order_date) and add amount next to it. MySQL answers with ERROR 1055 and a long message about only_full_group_by . The query looks reasonable, but it…

## What’s new and why it matters
You want each customer's latest order and its amount, so you write MAX(order_date) and add amount next to it. MySQL answers with ERROR 1055 and a long message about only_full_group_by . The query looks reasonable, but it is asking for something GROUP BY cannot give you. I reproduced it on MySQL 8.4. All output below is real mysql client output. Setup CREATE TABLE orders ( id INT PRIMARY KEY , customer_id INT , order_date DATE , amount INT ) ; INSERT INTO orders VALUES ( 1 , 10 , '2026-11-01' , 100 ) , ( 2 , 10 , '2026-11-20' , 200 ) , ( 3 , 20 , '2026-11-05' , 50 ) , ( 4 , 20 , '2026-11-03' ,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-20m6

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-09-my-latest-20-issues-query-read-200000-rows-even-with-an-index-on-projectid]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]
