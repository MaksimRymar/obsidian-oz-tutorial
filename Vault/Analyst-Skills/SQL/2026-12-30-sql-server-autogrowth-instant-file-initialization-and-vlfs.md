---
title: SQL Server Autogrowth, Instant File Initialization and VLFs
date: '2026-12-30'
source: https://dev.to/lingamsuyambu/sql-server-autogrowth-instant-file-initialization-and-vlfs-35p5
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-30-sql-server-2022-t-sql-features-worth-using-greatest-datebucket-is-distinct-from-and-more]]'
- '[[2026-12-29-sql-server-log-shipping-setup-monitoring-and-failover]]'
- '[[2026-11-09-how-to-monitor-sql-server-agent-job-failures-alerts-queries-and-best-practices]]'
- '[[2026-12-17-sql-server-always-on-availability-groups-explained-for-beginners]]'
- '[[2026-12-18-tde-vs-always-encrypted-vs-dynamic-data-masking-sql-server-data-protection-compared]]'
- '[[2026-11-18-entity-framework-core-performance-8-common-mistakes-and-how-to-fix-them]]'
status: unread
---

> **TL;DR:** Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. Database files have to grow sometimes, but how they grow matters more than most people expect. A data file growing by 1 MB at a time cau…

## What’s new and why it matters
Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. Database files have to grow sometimes, but how they grow matters more than most people expect. A data file growing by 1 MB at a time causes constant pauses and fragmentation. A log file growing in small increments ends up with thousands of virtual log files that slow down backups, restores and recovery. And without instant file initialization , every growth makes users wait while Windows writes zeros to the disk. Three settings fix most of this. What the full guide covers 1. Set fixed, sensible autogrowth 2. Tu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lingamsuyambu/sql-server-autogrowth-instant-file-initialization-and-vlfs-35p5

## Related notes
- [[2026-11-30-sql-server-2022-t-sql-features-worth-using-greatest-datebucket-is-distinct-from-and-more]]
- [[2026-12-29-sql-server-log-shipping-setup-monitoring-and-failover]]
- [[2026-11-09-how-to-monitor-sql-server-agent-job-failures-alerts-queries-and-best-practices]]
- [[2026-12-17-sql-server-always-on-availability-groups-explained-for-beginners]]
- [[2026-12-18-tde-vs-always-encrypted-vs-dynamic-data-masking-sql-server-data-protection-compared]]
- [[2026-11-18-entity-framework-core-performance-8-common-mistakes-and-how-to-fix-them]]
