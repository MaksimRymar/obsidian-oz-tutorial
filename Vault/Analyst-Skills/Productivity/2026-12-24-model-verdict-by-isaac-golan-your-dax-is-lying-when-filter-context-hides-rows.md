---
title: 'Model Verdict by Isaac Golan: Your DAX Is Lying When Filter Context Hides
  Rows'
date: '2026-12-24'
source: https://dev.to/isaac_golan/model-verdict-by-isaac-golan-your-dax-is-lying-when-filter-context-hides-rows-3b17
domain: Productivity
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#productivity'
- '#sql'
- '#tool'
related:
- '[[2026-12-23-pl-300-pro-tip-dax-filter-context-trap]]'
- '[[2026-12-23-pl-300-pro-tip-pl-300-is-not-a-chart-exam]]'
- '[[2026-12-20-star-schema-in-plain-english-the-modeling-pattern-behind-every-fast-power-bi-report]]'
- '[[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-20-how-do-you-get-reliable-json-output-from-a-self-hosted-llm]]'
status: unread
---

> **TL;DR:** Your measure returns the right total in a card and the wrong story in a table. A category disappears. A customer vanishes. You blame the relationship, rebuild the visual, and nothing changes. The DAX is not broken. The f…

## What’s new and why it matters
Your measure returns the right total in a card and the wrong story in a table. A category disappears. A customer vanishes. You blame the relationship, rebuild the visual, and nothing changes. The DAX is not broken. The filter context is doing exactly what you told it to do, and the visual is hiding the evidence. What actually happens Every slicer, page filter, visual filter, and row or column header places filters on your model before a measure is evaluated. If those filters leave no matching fact rows for a category, a plain SUM measure returns BLANK for that category. Most visuals then suppr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/isaac_golan/model-verdict-by-isaac-golan-your-dax-is-lying-when-filter-context-hides-rows-3b17

## Related notes
- [[2026-12-23-pl-300-pro-tip-dax-filter-context-trap]]
- [[2026-12-23-pl-300-pro-tip-pl-300-is-not-a-chart-exam]]
- [[2026-12-20-star-schema-in-plain-english-the-modeling-pattern-behind-every-fast-power-bi-report]]
- [[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-20-how-do-you-get-reliable-json-output-from-a-self-hosted-llm]]
