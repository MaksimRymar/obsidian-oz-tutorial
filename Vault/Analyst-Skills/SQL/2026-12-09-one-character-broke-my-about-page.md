---
title: One Character Broke My About Page
date: '2026-12-09'
source: https://dev.to/lemonsaladstudio/one-character-broke-my-about-page-3ofe
domain: SQL
relevance: 🔴
tags:
- '#best-practice'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today-by-yourself]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
status: unread
---

> **TL;DR:** A visitor found it before I did. He opened the About page on Verystep , my browser-only tools site, and got a 404. I had checked that page myself. More than once. My checks said 200. We were both right. We were just aski…

## What’s new and why it matters
A visitor found it before I did. He opened the About page on Verystep , my browser-only tools site, and got a 404. I had checked that page myself. More than once. My checks said 200. We were both right. We were just asking for different URLs. He asked for /about/ — with a trailing slash. I had been asking for /about — without one. In Flask, those are not two spellings of the same route by default. They are, for practical purposes, two different addresses, and I had only registered one of them. The default nobody warns you about Flask route matching uses strict_slashes=True unless you say other…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/lemonsaladstudio/one-character-broke-my-about-page-3ofe

## Related notes
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today-by-yourself]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
