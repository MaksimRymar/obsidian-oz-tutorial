---
title: 'Morse code timing in code: why PARIS is 50 units (with a tested Python snippet)'
date: '2026-12-13'
source: https://dev.to/codestoolkit_org/morse-code-timing-in-code-why-paris-is-50-units-with-a-tested-python-snippet-1mp9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-09-26-26-of-45-shops-had-no-way-to-reach-them-heres-the-script-i-added]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** Morse code looks like a lookup table, but the part people get wrong in code is the timing . Everything is measured in one unit, the length of a dot (dit). The spacing rules (ITU international Morse) dit = 1 unit, dah = 3…

## What’s new and why it matters
Morse code looks like a lookup table, but the part people get wrong in code is the timing . Everything is measured in one unit, the length of a dot (dit). The spacing rules (ITU international Morse) dit = 1 unit, dah = 3 units 1 unit of silence between the marks inside a character 3 units between letters 7 units between words Count the tone and the one-unit gaps inside a character and you get the "Units" column below. For example A is dit, gap, dah = 1 + 1 + 3 = 5 units, and B (dah dit dit dit) is 3 + 1 + 1 + 1 + 1 + 1 + 1 = 9 units. Letters and digits Character Morse Units A .- 5 B -... 9 C -…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/codestoolkit_org/morse-code-timing-in-code-why-paris-is-50-units-with-a-tested-python-snippet-1mp9

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-09-26-26-of-45-shops-had-no-way-to-reach-them-heres-the-script-i-added]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
