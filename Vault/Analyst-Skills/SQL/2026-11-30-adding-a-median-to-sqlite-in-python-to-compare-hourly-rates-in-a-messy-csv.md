---
title: Adding a MEDIAN() to SQLite in Python to compare hourly rates in a messy CSV
date: '2026-11-30'
source: https://dev.to/brandcaptain/adding-a-median-to-sqlite-in-python-to-compare-hourly-rates-in-a-messy-csv-10bl
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-24-how-we-built-an-open-dataset-of-309-utah-marketing-agencies]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
status: unread
---

> **TL;DR:** The rate column in our open dataset of 309 Utah marketing agencies is text. 153 rows have a value, and those values come in 27 spellings: $100 - $149 / hr , $85/hr , $300+ / hr and so on. Some are bands and some are a si…

## What’s new and why it matters
The rate column in our open dataset of 309 Utah marketing agencies is text. 153 rows have a value, and those values come in 27 spellings: $100 - $149 / hr , $85/hr , $300+ / hr and so on. Some are bands and some are a single number. The same data sits behind our Utah marketing agency directory . This post turns that column into a number you can query, using only the Python standard library. No pandas. Every snippet ran on Python 3.11 with SQLite 3.53.1. Load the CSV The file is public, so the script reads it straight from GitHub. utf-8-sig handles a byte order mark if there is one. import csv…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/brandcaptain/adding-a-median-to-sqlite-in-python-to-compare-hourly-rates-in-a-messy-csv-10bl

## Related notes
- [[2026-11-24-how-we-built-an-open-dataset-of-309-utah-marketing-agencies]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
