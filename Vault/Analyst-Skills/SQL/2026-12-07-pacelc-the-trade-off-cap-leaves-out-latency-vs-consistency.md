---
title: 'PACELC: The Trade-off CAP Leaves Out, Latency vs Consistency'
date: '2026-12-07'
source: https://dev.to/abdeldjalilchougui/pacelc-the-trade-off-cap-leaves-out-latency-vs-consistency-589g
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-12-05-telling-an-interrupted-first-launch-from-a-lost-sqlite-store]]'
- '[[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-08-29-why-your-sql-server-database-is-slow-and-how-to-fix-it]]'
status: unread
---

> **TL;DR:** The CAP theorem tells you what a distributed database must give up during a network partition: consistency or availability. That is useful, but partitions are rare. Most of the time the network works fine, and CAP has no…

## What’s new and why it matters
The CAP theorem tells you what a distributed database must give up during a network partition: consistency or availability. That is useful, but partitions are rare. Most of the time the network works fine, and CAP has nothing to say about that time. Yet even on a healthy network, replicated databases make a choice on every request. PACELC , proposed by Daniel Abadi in 2010 and developed in a 2012 paper, names it. The statement PACELC reads like a sentence: If there is a P artition, choose between A vailability and C onsistency. E lse, choose between L atency and C onsistency. The first half is…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abdeldjalilchougui/pacelc-the-trade-off-cap-leaves-out-latency-vs-consistency-589g

## Related notes
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-12-05-telling-an-interrupted-first-launch-from-a-lost-sqlite-store]]
- [[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-08-29-why-your-sql-server-database-is-slow-and-how-to-fix-it]]
