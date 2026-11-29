---
title: A dunning run with preview, interval and customer block - plain SQL in a Uniface
  service
date: '2026-11-29'
source: https://dev.to/f345345dfg/a-dunning-run-with-preview-interval-and-customer-block-plain-sql-in-a-uniface-service-328c
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
status: unread
---

> **TL;DR:** Payment reminders sound simple: find the overdue invoices, send a letter. In practice the person running the dunning wants to see first what will happen, some customers must never get a reminder (a dispute, a payment pla…

## What’s new and why it matters
Payment reminders sound simple: find the overdue invoices, send a letter. In practice the person running the dunning wants to see first what will happen, some customers must never get a reminder (a dispute, a payment plan, a key account), and nobody wants a second reminder two days after the first. This article walks through the dunning part of a small Uniface customer app: the selection rule, a preview that shows exactly what the run will do, a dunning block without a schema change, the run itself, and the tests. The reminders and letters themselves come from a dunning service that already ex…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/f345345dfg/a-dunning-run-with-preview-interval-and-customer-block-plain-sql-in-a-uniface-service-328c

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
