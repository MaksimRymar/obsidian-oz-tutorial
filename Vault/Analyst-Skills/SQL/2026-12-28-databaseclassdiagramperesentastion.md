---
title: Database+classDiagram+peresentastion
date: '2026-12-28'
source: https://dev.to/ray778_/databaseclassdiagramperesentastion-23jl
domain: SQL
relevance: 🔴
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-09-pydantic-catch-bad-data-before-it-reaches-your-database]]'
- '[[2026-06-22-oracle-ora-00957-error-causes-and-solutions-complete-guide]]'
- '[[2026-05-24-day-4-creating-tables-data-types-null-and-default-constraints]]'
- '[[2026-07-27-postgresql-hv00j-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-14-postgresql]]'
- '[[2026-03-26-atomicity---design-a-reliable-wallet-transfer-system-with-acid-guarantees]]'
status: unread
---

> **TL;DR:** Userlist Calculate code ALTER TABLE userlist2 DROP COLUMN due_date, ADD COLUMN due_date DATE GENERATED ALWAYS AS (DATE_ADD( Date borrowed , INTERVAL Loan (months) MONTH)) STORED; Q1 SELECT First name , Surname FROM userl…

## What’s new and why it matters
Userlist Calculate code ALTER TABLE userlist2 DROP COLUMN due_date, ADD COLUMN due_date DATE GENERATED ALWAYS AS (DATE_ADD( Date borrowed , INTERVAL Loan (months) MONTH)) STORED; Q1 SELECT First name , Surname FROM userlist2 WHERE Equipment = 'tablet02' AND Date borrowed <= '2026-04-01' AND ( Date returned > '2026-04-01' OR Date returned IS NULL); Q2 SELECT DISTINCT Equipment FROM userlist2 WHERE Date borrowed <= '2026-05-01' AND ( Date returned > '2026-05-01' OR Date returned IS NULL); Q3 SELECT Equipment , First name , Surname , DATE_ADD( Date borrowed , INTERVAL Loan (months) MONTH) AS Date…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ray778_/databaseclassdiagramperesentastion-23jl

## Related notes
- [[2026-11-09-pydantic-catch-bad-data-before-it-reaches-your-database]]
- [[2026-06-22-oracle-ora-00957-error-causes-and-solutions-complete-guide]]
- [[2026-05-24-day-4-creating-tables-data-types-null-and-default-constraints]]
- [[2026-07-27-postgresql-hv00j-error-causes-and-solutions-complete-guide]]
- [[2026-11-14-postgresql]]
- [[2026-03-26-atomicity---design-a-reliable-wallet-transfer-system-with-acid-guarantees]]
