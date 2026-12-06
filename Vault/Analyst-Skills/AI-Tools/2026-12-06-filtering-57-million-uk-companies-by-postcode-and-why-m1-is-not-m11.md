---
title: Filtering 5.7 million UK companies by postcode, and why M1 is not M11
date: '2026-12-06'
source: https://dev.to/kybapitoolkit/filtering-57-million-uk-companies-by-postcode-and-why-m1-is-not-m11-1ohm
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-26-track-new-uk-companies-every-month-for-lead-lists]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-08-30-funnel-conversion-in-sql-and-the-step-that-shows-100]]'
- '[[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]'
status: unread
---

> **TL;DR:** "So which companies are registered at this address?" is one of the first questions anyone asks of the UK company register. Fraud checks, KYB onboarding, sales lists, and people who have just found a stranger's company at…

## What’s new and why it matters
"So which companies are registered at this address?" is one of the first questions anyone asks of the UK company register. Fraud checks, KYB onboarding, sales lists, and people who have just found a stranger's company at their own home address all end up at the same place. The Companies House API cannot answer it completely. Its search endpoints match a postcode among other words and rank the results, and the advanced search takes a free-text location with a cap on results. Neither promises every company at one postcode, and at 600 requests per five minutes you would need about 33 days to walk…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kybapitoolkit/filtering-57-million-uk-companies-by-postcode-and-why-m1-is-not-m11-1ohm

## Related notes
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-26-track-new-uk-companies-every-month-for-lead-lists]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-08-30-funnel-conversion-in-sql-and-the-step-that-shows-100]]
- [[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]
