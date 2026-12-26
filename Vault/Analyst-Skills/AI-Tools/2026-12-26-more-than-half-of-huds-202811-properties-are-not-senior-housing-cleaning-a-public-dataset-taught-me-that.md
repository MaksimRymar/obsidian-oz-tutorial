---
title: More than half of HUD's 202/811 properties are not senior housing. Cleaning
  a public dataset taught me that
date: '2026-12-26'
source: https://dev.to/suraj_kumarjha_48d97a177/more-than-half-of-huds-202811-properties-are-not-senior-housing-cleaning-a-public-dataset-taught-37f7
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#support-analytics'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-06-aoc-2026---day-5-rhythmic-factory]]'
- '[[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
status: unread
---

> **TL;DR:** The US housing department, HUD, publishes a file of every multifamily property it assists: 23,771 rows, updated each quarter. I wanted one simple thing from it, a list of the buildings meant for older people. I run Senio…

## What’s new and why it matters
The US housing department, HUD, publishes a file of every multifamily property it assists: 23,771 rows, updated each quarter. I wanted one simple thing from it, a list of the buildings meant for older people. I run SeniorGovBenefits , an independent site about benefits for older Americans. It is not a government site. HUD's file has what I needed, but the obvious way to filter it gives you the wrong list. The obvious filter is wrong HUD's best-known senior housing program is Section 202, and the file has a column called IS_202_811_IND . So filter on Y and you're done? Main population of the pr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/suraj_kumarjha_48d97a177/more-than-half-of-huds-202811-properties-are-not-senior-housing-cleaning-a-public-dataset-taught-37f7

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-06-aoc-2026---day-5-rhythmic-factory]]
- [[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
