---
title: A SQL formatter must split the statement, not the semicolon
date: '2026-12-11'
source: https://dev.to/autocatsol/a-sql-formatter-must-split-the-statement-not-the-semicolon-2o62
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-11-15-the-one-line-sql-query-that-broke-code-review]]'
- '[[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]'
status: unread
---

> **TL;DR:** A migration runner I inherited split a file on semicolons and sent each piece to the database. It worked for two years, because every statement in the file was a simple insert. Then someone added a column default contain…

## What’s new and why it matters
A migration runner I inherited split a file on semicolons and sent each piece to the database. It worked for two years, because every statement in the file was a simple insert. Then someone added a column default containing a semicolon inside a string literal, and the runner sent the database half a statement. The database answered with a syntax error pointing at a line number in the middle of a string, which is a confusing place to be told your SQL is broken. The bug was not in the database and not in the SQL. It was in the assumption that a semicolon is a statement boundary. A semicolon is a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/a-sql-formatter-must-split-the-statement-not-the-semicolon-2o62

## Related notes
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-11-15-the-one-line-sql-query-that-broke-code-review]]
- [[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]
