---
title: A three-row CSV test that catches four export bugs
date: '2026-12-17'
source: https://dev.to/syliri_apps/a-three-row-csv-test-that-catches-four-export-bugs-2c04
domain: Presentations
relevance: 🟡
tags:
- '#library'
- '#presentations'
- '#python'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-07-29-why-merged-cells-break-table-extraction-from-multi-column-pdfs]]'
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
- '[[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]'
- '[[2026-11-18-merge-sort-explained-with-simple-python-examples]]'
status: unread
---

> **TL;DR:** If your export test counts lines, this tiny file will fail even when the CSV is correct. It has four physical lines and three records, including the header. Run this with Python 3. It uses only the standard library. impo…

## What’s new and why it matters
If your export test counts lines, this tiny file will fail even when the CSV is correct. It has four physical lines and three records, including the header. Run this with Python 3. It uses only the standard library. import csv from io import StringIO rows = [ [ "sku" , "caption" , "marker" ] , [ "00127" , 'He said "go, now"\nTake two' , "END" ] , [ "00128" , "" , "END" ] , ] buf = StringIO ( newline = "" ) csv . writer ( buf ) . writerows ( rows ) raw = buf . getvalue ( ) print ( len ( raw . splitlines ( ) ) , "physical lines" ) buf . seek ( 0 ) parsed = list ( csv . reader ( buf ) ) print ( l…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/syliri_apps/a-three-row-csv-test-that-catches-four-export-bugs-2c04

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-07-29-why-merged-cells-break-table-extraction-from-multi-column-pdfs]]
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]
- [[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]
- [[2026-11-18-merge-sort-explained-with-simple-python-examples]]
