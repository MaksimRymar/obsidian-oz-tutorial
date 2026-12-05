---
title: Meesho doesn't publish its image specs anywhere, so I built a checker
date: '2026-12-05'
source: https://dev.to/ajay_singh_7056fe5c3625fb/meesho-doesnt-publish-its-image-specs-anywhere-so-i-built-a-checker-4ho1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-02-how-i-turn-ai-images-into-print-ready-vector-stickers-no-illustrator-no-gpu]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** I work with Indian online sellers on product photos. The same thing kept happening to them: upload a catalog, wait two days, get half of it rejected. Wrong size, wrong aspect ratio, or a background that looks white on sc…

## What’s new and why it matters
I work with Indian online sellers on product photos. The same thing kept happening to them: upload a catalog, wait two days, get half of it rejected. Wrong size, wrong aspect ratio, or a background that looks white on screen and isn't. That last one is the sneaky one. I measured a few photos that everyone agreed looked white: RGB(243, 243, 243) RGB(245, 245, 245) RGB(250, 244, 244) Your eye can't tell those from white. Amazon's main-image check can, and it rejects them. So I wrote a small Python tool. Point it at a folder, and it tells you which photo breaks which marketplace's rule. bash $ py…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ajay_singh_7056fe5c3625fb/meesho-doesnt-publish-its-image-specs-anywhere-so-i-built-a-checker-4ho1

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-02-how-i-turn-ai-images-into-print-ready-vector-stickers-no-illustrator-no-gpu]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
