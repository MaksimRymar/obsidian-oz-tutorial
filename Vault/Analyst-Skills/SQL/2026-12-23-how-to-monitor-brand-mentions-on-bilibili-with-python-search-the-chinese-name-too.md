---
title: How to Monitor Brand Mentions on Bilibili with Python (Search the Chinese Name
  Too)
date: '2026-12-23'
source: https://dev.to/monkeydscraping/how-to-monitor-brand-mentions-on-bilibili-with-python-search-the-chinese-name-too-3k6f
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]'
- '[[2026-12-23-how-to-see-which-google-ads-your-competitors-keep-running-free-plus-a-python-script]]'
- '[[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
status: unread
---

> **TL;DR:** In one week, 275 Bilibili videos carried the name Starbucks in their title, description, tags or creator name. Only 14 of them contained the word "Starbucks". The other 261 used 星巴克 and nothing else. So if you monitor a…

## What’s new and why it matters
In one week, 275 Bilibili videos carried the name Starbucks in their title, description, tags or creator name. Only 14 of them contained the word "Starbucks". The other 261 used 星巴克 and nothing else. So if you monitor a Western brand on Bilibili by its English name, you can miss almost everything people post about it. This tutorial collects the videos for both names, counts which name people use, removes the matches that are not about the brand, and turns the search into a daily monitor that returns only new videos. You need Python 3.9 or later and only the standard library. You don't need to…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/monkeydscraping/how-to-monitor-brand-mentions-on-bilibili-with-python-search-the-chinese-name-too-3k6f

## Related notes
- [[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]
- [[2026-12-23-how-to-see-which-google-ads-your-competitors-keep-running-free-plus-a-python-script]]
- [[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
