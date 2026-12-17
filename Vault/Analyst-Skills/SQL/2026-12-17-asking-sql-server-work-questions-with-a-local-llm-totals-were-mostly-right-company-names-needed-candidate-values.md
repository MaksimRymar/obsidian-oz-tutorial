---
title: 'Asking SQL Server Work Questions with a Local LLM: Totals Were Mostly Right,
  Company Names Needed Candidate Values'
date: '2026-12-17'
source: https://dev.to/maruhana/asking-sql-server-work-questions-with-a-local-llm-totals-were-mostly-right-company-names-needed-jn0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-26-26-of-45-shops-had-no-way-to-reach-them-heres-the-script-i-added]]'
status: unread
---

> **TL;DR:** I asked a local LLM 16 everyday work questions about a 48-table SQL Server sample. With only the schema, 11 to 13 were right. Adding candidate values from the database brought it to 13 to 15. I also compared one call wit…

## What’s new and why it matters
I asked a local LLM 16 everyday work questions about a 48-table SQL Server sample. With only the schema, 11 to 13 were right. Adding candidate values from the database brought it to 13 to 15. I also compared one call with auto-ontology on 38 harder questions. This is an English adaptation of an article I originally published in Japanese on Zenn: ローカル LLM で SQL Server に仕事の問いを聞いた。集計は当たり、会社名は値の候補を添えると外れが減った . The measurements and conclusions are mine; I used an AI tool to help translate and restructure the text. I asked the 16 questions in Japanese and translated them here. The section comparing…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/maruhana/asking-sql-server-work-questions-with-a-local-llm-totals-were-mostly-right-company-names-needed-jn0

## Related notes
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-26-26-of-45-shops-had-no-way-to-reach-them-heres-the-script-i-added]]
