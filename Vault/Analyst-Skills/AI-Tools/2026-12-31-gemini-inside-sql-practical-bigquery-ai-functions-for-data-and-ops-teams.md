---
title: 'Gemini Inside SQL: Practical BigQuery AI Functions for Data and Ops Teams'
date: '2026-12-31'
source: https://dev.to/monarene/gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams-32m
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]'
- '[[2026-11-09-how-to-see-exactly-how-many-tokens-youve-used-in-claude-code-and-codex]]'
- '[[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]'
status: unread
---

> **TL;DR:** Every ops team has a table it never reads properly. It might be 40,000 support tickets nobody has categorised, or a month of incident logs that only get looked at during the postmortem. Or it's an error-count table that…

## What’s new and why it matters
Every ops team has a table it never reads properly. It might be 40,000 support tickets nobody has categorised, or a month of incident logs that only get looked at during the postmortem. Or it's an error-count table that should be raising alarms but isn't. You could export it all, write a Python job, call an LLM API row by row, handle retries and rate limits, and load the results back. Or you could write one SELECT . BigQuery now has AI functions built into SQL. They call Gemini for each row, or each group of rows, and return the answer as an ordinary column. This post runs three common ops job…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/monarene/gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams-32m

## Related notes
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]
- [[2026-11-09-how-to-see-exactly-how-many-tokens-youve-used-in-claude-code-and-codex]]
- [[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]
