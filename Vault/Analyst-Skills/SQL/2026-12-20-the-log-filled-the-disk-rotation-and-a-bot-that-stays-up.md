---
title: 'The log filled the disk: rotation and a bot that stays up'
date: '2026-12-20'
source: https://dev.to/mamalubitlal/the-log-filled-the-disk-rotation-and-a-bot-that-stays-up-23do
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
- '[[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]'
- '[[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]'
status: unread
---

> **TL;DR:** The bot ran for a week, then did not start in the morning. The panel log is empty and the system journal says "No space left on device". One file is usually to blame: a log nobody cleaned. What happens when the disk is f…

## What’s new and why it matters
The bot ran for a week, then did not start in the morning. The panel log is empty and the system journal says "No space left on device". One file is usually to blame: a log nobody cleaned. What happens when the disk is full A log write fails, and the bot exits on the first uncaught error. SQLite answers database or disk is full : the bot cannot save its state. systemd starts the process, it exits again, and the loop repeats. Find the file first df - h / du - xh / var | sort - h | tail - 10 journalctl -- disk - usage ls - lh / var / log / mybot / One command per case: free space, who filled /va…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mamalubitlal/the-log-filled-the-disk-rotation-and-a-bot-that-stays-up-23do

## Related notes
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]
- [[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]
- [[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]
