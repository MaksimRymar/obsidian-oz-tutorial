---
title: Should I use a CHECK constraint or a domain to enforce a rule in Postgres?
date: '2026-12-30'
source: https://dev.to/omqkhafi/should-i-use-a-check-constraint-or-a-domain-to-enforce-a-rule-in-postgres-41bb
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
status: unread
---

> **TL;DR:** Short answer. Put the rule in the database whenever data can arrive without going through your application, through COPY , a migration, a script, or a second service. Use a CHECK constraint when the rule belongs to one t…

## What’s new and why it matters
Short answer. Put the rule in the database whenever data can arrive without going through your application, through COPY , a migration, a script, or a second service. Use a CHECK constraint when the rule belongs to one table or compares columns of the same row. Use a domain ( CREATE DOMAIN … CHECK ) when the same rule applies to a value wherever it is stored, such as an email address in five columns. A domain's error names the domain, not the table or column. NULL passes either kind of check unless the column is NOT NULL . Neither can look at other rows. To add a rule to data that already exis…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/should-i-use-a-check-constraint-or-a-domain-to-enforce-a-rule-in-postgres-41bb

## Related notes
- [[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
