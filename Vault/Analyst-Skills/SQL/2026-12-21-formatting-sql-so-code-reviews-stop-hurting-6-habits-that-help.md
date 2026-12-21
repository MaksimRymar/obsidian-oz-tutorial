---
title: 'Formatting SQL so code reviews stop hurting: 6 habits that help'
date: '2026-12-21'
source: https://dev.to/adeeltool/formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help-1dd8
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-05-27-why-your-sql-looks-like-a-mess-and-how-to-fix-it-in-seconds]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
status: unread
---

> **TL;DR:** Most SQL in code review is not wrong. It is just hard to read. A query pasted from a console, a migration squeezed onto one line, a join buried inside a subquery — the reviewer spends their attention decoding layout inst…

## What’s new and why it matters
Most SQL in code review is not wrong. It is just hard to read. A query pasted from a console, a migration squeezed onto one line, a join buried inside a subquery — the reviewer spends their attention decoding layout instead of checking logic. These six habits fix most of that, and none of them require a style guide longer than a sticky note. 1. One clause per line Put SELECT, FROM, JOIN, WHERE, GROUP BY and ORDER BY on their own lines. When each clause starts at the left margin, a reviewer can scan the shape of the query before reading any of it. Diffs also get smaller: changing a filter touch…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/adeeltool/formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help-1dd8

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-05-27-why-your-sql-looks-like-a-mess-and-how-to-fix-it-in-seconds]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
