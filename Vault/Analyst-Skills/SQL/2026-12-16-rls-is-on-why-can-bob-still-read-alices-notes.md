---
title: RLS is on. Why can Bob still read Alice's notes?
date: '2026-12-16'
source: https://dev.to/lin_qthink/rls-is-on-why-can-bob-still-read-alices-notes-1el7
domain: SQL
relevance: 🔴
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-30-supabase-rls-for-saas-billing-keep-stripe-subscription-status-server-side]]'
- '[[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]'
- '[[2026-09-09-how-to-use-the-wan-30-api-with-python-a-beginner-tutorial]]'
- '[[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]'
- '[[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]'
- '[[2026-10-17-i-ran-my-text-to-sql-access-control-on-a-benchmark-i-didnt-write]]'
status: unread
---

> **TL;DR:** Alice writes a private note. Bob signs in, and the same note turns up in his dashboard. The table has row-level security enabled. Where do you look next? Start with one fake row in a disposable Supabase project. Assume p…

## What’s new and why it matters
Alice writes a private note. Bob signs in, and the same note turns up in his dashboard. The table has row-level security enabled. Where do you look next? Start with one fake row in a disposable Supabase project. Assume public.notes has a non-null owner_id UUID, RLS is enabled, and authenticated has SELECT privileges. The examples below are independent. Use ordinary signed-in sessions for the read tests. A privileged database role can bypass RLS. 1. Yesterday's demo policy still applies Suppose these migrations ran a week apart. create policy demo_read on public . notes for select to authentica…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/lin_qthink/rls-is-on-why-can-bob-still-read-alices-notes-1el7

## Related notes
- [[2026-10-30-supabase-rls-for-saas-billing-keep-stripe-subscription-status-server-side]]
- [[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]
- [[2026-09-09-how-to-use-the-wan-30-api-with-python-a-beginner-tutorial]]
- [[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]
- [[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]
- [[2026-10-17-i-ran-my-text-to-sql-access-control-on-a-benchmark-i-didnt-write]]
