---
title: How do I update a JSON key or increment a counter in Postgres without losing
  updates?
date: '2026-12-24'
source: https://medium.com/@omqkhafi/how-do-i-update-a-json-key-or-increment-a-counter-in-postgres-without-losing-updates-1350c09b1bcf?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-21-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-19-your-sql-dump-is-already-a-dataset-converting-sql-to-csv-and-json-without-spinning-up-postgres]]'
- '[[2026-11-03-how-to-open-a-duckdb-duckdb-file-without-installing-duckdb]]'
- '[[2026-05-19-do-not-take-tpc-ds-benchmarks-for-compute-engines-like-apache-spark-at-face-value]]'
- '[[2026-06-08-power-bi-2026-feature-journey-key-updates-from-january-to-may]]'
- '[[2026-11-21-code-pasted-from-an-email-has-no-file-name-how-nitilo-tells-sql-from-c-from-yaml-anyway]]'
status: unread
---

> **TL;DR:** Short answer. Compute the new value inside the UPDATE, from the row Postgres has stored, instead of reading the value into your… Continue reading on Medium »

## What’s new and why it matters
Short answer. Compute the new value inside the UPDATE, from the row Postgres has stored, instead of reading the value into your… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@omqkhafi/how-do-i-update-a-json-key-or-increment-a-counter-in-postgres-without-losing-updates-1350c09b1bcf?source=rss------sql-5

## Related notes
- [[2026-12-21-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-19-your-sql-dump-is-already-a-dataset-converting-sql-to-csv-and-json-without-spinning-up-postgres]]
- [[2026-11-03-how-to-open-a-duckdb-duckdb-file-without-installing-duckdb]]
- [[2026-05-19-do-not-take-tpc-ds-benchmarks-for-compute-engines-like-apache-spark-at-face-value]]
- [[2026-06-08-power-bi-2026-feature-journey-key-updates-from-january-to-may]]
- [[2026-11-21-code-pasted-from-an-email-has-no-file-name-how-nitilo-tells-sql-from-c-from-yaml-anyway]]
