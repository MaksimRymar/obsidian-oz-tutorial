---
title: My hourly upsert sync used 2.4 million IDs for a 100,000-row table in one day
date: '2026-12-07'
source: https://dev.to/muhammad_adnan_61b78b9816/my-hourly-upsert-sync-used-24-million-ids-for-a-100000-row-table-in-one-day-10ji
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-14-postgresql]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
status: unread
---

> **TL;DR:** Syncing data from somewhere else (a supplier catalog, a CRM, a payment provider) usually ends in an upsert: INSERT INTO products ( ext_id , name , price ) SELECT ext_id , name , price FROM feed ON CONFLICT ( ext_id ) DO…

## What’s new and why it matters
Syncing data from somewhere else (a supplier catalog, a CRM, a payment provider) usually ends in an upsert: INSERT INTO products ( ext_id , name , price ) SELECT ext_id , name , price FROM feed ON CONFLICT ( ext_id ) DO UPDATE SET name = EXCLUDED . name , price = EXCLUDED . price , updated_at = now ( ) ; Run it every hour and the table always matches the feed. It's idempotent, it's one statement, and it's what most ORMs generate for "upsert". I measured what a day of it does. The setup PostgreSQL 16, default settings. A feed of 100,000 products, synced into a products table with id serial PRIM…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/muhammad_adnan_61b78b9816/my-hourly-upsert-sync-used-24-million-ids-for-a-100000-row-table-in-one-day-10ji

## Related notes
- [[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-14-postgresql]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
