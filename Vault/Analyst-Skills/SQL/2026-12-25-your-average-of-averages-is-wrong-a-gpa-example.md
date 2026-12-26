---
title: 'Your average of averages is wrong: a GPA example'
date: '2026-12-25'
source: https://dev.to/medhya/your-average-of-averages-is-wrong-a-gpa-example-41pn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-03-16-build-your-first-multi-agent-system-in-python-3-patterns-that-scale]]'
- '[[2026-11-22-before-you-ask-ai-to-answer-a-business-question-define-the-number]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
status: unread
---

> **TL;DR:** Four semesters, four grade averages: 8.2, 7.4, 9.1 and 6.8. What is the overall average? const sgpas = [ 8.2 , 7.4 , 9.1 , 6.8 ] ; sgpas . reduce ( ( a , b ) => a + b ) / sgpas . length ; // 7.875 That is only right if e…

## What’s new and why it matters
Four semesters, four grade averages: 8.2, 7.4, 9.1 and 6.8. What is the overall average? const sgpas = [ 8.2 , 7.4 , 9.1 , 6.8 ] ; sgpas . reduce ( ( a , b ) => a + b ) / sgpas . length ; // 7.875 That is only right if every semester was the same size. They were not: Semester Average Credits 1 8.2 20 2 7.4 24 3 9.1 16 4 6.8 26 The best semester was the smallest and the worst was the biggest. Weight each one by its credits: const semesters = [ { gpa : 8.2 , credits : 20 } , { gpa : 7.4 , credits : 24 } , { gpa : 9.1 , credits : 16 } , { gpa : 6.8 , credits : 26 } , ] ; function cumulative ( row…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/medhya/your-average-of-averages-is-wrong-a-gpa-example-41pn

## Related notes
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-03-16-build-your-first-multi-agent-system-in-python-3-patterns-that-scale]]
- [[2026-11-22-before-you-ask-ai-to-answer-a-business-question-define-the-number]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
