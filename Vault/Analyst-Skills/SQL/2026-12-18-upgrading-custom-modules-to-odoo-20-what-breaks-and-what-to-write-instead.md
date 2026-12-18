---
title: 'Upgrading Custom Modules to Odoo 20: What Breaks and What to Write Instead'
date: '2026-12-18'
source: https://dev.to/ezyera/upgrading-custom-modules-to-odoo-20-what-breaks-and-what-to-write-instead-223d
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#career'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
status: unread
---

> **TL;DR:** If you maintain custom Odoo modules, every new version means a round of "why doesn't this install anymore?". Odoo 20 (released September 2026) is a bigger jump than usual: access rights and record rules are now one model…

## What’s new and why it matters
If you maintain custom Odoo modules, every new version means a round of "why doesn't this install anymore?". Odoo 20 (released September 2026) is a bigger jump than usual: access rights and record rules are now one model , binary fields return objects, and the old RPC endpoints are on their way out. Below is every change that breaks custom code from Odoo 17 to 20, newest first, with the old code, the new code, and a one-line explanation. 📄 Prefer one page? Grab the free Odoo 17 → 20 Breaking Changes Cheat Sheet (PDF) . The full notes also live on GitHub: ezyera-dev/odoo-20-migration-notes . Co…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ezyera/upgrading-custom-modules-to-odoo-20-what-breaks-and-what-to-write-instead-223d

## Related notes
- [[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-12-06-how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
