---
title: Which variants have not sold in 60 days? A short Python check
date: '2027-01-01'
source: https://dev.to/pittoolkit/which-variants-have-not-sold-in-60-days-a-short-python-check-4483
domain: Productivity
relevance: 🟡
tags:
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]'
- '[[2026-11-02-cleaning-a-product-csv-before-import-encoding-image-urls-variant-rows-and-finding-the-line-that-broke]]'
- '[[2026-07-14-stop-writing-image-prompts-as-sentences-build-a-slot-based-prompt-compiler-in-python]]'
- '[[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]'
status: unread
---

> **TL;DR:** The first week of a new year is a good moment to look at what did not move. Product totals hide the problem: a shirt can look healthy because size S keeps selling while XXL has been sitting since September. So check per…

## What’s new and why it matters
The first week of a new year is a good moment to look at what did not move. Product totals hide the problem: a shirt can look healthy because size S keeps selling while XXL has been sitting since September. So check per variant (SKU), not per product. The rule used here: flag anything that is in stock, has not sold in 60 days, and was received more than 30 days ago (new stock needs a grace period). Then sort by money tied up, quantity times unit cost, so the expensive items come first. An item that never sold counts from the day it arrived, so it only shows up once it has been in stock for 60…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pittoolkit/which-variants-have-not-sold-in-60-days-a-short-python-check-4483

## Related notes
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]
- [[2026-11-02-cleaning-a-product-csv-before-import-encoding-image-urls-variant-rows-and-finding-the-line-that-broke]]
- [[2026-07-14-stop-writing-image-prompts-as-sentences-build-a-slot-based-prompt-compiler-in-python]]
- [[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]
