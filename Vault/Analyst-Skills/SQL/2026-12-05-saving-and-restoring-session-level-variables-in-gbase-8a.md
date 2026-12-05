---
title: Saving and Restoring Session-Level Variables in GBase 8a
date: '2026-12-05'
source: https://dev.to/michaelfv/saving-and-restoring-session-level-variables-in-gbase-8a-42o6
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
related:
- '[[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]'
- '[[2026-11-26-getting-cluster-lock-and-failover-information-via-sql-in-gbase-8a]]'
- '[[2026-09-01-restore-of-database-failed-because-database-is-in-use-causes-solutions]]'
- '[[2026-08-10-oracle-ora-02096-error-causes-and-solutions-complete-guide]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-07-28-how-i-made-sure-you-cant-like-and-dislike-the-same-post-at-once]]'
status: unread
---

> **TL;DR:** Some parameters of the China-domestically developed GBase 8a MPP database from GBASE can be set at session level, so they affect only the current connection. Because connection pools reuse connections, a changed value ca…

## What’s new and why it matters
Some parameters of the China-domestically developed GBase 8a MPP database from GBASE can be set at session level, so they affect only the current connection. Because connection pools reuse connections, a changed value can leak into later SQL, so the safe pattern is to save the current value first, change it, then restore the saved value when done. Saving the current value Read the parameter with @@ and store it in a backup variable with set : gbase> select @@estimate_func_max_len; +-------------------------+ | @@estimate_func_max_len | +-------------------------+ | 0 | +-----------------------…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/saving-and-restoring-session-level-variables-in-gbase-8a-42o6

## Related notes
- [[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]
- [[2026-11-26-getting-cluster-lock-and-failover-information-via-sql-in-gbase-8a]]
- [[2026-09-01-restore-of-database-failed-because-database-is-in-use-causes-solutions]]
- [[2026-08-10-oracle-ora-02096-error-causes-and-solutions-complete-guide]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-07-28-how-i-made-sure-you-cant-like-and-dislike-the-same-post-at-once]]
