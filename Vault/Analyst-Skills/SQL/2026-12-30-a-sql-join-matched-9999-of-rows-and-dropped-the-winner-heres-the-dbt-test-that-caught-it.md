---
title: A SQL JOIN Matched 99.99% of Rows and Dropped the Winner. Here's the dbt Test
  That Caught It
date: '2026-12-30'
source: https://dev.to/arisyndata/a-sql-join-matched-9999-of-rows-and-dropped-the-winner-heres-the-dbt-test-that-caught-it-4gjg
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
status: unread
---

> **TL;DR:** I asked for the top three schools by score. My query returned River (94%), Lake (91%) and Pine (87%). I checked all three scores against the source. Every one was correct. Maple scored 98%. It never made the list. The bu…

## What’s new and why it matters
I asked for the top three schools by score. My query returned River (94%), Lake (91%) and Pine (87%). I checked all three scores against the source. Every one was correct. Maple scored 98%. It never made the list. The bug took one character to introduce. Maple’s ID was 04271 in the school directory and 4271 in the scores feed. Both columns were strings, so an inner JOIN quietly dropped Maple before ORDER BY ran. I got the idea from AWS’s Redshift Metadata Discovery walkthrough . The authors restored leading zeros in 211 school codes while preparing the data. Their example returned the expected…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arisyndata/a-sql-join-matched-9999-of-rows-and-dropped-the-winner-heres-the-dbt-test-that-caught-it-4gjg

## Related notes
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
