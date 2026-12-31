---
title: Can Postgres tell a viewer from an editor? Building team permissions with RLS
date: '2026-12-31'
source: https://dev.to/wowsql/can-postgres-tell-a-viewer-from-an-editor-building-team-permissions-with-rls-5325
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-16-rls-is-on-why-can-bob-still-read-alices-notes]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
status: unread
---

> **TL;DR:** I'm Saravana, founder of WoWSQL Technologies Private Limited in Thoothukudi, Tamil Nadu. We build WoWSQL , a managed Postgres platform. Most Row Level Security tutorials stop at "users can only read their own rows". That…

## What’s new and why it matters
I'm Saravana, founder of WoWSQL Technologies Private Limited in Thoothukudi, Tamil Nadu. We build WoWSQL , a managed Postgres platform. Most Row Level Security tutorials stop at "users can only read their own rows". That works until someone asks to share the data. Suppose you're building an issue tracker with several boards. Viewers can read a board, editors can create tickets and edit their own, and admins can edit or delete any ticket on that board. Closed tickets should stay closed. Can Postgres enforce all of that without a custom authorization layer? Let's build it. I ran the SQL below on…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/wowsql/can-postgres-tell-a-viewer-from-an-editor-building-team-permissions-with-rls-5325

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-16-rls-is-on-why-can-bob-still-read-alices-notes]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
