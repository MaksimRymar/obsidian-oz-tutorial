---
title: 'Odoo 18 to 20: the renamed fields and models that break custom modules'
date: '2026-12-15'
source: https://dev.to/umerdaraz-odoo/odoo-18-to-20-the-renamed-fields-and-models-that-break-custom-modules-52k3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-08-27-partitioning-clustering-and-bi-engine-measuring-what-each-one-saves-in-bigquery]]'
- '[[2026-12-09-odoo-customization-mistakes-developers-should-avoid]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]'
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-08-28-stop-writing-raw-sql-in-your-migrations-most-of-the-time]]'
status: unread
---

> **TL;DR:** I needed to know exactly what an Odoo 18 custom module trips over on Odoo 20, so I parsed both versions of Odoo Community from the official GitHub branches and compared every model, field and method. Between 18.0 and 20.…

## What’s new and why it matters
I needed to know exactly what an Odoo 18 custom module trips over on Odoo 20, so I parsed both versions of Odoo Community from the official GitHub branches and compared every model, field and method. Between 18.0 and 20.0, 94 models were removed, 148 were added, 50 addon modules were removed or merged, and 36 methods disappeared from BaseModel . Most of that never touches a typical custom module. These are the changes that do. Field renames on everyday models Model Odoo 18 Odoo 20 sale.order.line tax_id tax_ids sale.order.line product_uom product_uom_id purchase.order.line taxes_id tax_ids pur…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/umerdaraz-odoo/odoo-18-to-20-the-renamed-fields-and-models-that-break-custom-modules-52k3

## Related notes
- [[2026-08-27-partitioning-clustering-and-bi-engine-measuring-what-each-one-saves-in-bigquery]]
- [[2026-12-09-odoo-customization-mistakes-developers-should-avoid]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-08-28-stop-writing-raw-sql-in-your-migrations-most-of-the-time]]
