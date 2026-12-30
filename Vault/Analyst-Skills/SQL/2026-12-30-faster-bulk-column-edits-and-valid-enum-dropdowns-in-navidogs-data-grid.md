---
title: Faster bulk column edits and valid ENUM dropdowns in Navidog's data grid
date: '2026-12-30'
source: https://dev.to/antocl/faster-bulk-column-edits-and-valid-enum-dropdowns-in-navidogs-data-grid-1c9f
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-25-exporting-tables-and-query-results-to-formatted-excel-csv-sql-or-another-server-in-navidog]]'
- '[[2026-08-21-which-sql-database-should-you-install]]'
- '[[2026-08-31-how-i-made-sql-run-inside-a-single-offline-html-file-no-wasm]]'
- '[[2026-02-28-database-indexing-made-easy-sql-vs-mongodb]]'
- '[[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]'
- '[[2026-11-25-dont-hard-code-your-statuses-a-practical-common-codes-table-design]]'
status: unread
---

> **TL;DR:** Updating an entire column across a table page or filtering an ENUM status column by hand is easy to get wrong: a single typo in a free-text input ( shiped instead of shipped ) fails on save or silently returns zero rows.…

## What’s new and why it matters
Updating an entire column across a table page or filtering an ENUM status column by hand is easy to get wrong: a single typo in a free-text input ( shiped instead of shipped ) fails on save or silently returns zero rows. In Navidog ( 1.3.12 stable on Linux, macOS, and Windows; 1.3.7 stable on Android tablets), bulk column updates, inline grid editors, and the Filters dialog work together so valid ENUM choices and the active column are ready as soon as you open them. Current column pre-selected in Set value for the whole column When you select a cell and open Set value for the whole column , Na…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/antocl/faster-bulk-column-edits-and-valid-enum-dropdowns-in-navidogs-data-grid-1c9f

## Related notes
- [[2026-12-25-exporting-tables-and-query-results-to-formatted-excel-csv-sql-or-another-server-in-navidog]]
- [[2026-08-21-which-sql-database-should-you-install]]
- [[2026-08-31-how-i-made-sql-run-inside-a-single-offline-html-file-no-wasm]]
- [[2026-02-28-database-indexing-made-easy-sql-vs-mongodb]]
- [[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]
- [[2026-11-25-dont-hard-code-your-statuses-a-practical-common-codes-table-design]]
