---
title: ORA-01722 even after TRIM? Check for a non-breaking space (U+00A0)
date: '2026-12-12'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0-1ihg
domain: SQL
relevance: 🔴
tags:
- '#sql'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
status: unread
---

> **TL;DR:** Prices copied from a web page go into an upload table. You already wrap the column in TRIM because of stray spaces, yet TO_NUMBER still fails with ORA-01722 . The value looks like 800 . The culprit: an HTML &nbsp; that c…

## What’s new and why it matters
Prices copied from a web page go into an upload table. You already wrap the column in TRIM because of stray spaces, yet TO_NUMBER still fails with ORA-01722 . The value looks like 800 . The culprit: an HTML &nbsp; that came along as a non-breaking space (U+00A0) , which TRIM does not remove. I reproduced it on Oracle AI Database 26ai Free (23.26.3). All output below is real SQL*Plus output. Setup CREATE TABLE price_upload ( line_no NUMBER , item_cd VARCHAR2 ( 10 ) , price_txt VARCHAR2 ( 20 ) ) ; INSERT INTO price_upload VALUES ( 1 , 'A100' , '1200' ) ; INSERT INTO price_upload VALUES ( 2 , 'A2…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0-1ihg

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-09-ora-00936-on-a-query-that-looks-fine-your-column-might-be-named-date]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-12-01-why-your-select-works-but-the-same-query-in-a-procedure-throws-ora-00942]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
