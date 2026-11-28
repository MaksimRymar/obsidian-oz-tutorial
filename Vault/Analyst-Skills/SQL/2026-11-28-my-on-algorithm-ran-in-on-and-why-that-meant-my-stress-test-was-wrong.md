---
title: My O(n ) Algorithm Ran in O(n) — and Why That Meant My Stress Test Was Wrong
date: '2026-11-28'
source: https://dev.to/japnoorkaurmanku/my-on2-algorithm-ran-in-on-and-why-that-meant-my-stress-test-was-wrong-4emi
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]'
- '[[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]'
- '[[2026-03-15-count-commas-in-range---leetcode-3870-solution]]'
- '[[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]'
status: unread
---

> **TL;DR:** For my algorithms course, I solved three variants of the text segmentation problem with dynamic programming, proved them correct, and stress-tested them. The most useful part wasn't the algorithms. It was looking at my s…

## What’s new and why it matters
For my algorithms course, I solved three variants of the text segmentation problem with dynamic programming, proved them correct, and stress-tested them. The most useful part wasn't the algorithms. It was looking at my stress test results and realising one of them made no sense. The problem You get a string of letters with no spaces, and a function IsWord(s) that tells you whether s is a valid word. The three tasks: (a) Count the ways to split one string into words. ARTISTOIL has two splits: ARTIST · OIL and ART · IS · TOIL . (b) Decide whether two strings can be split at the same positions. B…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/japnoorkaurmanku/my-on2-algorithm-ran-in-on-and-why-that-meant-my-stress-test-was-wrong-4emi

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]
- [[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]
- [[2026-03-15-count-commas-in-range---leetcode-3870-solution]]
- [[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]
