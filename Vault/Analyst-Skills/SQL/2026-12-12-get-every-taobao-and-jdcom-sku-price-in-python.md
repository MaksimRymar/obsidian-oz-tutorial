---
title: Get every Taobao and JD.com SKU price in Python
date: '2026-12-12'
source: https://dev.to/everyinfrahq/get-every-taobao-and-jdcom-sku-price-in-python-2amm
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-12-08-what-are-the-best-openrouter-alternatives-2026-if-your-app-needs-streaming-tool-calls-and-json-mode-to-keep-working]]'
- '[[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]'
- '[[2026-11-12-vinted-product-scraper-how-to-get-search-listings-prices-brands-sizes-as-json-or-csv-python-api-no-code]]'
- '[[2026-11-26-a-15-line-python-check-for-credit-based-ai-pricing-plan-credits-top-ups-and-rollover]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** A Taobao SKU price API call can return every variant price of a listing at once. This guide uses EveryInfra, the API we build and run, and every request, response and charge below comes from our own account. On 2026-12-0…

## What’s new and why it matters
A Taobao SKU price API call can return every variant price of a listing at once. This guide uses EveryInfra, the API we build and run, and every request, response and charge below comes from our own account. On 2026-12-09 at 00:13 Singapore time (SGT), one taobao/product_detail request with complete_skus: true returned all 8 variants of a travel plug adapter. Seven variants cost ¥29.9 and one cost ¥286.3, and the call cost $0.009. One jd/skus request returned all 21 SKUs of a Xiaomi 14 phone on JD.com, with price, stock and variant names, for $0.051333. The parameters are on the Taobao product…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/everyinfrahq/get-every-taobao-and-jdcom-sku-price-in-python-2amm

## Related notes
- [[2026-12-08-what-are-the-best-openrouter-alternatives-2026-if-your-app-needs-streaming-tool-calls-and-json-mode-to-keep-working]]
- [[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]
- [[2026-11-12-vinted-product-scraper-how-to-get-search-listings-prices-brands-sizes-as-json-or-csv-python-api-no-code]]
- [[2026-11-26-a-15-line-python-check-for-credit-based-ai-pricing-plan-credits-top-ups-and-rollover]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
