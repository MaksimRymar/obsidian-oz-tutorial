---
title: Before upgrading PostgreSQL, inventory the server and its extensions
date: '2026-12-27'
source: https://dev.to/ricco020/before-upgrading-postgresql-inventory-the-server-and-its-extensions-4ppi
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-01-restore-of-database-failed-because-database-is-in-use-causes-solutions]]'
- '[[2026-11-11-exchange-rates-api-data-in-a-database-schema-indexes-and-as-of-queries]]'
- '[[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]'
- '[[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]'
- '[[2026-06-03-read-this-before-you-deploy-python-on-railway]]'
status: unread
---

> **TL;DR:** psql --version tells you the version of your local client. It does not necessarily tell you which PostgreSQL version runs on the server your application uses. Before planning an upgrade, connect to the target database an…

## What’s new and why it matters
psql --version tells you the version of your local client. It does not necessarily tell you which PostgreSQL version runs on the server your application uses. Before planning an upgrade, connect to the target database and ask the server itself: SELECT current_database ( ) , current_setting ( 'server_version' ) AS server_version ; Run this against each environment you intend to change. Check that the connection really points at the intended host and database. Credentials and connection strings should stay out of public logs. Record the extensions, database by database While connected to each ap…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ricco020/before-upgrading-postgresql-inventory-the-server-and-its-extensions-4ppi

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-01-restore-of-database-failed-because-database-is-in-use-causes-solutions]]
- [[2026-11-11-exchange-rates-api-data-in-a-database-schema-indexes-and-as-of-queries]]
- [[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]
- [[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]
- [[2026-06-03-read-this-before-you-deploy-python-on-railway]]
