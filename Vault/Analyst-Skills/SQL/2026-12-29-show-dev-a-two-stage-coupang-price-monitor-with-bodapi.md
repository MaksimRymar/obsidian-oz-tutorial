---
title: 'Show DEV: A Two-Stage Coupang Price Monitor with BODAPI'
date: '2026-12-29'
source: https://dev.to/aikotanaka26/show-dev-a-two-stage-coupang-price-monitor-with-bodapi-130h
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-12-12-get-youku-video-data-in-python]]'
- '[[2026-08-27-how-accurately-can-complex-option-trades-be-signed-first-grading-against-exchange-truth]]'
- '[[2026-12-27-which-chinese-websites-do-people-actually-pay-to-scrape-i-measured-it-with-the-apify-store-api]]'
- '[[2026-12-01-apify-alternatives-in-2026-pay-per-call-one-schema]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
status: unread
---

> **TL;DR:** If a search returns 60 products and I only have budget for 10 detail requests, which 10 should I fetch? That's the design question behind this small Coupang price monitor. I work on BODAPI, and I wanted to show how I'd s…

## What’s new and why it matters
If a search returns 60 products and I only have budget for 10 detail requests, which 10 should I fetch? That's the design question behind this small Coupang price monitor. I work on BODAPI, and I wanted to show how I'd split the work between two endpoints in our Coupang Product & Store Data API . The idea is to use search for discovery, then spend detail requests on a bounded set of candidates. The selection logic is small enough to test offline. Stage 1 — Search broadly Coupang is a Korean marketplace. The BODAPI product for Coupang has 13 GET endpoints across products, categories and sellers…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aikotanaka26/show-dev-a-two-stage-coupang-price-monitor-with-bodapi-130h

## Related notes
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-12-12-get-youku-video-data-in-python]]
- [[2026-08-27-how-accurately-can-complex-option-trades-be-signed-first-grading-against-exchange-truth]]
- [[2026-12-27-which-chinese-websites-do-people-actually-pay-to-scrape-i-measured-it-with-the-apify-store-api]]
- [[2026-12-01-apify-alternatives-in-2026-pay-per-call-one-schema]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
