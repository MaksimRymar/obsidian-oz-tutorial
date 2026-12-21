---
title: What is a vCore? What about serverless? A parallel PostgreSQL query on Azure
  and Fabric
date: '2026-12-21'
source: https://dev.to/franckpachot/what-is-a-vcore-what-about-serverless-a-parallel-postgresql-query-on-azure-and-fabric-10p6
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
- '[[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]'
- '[[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]'
- '[[2026-03-09-sql-window-functions-dont-have-to-be-scary]]'
status: unread
---

> **TL;DR:** How many CPUs does your database really have available to execute instructions at full speed? A modern processor contains multiple physical cores, often with simultaneous multithreading (SMT). SMT exposes multiple logica…

## What’s new and why it matters
How many CPUs does your database really have available to execute instructions at full speed? A modern processor contains multiple physical cores, often with simultaneous multithreading (SMT). SMT exposes multiple logical CPUs per core, each with its own architectural state but sharing execution resources. Two logical CPUs on the same core don't provide twice the computing power. Virtualization adds another level of abstraction. A virtual CPU (vCPU) can be scheduled on shared physical hardware, and its available CPU time may be limited by quotas. Cloud providers expose vCPUs or vCores, but the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/franckpachot/what-is-a-vcore-what-about-serverless-a-parallel-postgresql-query-on-azure-and-fabric-10p6

## Related notes
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]
- [[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]
- [[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]
- [[2026-03-09-sql-window-functions-dont-have-to-be-scary]]
