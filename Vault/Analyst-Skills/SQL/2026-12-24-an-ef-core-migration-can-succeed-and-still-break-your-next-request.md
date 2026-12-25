---
title: An EF Core migration can succeed and still break your next request
date: '2026-12-24'
source: https://dev.to/erenemrearik/an-ef-core-migration-can-succeed-and-still-break-your-next-request-2dh1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]'
- '[[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]'
- '[[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]'
- '[[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
status: unread
---

> **TL;DR:** Imagine two versions of an ASP.NET Core service sharing one SQL Server database. Version 2 has stopped using Customers.Email . Version 1 is still handling requests while the new instances come online. Now the migration r…

## What’s new and why it matters
Imagine two versions of an ASP.NET Core service sharing one SQL Server database. Version 2 has stopped using Customers.Email . Version 1 is still handling requests while the new instances come online. Now the migration runs successfully. ALTER TABLE Customers DROP COLUMN Email ; A request lands on version 1. Its EF Core model still maps Email , so loading a customer can generate a query like this one. SELECT [ c ] . [ Id ] , [ c ] . [ Email ] , [ c ] . [ Name ] FROM [ Customers ] AS [ c ] WHERE [ c ] . [ Id ] = @id ; SQL Server rejects the query with Invalid column name 'Email' . The handler m…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/erenemrearik/an-ef-core-migration-can-succeed-and-still-break-your-next-request-2dh1

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]
- [[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]
- [[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]
- [[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
