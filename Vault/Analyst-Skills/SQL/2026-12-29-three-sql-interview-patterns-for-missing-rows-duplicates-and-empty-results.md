---
title: Three SQL interview patterns for missing rows, duplicates and empty results
date: '2026-12-29'
source: https://dev.to/shekhar_bhardwaj_33df7e30/three-sql-interview-patterns-for-missing-rows-duplicates-and-empty-results-3j9f
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-12-29-database-and-debugging-questions-to-practice-before-an-engineering-interview]]'
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
- '[[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
status: unread
---

> **TL;DR:** Find what's missing with a left join Classic problem: "Customers Who Never Order." You have a Customers table and an Orders table. Return customers with no orders. SELECT c . name AS Customers FROM Customers c LEFT JOIN…

## What’s new and why it matters
Find what's missing with a left join Classic problem: "Customers Who Never Order." You have a Customers table and an Orders table. Return customers with no orders. SELECT c . name AS Customers FROM Customers c LEFT JOIN Orders o ON o . customerId = c . id WHERE o . id IS NULL ; The left join keeps every customer. Customers with no orders get NULLs on the right side, and the WHERE keeps only those. Group and filter with HAVING Classic problem: "Duplicate Emails." Return every email that appears more than once. SELECT email AS Email FROM Person GROUP BY email HAVING COUNT (*) > 1; WHERE filters…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/shekhar_bhardwaj_33df7e30/three-sql-interview-patterns-for-missing-rows-duplicates-and-empty-results-3j9f

## Related notes
- [[2026-12-29-database-and-debugging-questions-to-practice-before-an-engineering-interview]]
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
- [[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
