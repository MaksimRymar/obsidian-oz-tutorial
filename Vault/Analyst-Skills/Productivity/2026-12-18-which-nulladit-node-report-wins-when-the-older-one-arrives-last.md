---
title: Which NULLADIT node report wins when the older one arrives last?
date: '2026-12-18'
source: https://dev.to/apesoft/which-nulladit-node-report-wins-when-the-older-one-arrives-last-6l0
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#tool'
related:
- '[[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]'
- '[[2026-11-09-as-of-is-not-the-same-as-current]]'
- '[[2026-11-27-postgresql-rewrites-your-check-constraints-which-schema-differences-are-real-drift]]'
- '[[2026-08-13-detecting-sqlite-full-table-scans-in-nodejs]]'
- '[[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]'
- '[[2026-08-21-which-sql-database-should-you-install]]'
status: unread
---

> **TL;DR:** Imagine you run a node for NULLADIT, a messenger. You stop the node at 12:00:08. Its “stopped” report reaches the status service first. At 12:00:10, a delayed report arrives saying the same node was public at 12:00:05. S…

## What’s new and why it matters
Imagine you run a node for NULLADIT, a messenger. You stop the node at 12:00:08. Its “stopped” report reaches the status service first. At 12:00:10, a delayed report arrives saying the same node was public at 12:00:05. Should the status switch back to public? In NULLADIT’s public reporting code, the stopped report stays on record. Assume both reports pass validation and signature verification. The database update compares the incoming observation time with the time already stored for that node and reporting key. For the delayed report, the database asks whether 12:00:08 is earlier than 12:00:0…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/apesoft/which-nulladit-node-report-wins-when-the-older-one-arrives-last-6l0

## Related notes
- [[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]
- [[2026-11-09-as-of-is-not-the-same-as-current]]
- [[2026-11-27-postgresql-rewrites-your-check-constraints-which-schema-differences-are-real-drift]]
- [[2026-08-13-detecting-sqlite-full-table-scans-in-nodejs]]
- [[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]
- [[2026-08-21-which-sql-database-should-you-install]]
