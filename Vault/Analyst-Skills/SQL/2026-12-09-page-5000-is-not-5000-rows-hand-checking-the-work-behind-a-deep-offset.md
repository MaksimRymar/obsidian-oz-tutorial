---
title: 'Page 5,000 Is Not 5,000 Rows: Hand-Checking the Work Behind a Deep OFFSET'
date: '2026-12-09'
source: https://dev.to/gitlab_3188/page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset-5c1i
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-08-budgeting-the-rows-offset-computes-a-pairing-exercise-for-deep-pages]]'
- '[[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]'
status: unread
---

> **TL;DR:** Page 5,000 Is Not 5,000 Rows: Hand-Checking the Work Behind a Deep OFFSET The practical question is why page 5,000 feels slow while page 3 feels instant. The page number is the wrong unit. The offset is the unit. And the…

## What’s new and why it matters
Page 5,000 Is Not 5,000 Rows: Hand-Checking the Work Behind a Deep OFFSET The practical question is why page 5,000 feels slow while page 3 feels instant. The page number is the wrong unit. The offset is the unit. And the offset is arithmetic you can do by hand. What the documentation actually commits to The official PostgreSQL LIMIT/OFFSET page makes four relevant statements ( docs ): Ordering LIMIT results uniquely makes page boundaries predictable. Combine a tied sort column with a unique key. OFFSET still requires the server to compute skipped rows. These ordering rules assume a given set o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gitlab_3188/page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset-5c1i

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-08-budgeting-the-rows-offset-computes-a-pairing-exercise-for-deep-pages]]
- [[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]
