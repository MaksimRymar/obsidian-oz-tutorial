---
title: Line shopping across sportsbooks with one API call (Python and JavaScript)
date: '2026-11-30'
source: https://dev.to/dinomarkets/line-shopping-across-sportsbooks-with-one-api-call-python-and-javascript-ec7
domain: Productivity
relevance: 🟡
tags:
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-11-18-build-an-arbitrage-betting-scanner-in-python]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
- '[[2026-10-12-espn-scores-scraper-a-game-that-has-not-started-still-shows-0-0]]'
- '[[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]'
status: unread
---

> **TL;DR:** Books quote different prices for the same line. These two short scripts compare every line of the next three games at US books and print the highest and lowest price for each. One request returns every book GET /v2/odds…

## What’s new and why it matters
Books quote different prices for the same line. These two short scripts compare every line of the next three games at US books and print the highest and lowest price for each. One request returns every book GET /v2/odds returns each game with every book's markets already attached, so there is nothing to join. region=us keeps US books and limit=3 asks for the next three games. The call costs 1 credit. curl "https://api.dino.markets/v2/odds?league=nfl&region=us&limit=3" \ -H "Authorization: Bearer $DINO_API_KEY" Python Export your key as DINO_API_KEY and run this with Python 3. It uses only the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dinomarkets/line-shopping-across-sportsbooks-with-one-api-call-python-and-javascript-ec7

## Related notes
- [[2026-11-18-build-an-arbitrage-betting-scanner-in-python]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]
- [[2026-10-12-espn-scores-scraper-a-game-that-has-not-started-still-shows-0-0]]
- [[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]
