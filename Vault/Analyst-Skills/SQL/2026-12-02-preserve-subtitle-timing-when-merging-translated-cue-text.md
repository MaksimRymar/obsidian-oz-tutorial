---
title: Preserve subtitle timing when merging translated cue text
date: '2026-12-02'
source: https://dev.to/toktranscript/preserve-subtitle-timing-when-merging-translated-cue-text-1d3e
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-02-find-subtitle-coverage-gaps-without-mistaking-them-for-missing-speech]]'
- '[[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]'
- '[[2026-06-10-your-schema-validation-passes-and-the-agent-still-picks-the-wrong-tool-the-bug-is-semantic]]'
- '[[2026-09-13-validate-product-csvs-before-generating-a-wholesale-line-sheet]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-07-20-learn-configuration-precedence-with-empty-missing-and-invalid-values]]'
status: unread
---

> **TL;DR:** A translation service may return subtitle segments in a different order. Joining translations to the source with zip() can attach the right words to the wrong time range without raising an error. Give each source cue a s…

## What’s new and why it matters
A translation service may return subtitle segments in a different order. Joining translations to the source with zip() can attach the right words to the wrong time range without raising an error. Give each source cue a stable ID, require the returned IDs to match exactly, and replace only the text field. The source remains the authority for ordering and timestamps. A strict merge function This Python 3 example accepts JSON-shaped lists of dictionaries. IDs must be hashable, stable values such as strings. Source cues are assumed to have already passed your subtitle parser’s timing validation. d…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/toktranscript/preserve-subtitle-timing-when-merging-translated-cue-text-1d3e

## Related notes
- [[2026-12-02-find-subtitle-coverage-gaps-without-mistaking-them-for-missing-speech]]
- [[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]
- [[2026-06-10-your-schema-validation-passes-and-the-agent-still-picks-the-wrong-tool-the-bug-is-semantic]]
- [[2026-09-13-validate-product-csvs-before-generating-a-wholesale-line-sheet]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-07-20-learn-configuration-precedence-with-empty-missing-and-invalid-values]]
