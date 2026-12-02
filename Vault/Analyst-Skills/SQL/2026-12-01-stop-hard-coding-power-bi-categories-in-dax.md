---
title: Stop Hard-Coding Power BI Categories in DAX
date: '2026-12-01'
source: https://dev.to/alanconlon/stop-hard-coding-power-bi-categories-in-dax-1e44
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-09-use-your-filesystem-as-your-database]]'
- '[[2026-09-10-vanna-is-archived-what-that-means-if-you-have-it-in-production]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** Every Power BI developer has written this column. You build something that sorts your data into neat categories, it works first time, you feel quietly pleased with yourself. Then a month later the business adds a categor…

## What’s new and why it matters
Every Power BI developer has written this column. You build something that sorts your data into neat categories, it works first time, you feel quietly pleased with yourself. Then a month later the business adds a category or renames one, and you're back in the formula doing surgery. A month after that, again. The DAX isn't the problem. The problem is that the logic was welded to one exact version of reality, and reality moved. Here's how to build classification that bends when the business changes its mind, instead of snapping. The fragile version we've all shipped Most classification columns…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/alanconlon/stop-hard-coding-power-bi-categories-in-dax-1e44

## Related notes
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-09-use-your-filesystem-as-your-database]]
- [[2026-09-10-vanna-is-archived-what-that-means-if-you-have-it-in-production]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
