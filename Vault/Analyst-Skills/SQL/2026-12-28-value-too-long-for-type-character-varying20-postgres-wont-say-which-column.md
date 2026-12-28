---
title: '"value too long for type character varying(20)": Postgres won''t say which
  column'
date: '2026-12-28'
source: https://dev.to/dudko-dev/value-too-long-for-type-character-varying20-postgres-wont-say-which-column-2foa
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
status: unread
---

> **TL;DR:** A table has three varchar(20) columns. You insert a row and get this: INSERT INTO customer VALUES ( 1 , 'Ada' , 'Hallingstad-on-the-Water' , '555-0100' , 'ok' ) ; ERROR : value too long for type character varying ( 20 )…

## What’s new and why it matters
A table has three varchar(20) columns. You insert a row and get this: INSERT INTO customer VALUES ( 1 , 'Ada' , 'Hallingstad-on-the-Water' , '555-0100' , 'ok' ) ; ERROR : value too long for type character varying ( 20 ) It's one of name , city or phone , and Postgres leaves you to count. Here's the counting done for you. Put the row you tried to save in as JSON, and change the schema and table names (an apostrophe inside a value has to be doubled): SELECT c . column_name , c . character_maximum_length AS allowed , char_length ( v . value ) AS got FROM jsonb_each_text ( '{"id": 1, "name": "Ada"…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dudko-dev/value-too-long-for-type-character-varying20-postgres-wont-say-which-column-2foa

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
