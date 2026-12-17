---
title: Offset pagination lies when the rows move.
date: '2026-12-17'
source: https://dev.to/robertpaschal/offset-pagination-lies-when-the-rows-move-4g2f
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
related:
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]'
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-09-25-if-a-list-endpoint-returns-exactly-as-many-rows-as-you-asked-for-you-have-a-bug]]'
status: unread
---

> **TL;DR:** Page two is not a place. It is a count: skip the first twenty rows, show me the next twenty. That works right up until a new row lands at the top while someone is reading page one. Now page two starts one row early, and…

## What’s new and why it matters
Page two is not a place. It is a count: skip the first twenty rows, show me the next twenty. That works right up until a new row lands at the top while someone is reading page one. Now page two starts one row early, and the reader sees the same item twice — or worse, never sees the one that slid off the end. The bug is not in the query. The query did exactly what I asked. The bug is in the question: I asked for a position in a list that does not sit still. So for any feed that grows while people read it, I paginate by cursor instead: give me the rows after this one. The cursor names a real row…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/robertpaschal/offset-pagination-lies-when-the-rows-move-4g2f

## Related notes
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-09-25-if-a-list-endpoint-returns-exactly-as-many-rows-as-you-asked-for-you-have-a-bug]]
