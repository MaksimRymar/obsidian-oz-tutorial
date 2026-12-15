---
title: 'The qibla is a great-circle bearing, not a compass point: the formula, the
  1 traps, and magnetic declination'
date: '2026-12-15'
source: https://dev.to/chobonggi3/the-qibla-is-a-great-circle-bearing-not-a-compass-point-the-formula-the-1deg-traps-and-magnetic-4236
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#tool'
related:
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-08-11-code-interpreter-is-infrastructure-not-a-prompt]]'
- '[[2026-11-17-your-llm-summarys-quotes-might-be-made-up-let-the-model-group-let-code-count-and-check]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-08-28-how-to-actually-measure-whether-your-text-to-sql-is-any-good]]'
status: unread
---

> **TL;DR:** The qibla is a great-circle bearing, not a compass point: the formula, the ±1° traps, and magnetic declination When I wrote the qibla feature for a prayer-times app, I assumed the hard part would be the compass animation…

## What’s new and why it matters
The qibla is a great-circle bearing, not a compass point: the formula, the ±1° traps, and magnetic declination When I wrote the qibla feature for a prayer-times app, I assumed the hard part would be the compass animation. It was not. The hard part was that three different "north"s exist, and the app has to be honest about which one it is talking about. This is a short write-up of the maths, the failure modes, and the numbers I ended up shipping — including a table of computed bearings I could check against a map. 1. What the bearing actually is The qibla is the initial great-circle course from…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/chobonggi3/the-qibla-is-a-great-circle-bearing-not-a-compass-point-the-formula-the-1deg-traps-and-magnetic-4236

## Related notes
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-08-11-code-interpreter-is-infrastructure-not-a-prompt]]
- [[2026-11-17-your-llm-summarys-quotes-might-be-made-up-let-the-model-group-let-code-count-and-check]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-08-28-how-to-actually-measure-whether-your-text-to-sql-is-any-good]]
