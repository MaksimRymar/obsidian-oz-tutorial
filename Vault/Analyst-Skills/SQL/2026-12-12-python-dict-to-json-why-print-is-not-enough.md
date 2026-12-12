---
title: 'Python dict to JSON: why print() is not enough'
date: '2026-12-12'
source: https://dev.to/algosimplified/python-dict-to-json-why-print-is-not-enough-3b9f
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-11-how-to-format-and-validate-json-without-installing-anything]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
status: unread
---

> **TL;DR:** This article first appeared on NeatJSON . That URL is canonical. The full page has a browser converter for pasted repr() output, a longer type-mapping table, and notes on default , cls and non-string keys. This is a shor…

## What’s new and why it matters
This article first appeared on NeatJSON . That URL is canonical. The full page has a browser converter for pasted repr() output, a longer type-mapping table, and notes on default , cls and non-string keys. This is a shorter cut of the same guide. If you control the code, do not print a dict and then try to turn the printed text into JSON. Serialise it directly with json.dumps or json.dump . The rest of this article is for the other case: you already have print(d) or str(d) in a log, a notebook cell or a ticket, and a JSON parser is rejecting it. Why a printed dict is not JSON print(d) and str(…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/algosimplified/python-dict-to-json-why-print-is-not-enough-3b9f

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-11-how-to-format-and-validate-json-without-installing-anything]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
