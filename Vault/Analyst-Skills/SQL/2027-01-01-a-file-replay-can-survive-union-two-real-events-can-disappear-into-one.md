---
title: A file replay can survive UNION. Two real events can disappear into one.
date: '2027-01-01'
source: https://dev.to/journeysofar/a-file-replay-can-survive-union-two-real-events-can-disappear-into-one-2amd
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
- '[[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
status: unread
---

> **TL;DR:** A data engineering interview question. Three records arrive, each showing five shares. Would you report five, ten or fifteen shares? The morning file contains trade number seven from market X and trade number seven from…

## What’s new and why it matters
A data engineering interview question. Three records arrive, each showing five shares. Would you report five, ten or fifteen shares? The morning file contains trade number seven from market X and trade number seven from market Y. A second file repeats the record from market X. Each market assigns its own trade numbers. Within this batch, a market uses each number for just one trade. That gives us two trades and ten shares. Here is how a SQL UNION can give either wrong answer. It removes rows that match across every column you select. Keep the file name and the repeated trade looks different. Y…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/journeysofar/a-file-replay-can-survive-union-two-real-events-can-disappear-into-one-2amd

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
- [[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
