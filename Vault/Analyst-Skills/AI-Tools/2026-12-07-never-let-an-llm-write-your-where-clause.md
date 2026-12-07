---
title: Never let an LLM write your WHERE clause
date: '2026-12-07'
source: https://dev.to/fthiella/never-let-an-llm-write-your-where-clause-10jp
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
- '[[2026-11-12-1d-vs-2d-barcodes-what-developers-need-to-know-before-building-an-inventory-system]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
- '[[2026-11-16-using-an-llm-to-filter-data-from-tables]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
status: unread
---

> **TL;DR:** We've spent years teaching developers not to concatenate user input into SQL queries. Then LLMs arrived and we suddenly started asking them to generate SQL for us. Imagine you have a natural-language search box. You ask…

## What’s new and why it matters
We've spent years teaching developers not to concatenate user input into SQL queries. Then LLMs arrived and we suddenly started asking them to generate SQL for us. Imagine you have a natural-language search box. You ask an LLM: "Generate a SQL condition to show me all active administrators." It returns: status = 'active' AND role = 'admin' Looks perfectly reasonable. So why not just plug it into your query? sql = f """ SELECT id, name, email FROM users WHERE {llm_generated_where} """ Very simple, and extremely powerful. It's remarkably easy to make apps AI-friendly nowadays... right up until s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/fthiella/never-let-an-llm-write-your-where-clause-10jp

## Related notes
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]
- [[2026-11-12-1d-vs-2d-barcodes-what-developers-need-to-know-before-building-an-inventory-system]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]
- [[2026-11-16-using-an-llm-to-filter-data-from-tables]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
