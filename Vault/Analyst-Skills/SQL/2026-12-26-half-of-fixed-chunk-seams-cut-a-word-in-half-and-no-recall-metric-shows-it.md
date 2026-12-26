---
title: Half of fixed-chunk seams cut a word in half, and no recall metric shows it
date: '2026-12-26'
source: https://dev.to/saranshbuilds/half-of-fixed-chunk-seams-cut-a-word-in-half-and-no-recall-metric-shows-it-17ec
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-11-24-stop-paying-twice-for-the-reworded-repost-the-similarity-half-of-my-dedup-layer]]'
- '[[2026-10-11-cosine-similarity-threshold-08-embedding-anisotropy-broke-my-rag]]'
- '[[2026-10-10-your-ebay-sold-price-data-is-149-too-high-and-the-response-looks-fine]]'
- '[[2026-08-21-mariadb-106-to-130-for-wordpress-only-one-upgrade-actually-does-anything-benchmark]]'
status: unread
---

> **TL;DR:** A reader asked a precise question about yesterday's number and it turned out I had been overstating my own repair. The context: with fixed 200-token chunks, the whole answer reaches the model 85.6% of the time. Returning…

## What’s new and why it matters
A reader asked a precise question about yesterday's number and it turned out I had been overstating my own repair. The context: with fixed 200-token chunks, the whole answer reaches the model 85.6% of the time. Returning each hit's next chunk unconditionally lifts that to 96.6% for 1,771 mean tokens, and sentence-aware chunking gets 100% for 887. He asked where the remaining 3.4% lives: in those ~10 targets, is the missing half more than one chunk away, or is it adjacent and simply ranking below the cutoff? It is adjacent. I went through all 10. In 6 of them both halves sit in adjacent chunks…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/saranshbuilds/half-of-fixed-chunk-seams-cut-a-word-in-half-and-no-recall-metric-shows-it-17ec

## Related notes
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-11-24-stop-paying-twice-for-the-reworded-repost-the-similarity-half-of-my-dedup-layer]]
- [[2026-10-11-cosine-similarity-threshold-08-embedding-anisotropy-broke-my-rag]]
- [[2026-10-10-your-ebay-sold-price-data-is-149-too-high-and-the-response-looks-fine]]
- [[2026-08-21-mariadb-106-to-130-for-wordpress-only-one-upgrade-actually-does-anything-benchmark]]
