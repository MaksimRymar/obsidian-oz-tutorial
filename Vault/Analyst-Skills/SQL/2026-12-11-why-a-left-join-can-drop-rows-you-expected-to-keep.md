---
title: Why a LEFT JOIN can drop rows you expected to keep
date: '2026-12-11'
source: https://dev.to/here_fd851fd9777172/why-a-left-join-can-drop-rows-you-expected-to-keep-idd
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-11-10-inner-join-vs-left-join-which-rows-survive]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]'
- '[[2026-06-03-sql-order-by-nulls-firstlast-multi-column-sorts]]'
status: unread
---

> **TL;DR:** Suppose a report should show every clinic and its number of completed visits. Clinic 1 has a completed visit, clinic 2 has a cancelled visit, and clinic 3 has no visit rows. SELECT c . id , COUNT ( v . clinic_id ) AS com…

## What’s new and why it matters
Suppose a report should show every clinic and its number of completed visits. Clinic 1 has a completed visit, clinic 2 has a cancelled visit, and clinic 3 has no visit rows. SELECT c . id , COUNT ( v . clinic_id ) AS completed_visits FROM clinics AS c LEFT JOIN visits AS v ON v . clinic_id = c . id AND v . status = 'completed' GROUP BY c . id ORDER BY c . id ; The output is (1, 1), (2, 0), and (3, 0). Putting the status test in ON limits which visit rows can match. The LEFT JOIN still keeps every clinic. COUNT(v.clinic_id) ignores the NULLs produced for clinics without a completed visit, so th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/here_fd851fd9777172/why-a-left-join-can-drop-rows-you-expected-to-keep-idd

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-11-10-inner-join-vs-left-join-which-rows-survive]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]
- [[2026-06-03-sql-order-by-nulls-firstlast-multi-column-sorts]]
