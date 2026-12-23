---
title: Count every late annual report in a year with Python and the SEC's free index
date: '2026-12-23'
source: https://dev.to/clearcapresearch/count-every-late-annual-report-in-a-year-with-python-and-the-secs-free-index-5pe
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-10-11-i-almost-published-a-chart-saying-the-nifty-fell-51-in-2003-it-fell-16-here-is-the-bug]]'
status: unread
---

> **TL;DR:** A US company that can't finish its annual report on time has to say so. It files a short notice called Form NT 10-K ("NT" stands for "not timely"). The notice gives it up to 15 more calendar days. Counting those notices…

## What’s new and why it matters
A US company that can't finish its annual report on time has to say so. It files a short notice called Form NT 10-K ("NT" stands for "not timely"). The notice gives it up to 15 more calendar days. Counting those notices is a quick way to see when late reports pile up. You don't need an API key or a data vendor. You need the SEC's quarterly index and a short Python script. The file The SEC publishes one plain text index for every quarter. Each row is one filing for one company: https://www.sec.gov/Archives/edgar/full-index/2025/QTR1/master.idx After a short header, the columns are separated by…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/clearcapresearch/count-every-late-annual-report-in-a-year-with-python-and-the-secs-free-index-5pe

## Related notes
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-10-11-i-almost-published-a-chart-saying-the-nifty-fell-51-in-2003-it-fell-16-here-is-the-bug]]
