---
title: 'Before you ship on a Friday evening: letting an agent check your change against
  your own outage history'
date: '2026-12-17'
source: https://dev.to/swarthik_s_85756c039dd40e/before-you-ship-on-a-friday-evening-letting-an-agent-check-your-change-against-your-own-outage-j1a
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#tool'
related:
- '[[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]'
- '[[2026-11-11-your-query-is-slow-and-you-have-never-read-a-query-plan]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-09-six-tables-out-of-260]]'
status: unread
---

> **TL;DR:** Most incident tooling starts after something breaks. I wanted to try the opposite: an agent that reads a planned change and says "this looks like the thing that took us down before" while there is still time to cancel. T…

## What’s new and why it matters
Most incident tooling starts after something breaks. I wanted to try the opposite: an agent that reads a planned change and says "this looks like the thing that took us down before" while there is still time to cancel. This is the story of the deploy check in DejaOps, an on-call agent I built on Hindsight , an open source memory system for agents. The docs explain the API, and Vectorize's page on what agent memory is gives the background. Code: https://github.com/sairaj-showcasemetech/dejaops All incident data is synthetic. The company, PayNest, is fictional, and I wrote its 14 past incidents…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/swarthik_s_85756c039dd40e/before-you-ship-on-a-friday-evening-letting-an-agent-check-your-change-against-your-own-outage-j1a

## Related notes
- [[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]
- [[2026-11-11-your-query-is-slow-and-you-have-never-read-a-query-plan]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-09-six-tables-out-of-260]]
