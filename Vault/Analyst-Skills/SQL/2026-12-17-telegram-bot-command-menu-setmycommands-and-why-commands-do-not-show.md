---
title: 'Telegram bot command menu: setMyCommands and why commands do not show'
date: '2026-12-17'
source: https://dev.to/mamalubitlal/telegram-bot-command-menu-setmycommands-and-why-commands-do-not-show-32o7
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
- '[[2026-10-28-check-a-shopify-product-csv-for-missing-prices-and-images-before-you-import-it]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** A user opens your bot and taps the Menu button. If you never set a command list, the menu is empty. The fix takes a minute, and there are two ways to do it. Option 1: BotFather Open @botfather , send /setcommands , pick…

## What’s new and why it matters
A user opens your bot and taps the Menu button. If you never set a command list, the menu is empty. The fix takes a minute, and there are two ways to do it. Option 1: BotFather Open @botfather , send /setcommands , pick your bot, then send one command per line: start - Start the bot help - What this bot can do price - Prices and plans No leading slash. BotFather adds it. Names allow lowercase letters, digits and underscore, up to 32 characters. Descriptions run from 3 to 256 characters. This sets the list for the default scope. Every user sees it within a minute. Option 2: the API Open this ad…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mamalubitlal/telegram-bot-command-menu-setmycommands-and-why-commands-do-not-show-32o7

## Related notes
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]
- [[2026-10-28-check-a-shopify-product-csv-for-missing-prices-and-images-before-you-import-it]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
