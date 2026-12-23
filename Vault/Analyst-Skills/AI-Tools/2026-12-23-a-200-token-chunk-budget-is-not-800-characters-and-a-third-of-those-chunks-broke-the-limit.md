---
title: A 200-token chunk budget is not 800 characters, and a third of those chunks
  broke the limit
date: '2026-12-23'
source: https://dev.to/saranshbuilds/a-200-token-chunk-budget-is-not-800-characters-and-a-third-of-those-chunks-broke-the-limit-2dj7
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]'
- '[[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]'
- '[[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]'
- '[[2026-09-09-six-tables-out-of-260]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
status: unread
---

> **TL;DR:** The usual way to give a splitter a token budget is to convert it into characters with the four-characters-per-token rule: 200 tokens becomes 800 characters. I tested what that actually produces, because the rule is wrong…

## What’s new and why it matters
The usual way to give a splitter a token budget is to convert it into characters with the four-characters-per-token rule: 200 tokens becomes 800 characters. I tested what that actually produces, because the rule is wrong often enough to matter. One document, 8,956 characters and 2,236 tokens of my own writing with a markdown table and inline code in it, three splitters, two budgets. At a 200-token budget splitter chunks over budget mid-sentence max tokens naive fixed-char (800 chars) 12 4 (33%) 11 (92%) 274 langchain recursive 14 0 3 (21%) 197 semchunk 14 0 2 (14%) 197 At a 100-token budget sp…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/saranshbuilds/a-200-token-chunk-budget-is-not-800-characters-and-a-third-of-those-chunks-broke-the-limit-2dj7

## Related notes
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]
- [[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]
- [[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]
- [[2026-09-09-six-tables-out-of-260]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
