---
title: 'Exactly-Once Is a Lie: Idempotent Ingestion in Postgres, Measured'
date: '2026-12-17'
source: https://dev.to/polliog/exactly-once-is-a-lie-idempotent-ingestion-in-postgres-measured-anc
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
- '[[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
status: unread
---

> **TL;DR:** Your queue promises exactly-once . Your events table has duplicates anyway. Nobody lied to you, exactly. Kafka's exactly-once semantics are real, but they cover reads and writes inside Kafka . SQS FIFO deduplicates, but…

## What’s new and why it matters
Your queue promises exactly-once . Your events table has duplicates anyway. Nobody lied to you, exactly. Kafka's exactly-once semantics are real, but they cover reads and writes inside Kafka . SQS FIFO deduplicates, but only within a 5-minute window. The moment a consumer writes into a database, you're back to the oldest guarantee there is: at-least-once . The ack gets lost and the producer retries. The consumer crashes after the insert and before committing its offset. Someone replays the last hour after an incident. So "exactly-once" in practice means at-least-once delivery plus a write that…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/polliog/exactly-once-is-a-lie-idempotent-ingestion-in-postgres-measured-anc

## Related notes
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]
- [[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
