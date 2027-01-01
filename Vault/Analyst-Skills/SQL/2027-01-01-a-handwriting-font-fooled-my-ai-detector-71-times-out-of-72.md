---
title: A Handwriting Font Fooled My AI Detector 71 Times Out of 72
date: '2027-01-01'
source: https://dev.to/alirizwan_ar_22/a-handwriting-font-fooled-my-ai-detector-71-times-out-of-72-2po1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]'
- '[[2026-11-26-i-built-a-sql-detective-game-heres-what-3000-players-taught-me-about-learning-sql]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]'
status: unread
---

> **TL;DR:** I built a tool that looks at a page and says if the text is handwritten or typed. In my first test, I gave it text typed in handwriting-style fonts, with small random tilts and size changes. It called 71 out of 72 of tho…

## What’s new and why it matters
I built a tool that looks at a page and says if the text is handwritten or typed. In my first test, I gave it text typed in handwriting-style fonts, with small random tilts and size changes. It called 71 out of 72 of those images handwritten. This is how I taught it to tell a pen from a font, and why I later made it worse on purpose. Why I needed it Handwriting and print need different text readers. If a page goes to the wrong one, the text comes out as garbage. So something has to decide first. It also had to run fully on my own PC (an RTX 3080), because the documents could not be sent to an…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/alirizwan_ar_22/a-handwriting-font-fooled-my-ai-detector-71-times-out-of-72-2po1

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]
- [[2026-11-26-i-built-a-sql-detective-game-heres-what-3000-players-taught-me-about-learning-sql]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]
