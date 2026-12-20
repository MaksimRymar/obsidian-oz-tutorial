---
title: Testing Export to Compressed Files in GBase 8a
date: '2026-12-20'
source: https://dev.to/michaelfv/testing-export-to-compressed-files-in-gbase-8a-23eo
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-07-28-exporting-fixedlength-data-files-in-gbase-8a]]'
- '[[2026-11-26-i-built-a-sql-detective-game-heres-what-3000-players-taught-me-about-learning-sql]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]'
- '[[2026-08-02-ssms-database-diagrams-your-erd-is-trapped-inside-the-database-it-documents]]'
status: unread
---

> **TL;DR:** GBASE's V95 and V86Build43 releases of GBase 8a both support loading and exporting compressed files, including the gz, lzo and snappy algorithms. This note shows a compressed export on a gbase database cluster, with the…

## What’s new and why it matters
GBASE's V95 and V86Build43 releases of GBase 8a both support loading and exporting compressed files, including the gz, lzo and snappy algorithms. This note shows a compressed export on a gbase database cluster, with the resulting file sizes compared at the end. Reference The loading side is documented in a separate article on the same site (article 121); the format is recognised by the default file name suffix, or set explicitly with FILE_FORMAT . The supported compression formats are GZIP ( .gz ), LZO ( .lzo ) and SNAPPY ( .snappy ), and export picks the format from the file suffix. Versions…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/michaelfv/testing-export-to-compressed-files-in-gbase-8a-23eo

## Related notes
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-07-28-exporting-fixedlength-data-files-in-gbase-8a]]
- [[2026-11-26-i-built-a-sql-detective-game-heres-what-3000-players-taught-me-about-learning-sql]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]
- [[2026-08-02-ssms-database-diagrams-your-erd-is-trapped-inside-the-database-it-documents]]
