---
title: 'Spring Data JPA N+1 queries: find them, fix them, test them'
date: '2026-11-29'
source: https://dev.to/duong_vu_849ad2e23c665cff/spring-data-jpa-n1-queries-find-them-fix-them-test-them-j03
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-04-backend-interview-question-why-does-loading-20-orders-run-21-queries]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** Originally published at Shipped Code . A list endpoint that answers instantly on your laptop can crawl once it meets real data, and the log fills up with near-identical select statements. In Spring Data JPA that is usual…

## What’s new and why it matters
Originally published at Shipped Code . A list endpoint that answers instantly on your laptop can crawl once it meets real data, and the log fills up with near-identical select statements. In Spring Data JPA that is usually the N+1 problem. In the example below, GET /authors returns 10 authors with 3 books each and runs 11 SQL statements. Loading the books in the same query brings it down to 1. TL;DR. Turn on the org.hibernate.SQL logger and look for 1 query for the list followed by N copies of the same child query. Fix it with left join fetch a.books or @EntityGraph (11 statements become 1), o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/duong_vu_849ad2e23c665cff/spring-data-jpa-n1-queries-find-them-fix-them-test-them-j03

## Related notes
- [[2026-11-04-backend-interview-question-why-does-loading-20-orders-run-21-queries]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
