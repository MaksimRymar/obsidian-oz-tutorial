---
title: 'Two purchase orders, three models, one wrong answer: reproducing 22% in SQLite'
date: '2026-12-16'
source: https://dev.to/wangguode/two-purchase-orders-three-models-one-wrong-answer-reproducing-22-in-sqlite-f77
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-09-testing-dbxs-ai-sql-assistant-on-a-small-sqlite-dataset]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-11-25-catch-a-many-to-many-join-before-julius-ai-charts-the-wrong-revenue]]'
status: unread
---

> **TL;DR:** One purchase order had two receipts. The other had none. How much of the order value had been received? Qwen, Kimi and DeepSeek each returned 0.22 . Adding up the two orders by hand gave me 0.35 , rounded to two decimal…

## What’s new and why it matters
One purchase order had two receipts. The other had none. How much of the order value had been received? Qwen, Kimi and DeepSeek each returned 0.22 . Adding up the two orders by hand gave me 0.35 , rounded to two decimal places. I ran six questions against a simulated SQLite database with three tables: vendors , purchase_orders and goods_receipts . The data includes inactive suppliers, cancelled orders and amounts in two currencies. The first run gave all four models a 300-token output limit. I repeated the six questions for GLM alone at 2,048 tokens, for 30 calls in total. The two GLM rows sho…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/wangguode/two-purchase-orders-three-models-one-wrong-answer-reproducing-22-in-sqlite-f77

## Related notes
- [[2026-11-09-testing-dbxs-ai-sql-assistant-on-a-small-sqlite-dataset]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-11-25-catch-a-many-to-many-join-before-julius-ai-charts-the-wrong-revenue]]
