---
title: Database and debugging questions to practice before an engineering interview
date: '2026-12-29'
source: https://dev.to/shekhar_bhardwaj_bd931ccb/database-and-debugging-questions-to-practice-before-an-engineering-interview-2m41
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-03-12-sql-join-tutorial-inner-left-right-full-outer-explained]]'
status: unread
---

> **TL;DR:** Databases and SQL questions What is an index, and what does it cost? An index makes reads faster by keeping a sorted structure, often a B-tree. It costs extra storage and slows down writes. Find the second-highest salary…

## What’s new and why it matters
Databases and SQL questions What is an index, and what does it cost? An index makes reads faster by keeping a sorted structure, often a B-tree. It costs extra storage and slows down writes. Find the second-highest salary. SELECT MAX ( salary ) AS second_highest FROM employees WHERE salary < ( SELECT MAX ( salary ) FROM employees ) ; For the N-th highest, use DENSE_RANK() in a subquery. What is the difference between INNER JOIN and LEFT JOIN? INNER JOIN returns only matching rows. LEFT JOIN returns every row from the left table, with nulls where there is no match. What does ACID mean? Atomicity…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/shekhar_bhardwaj_bd931ccb/database-and-debugging-questions-to-practice-before-an-engineering-interview-2m41

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-03-12-sql-join-tutorial-inner-left-right-full-outer-explained]]
