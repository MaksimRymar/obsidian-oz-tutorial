---
title: '"permission denied" after GRANT ALL ON DATABASE: which grant is still missing'
date: '2026-12-24'
source: https://dev.to/dudko-dev/permission-denied-after-grant-all-on-database-which-grant-is-still-missing-4dbn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-02-before-i-let-an-ai-touch-my-database-i-spent-the-longest-time-on-one-line]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-07-28-why-schema-drift-goes-undetected]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
status: unread
---

> **TL;DR:** You create a role for the app, run GRANT ALL PRIVILEGES ON DATABASE shop TO app , Postgres answers GRANT , and the app's first statement comes back with permission denied . You look it up, add a grant, and get the next p…

## What’s new and why it matters
You create a role for the app, run GRANT ALL PRIVILEGES ON DATABASE shop TO app , Postgres answers GRANT , and the app's first statement comes back with permission denied . You look it up, add a grant, and get the next permission denied , for something else. The object named in the error tells you which grant is missing: the error what's missing the statement permission denied for schema public CREATE on the schema, or USAGE if you were only reading GRANT USAGE, CREATE ON SCHEMA public TO app; permission denied for table orders a privilege on the table GRANT SELECT, INSERT, UPDATE, DELETE ON A…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dudko-dev/permission-denied-after-grant-all-on-database-which-grant-is-still-missing-4dbn

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-02-before-i-let-an-ai-touch-my-database-i-spent-the-longest-time-on-one-line]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-07-28-why-schema-drift-goes-undetected]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
