---
title: You Don't Need an ORM. You Need to Learn SQL
date: '2026-12-21'
source: https://dev.to/polliog/you-dont-need-an-orm-you-need-to-learn-sql-389b
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-10-29-ef-core-isnt-slow-these-5-query-patterns-are]]'
- '[[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]'
status: unread
---

> **TL;DR:** Here's a page that lists the last 50 orders, with the customer's name and the products in each order. In Django it's a two-line loop. In Prisma it's a few lines more. Both versions look fine in code review, and both pass…

## What’s new and why it matters
Here's a page that lists the last 50 orders, with the customer's name and the products in each order. In Django it's a two-line loop. In Prisma it's a few lines more. Both versions look fine in code review, and both pass every test. On my machine, each of them sends 251 queries to PostgreSQL to render that page. Put the database 1 ms away, like a managed database in the same cloud region, and the page takes 377 to 421 ms . The same page as one SQL query takes 2.6 ms . This isn't another "ORMs are evil" post. I use an ORM most days. But every time I've seen an ORM "be slow", the ORM was doing e…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/polliog/you-dont-need-an-orm-you-need-to-learn-sql-389b

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-10-29-ef-core-isnt-slow-these-5-query-patterns-are]]
- [[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]
