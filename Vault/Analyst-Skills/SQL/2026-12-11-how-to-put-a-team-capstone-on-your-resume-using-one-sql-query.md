---
title: How to put a team capstone on your resume using one SQL query
date: '2026-12-11'
source: https://dev.to/larbisahli_/how-to-put-a-team-capstone-on-your-resume-using-one-sql-query-l2j
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#tutorial'
related:
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
- '[[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
status: unread
---

> **TL;DR:** A four-person team builds a campus room-booking dashboard. One student owns the SQL behind a chart of daily room usage. What can that student honestly put on a resume? Start with the bug that almost made it into the demo…

## What’s new and why it matters
A four-person team builds a campus room-booking dashboard. One student owns the SQL behind a chart of daily room usage. What can that student honestly put on a resume? Start with the bug that almost made it into the demo. Tuesday had zero bookings. The chart connected Monday to Wednesday as if Tuesday had never existed. Reproduce the missing day Try this self-contained example in SQLite. The calendar deliberately includes a day with no matching booking. The sample data uses one row per booking and already-normalized local dates. WITH days ( day ) AS ( VALUES ( '2025-04-07' ) , ( '2025-04-08' )…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/larbisahli_/how-to-put-a-team-capstone-on-your-resume-using-one-sql-query-l2j

## Related notes
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
- [[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
