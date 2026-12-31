---
title: Why did SQLite still return SQLITE_BUSY_SNAPSHOT after rollback?
date: '2026-12-30'
source: https://dev.to/mekala2745/why-did-sqlite-still-return-sqlitebusysnapshot-after-rollback-4l5e
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]'
- '[[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]'
- '[[2026-11-02-auditing-wpoptions-autoload-revisions-and-transients-before-you-clean-a-wordpress-database]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
status: unread
---

> **TL;DR:** The write that failed was on quota . The two cursors I had to close were reading audit . I’d have a hard time spotting that from the exception alone. By the time the second write failed, the other connection had committe…

## What’s new and why it matters
The write that failed was on quota . The two cursors I had to close were reading audit . I’d have a hard time spotting that from the exception alone. By the time the second write failed, the other connection had committed, rollback() had returned, and Python was telling me in_transaction was False . The useful log line turned out to be a pair of numbers. What does each connection see if I ask for the same row right now? The result I wanted was zero rows Say there’s one slot left. Two connections, A and B, try to claim it with the same statement. UPDATE quota SET used = 1 WHERE id = 1 AND used…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mekala2745/why-did-sqlite-still-return-sqlitebusysnapshot-after-rollback-4l5e

## Related notes
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]
- [[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]
- [[2026-11-02-auditing-wpoptions-autoload-revisions-and-transients-before-you-clean-a-wordpress-database]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
