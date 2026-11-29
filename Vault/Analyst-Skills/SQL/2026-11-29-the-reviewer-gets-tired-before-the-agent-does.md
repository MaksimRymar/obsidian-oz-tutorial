---
title: The reviewer gets tired before the agent does
date: '2026-11-29'
source: https://dev.to/robertpaschal/the-reviewer-gets-tired-before-the-agent-does-3kk5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-26-your-payment-webhook-will-arrive-twice-is-your-database-ready]]'
- '[[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]'
- '[[2026-05-23-create-table-alter-table-in-sql-schema-design-for-data-engineers]]'
- '[[2026-09-06-your-audit-log-is-probably-lying-to-you-postgres-18-fixes-it-in-one-statement]]'
- '[[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]'
- '[[2026-04-21-sql-nulls-demystified-what-they-are-and-how-to-handle-them]]'
status: unread
---

> **TL;DR:** The diff is green. The tests pass. Somewhere in the middle, a line now updates a row that used to be write-once. You scroll past it. You approve. Review is a person reading, and people get tired. An agent can produce the…

## What’s new and why it matters
The diff is green. The tests pass. Somewhere in the middle, a line now updates a row that used to be write-once. You scroll past it. You approve. Review is a person reading, and people get tired. An agent can produce the next diff as quickly as the first. Which rules can you make the database check on every write? Give retries a durable key Try this in a disposable Postgres database: CREATE TABLE sends ( id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY , idempotency_key text NOT NULL UNIQUE , recipient text NOT NULL , status text NOT NULL CHECK ( status IN ( 'queued' , 'sent' , 'failed' ) )…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/robertpaschal/the-reviewer-gets-tired-before-the-agent-does-3kk5

## Related notes
- [[2026-11-26-your-payment-webhook-will-arrive-twice-is-your-database-ready]]
- [[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]
- [[2026-05-23-create-table-alter-table-in-sql-schema-design-for-data-engineers]]
- [[2026-09-06-your-audit-log-is-probably-lying-to-you-postgres-18-fixes-it-in-one-statement]]
- [[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]
- [[2026-04-21-sql-nulls-demystified-what-they-are-and-how-to-handle-them]]
