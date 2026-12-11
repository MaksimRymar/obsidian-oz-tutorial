---
title: 'PostgreSQL Migration Wiped a Column: Why Rename-in-One-Deploy Loses Data'
date: '2026-12-11'
source: https://dev.to/toolstackdev/postgresql-migration-wiped-a-column-why-rename-in-one-deploy-loses-data-36dd
domain: SQL
relevance: 🔴
tags:
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-08-13-zero-downtime-schema-changes-expandcontract-backfills-online-ddl]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
status: unread
---

> **TL;DR:** One deploy. Customers' new phone numbers vanished. How? This is INCIDENT #008 from Production Incident Room , our series of 30-second production bugs. This is the long version. Watch the 30-second version: The incident S…

## What’s new and why it matters
One deploy. Customers' new phone numbers vanished. How? This is INCIDENT #008 from Production Incident Room , our series of 30-second production bugs. This is the long version. Watch the 30-second version: The incident ShopForge, our fictional store, wanted a clearer column name: phone -> phone_number . A developer wrote one tidy Flyway migration and shipped it with the code change in the same release: -- V42__rename_phone.sql ALTER TABLE customer ADD COLUMN phone_number text ; UPDATE customer SET phone_number = phone ; ALTER TABLE customer DROP COLUMN phone ; It passed every test. In producti…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/toolstackdev/postgresql-migration-wiped-a-column-why-rename-in-one-deploy-loses-data-36dd

## Related notes
- [[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-08-13-zero-downtime-schema-changes-expandcontract-backfills-online-ddl]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
