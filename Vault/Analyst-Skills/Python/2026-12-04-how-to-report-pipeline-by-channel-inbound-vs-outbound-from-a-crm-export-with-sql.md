---
title: How to Report Pipeline by Channel (Inbound vs Outbound) From a CRM Export With
  SQL
date: '2026-12-04'
source: https://dev.to/narrativebrandlabsinsights/how-to-report-pipeline-by-channel-inbound-vs-outbound-from-a-crm-export-with-sql-2nlh
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-06-09-pandas-vs-sql-when-to-use-each]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-08-27-semi-structured-data-at-scale-jsonvariant-nested-repeated-fields-across-dialects]]'
status: unread
---

> **TL;DR:** Short answer Export your deals with the first-touch utm_medium stored on each one, map every medium to a channel (inbound, paid, outbound) with a CASE expression, then group by channel. One query gives you deal count, pi…

## What’s new and why it matters
Short answer Export your deals with the first-touch utm_medium stored on each one, map every medium to a channel (inbound, paid, outbound) with a CASE expression, then group by channel. One query gives you deal count, pipeline, won revenue, win rate and each channel's share of pipeline. Narrative Brand Labs, a fractional go-to-market and RevOps consultancy for mid-market B2B companies, uses this kind of report to answer a simple budget question: which channel is actually producing pipeline? What you need first This only works if each deal carries the source of the visit that created the lead.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/narrativebrandlabsinsights/how-to-report-pipeline-by-channel-inbound-vs-outbound-from-a-crm-export-with-sql-2nlh

## Related notes
- [[2026-06-09-pandas-vs-sql-when-to-use-each]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-08-27-semi-structured-data-at-scale-jsonvariant-nested-repeated-fields-across-dialects]]
