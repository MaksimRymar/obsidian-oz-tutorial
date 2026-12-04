---
title: Fixing Broken Vendor CSVs (UTF-8 BOM, Semicolons, Dupes) for HubSpot & Shopify
  Imports in Python
date: '2026-12-04'
source: https://dev.to/mingyang_chen_0896a931a2c/fixing-broken-vendor-csvs-utf-8-bom-semicolons-dupes-for-hubspot-shopify-imports-in-python-1k06
domain: Python
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-29-docling-turn-messy-pdfs-into-clean-heading-aware-chunks-for-rag]]'
- '[[2026-03-11-5-python-scripts-that-save-me-hours-every-week-all-open-source]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-07-02-excel-and-csv-import-to-database-encoding-column-mapping-and-batch-sql-inserts]]'
- '[[2026-11-21-how-to-normalize-shopify-stripe-other-ecommerce-order-csvs-into-accounting-json-and-xml-in-python]]'
- '[[2026-11-09-how-i-built-an-autonomous-b2b-lead-enrichment-pipeline-in-n8n-bypassing-1000mo-api-costs]]'
status: unread
---

> **TL;DR:** If you have ever tried importing a supplier or legacy CRM export into HubSpot, Shopify, Mailchimp, or Xero, you have hit the classic CSV horror show: Invisible UTF-8 BOM ( \ufeff ) breaking the first column header Europe…

## What’s new and why it matters
If you have ever tried importing a supplier or legacy CRM export into HubSpot, Shopify, Mailchimp, or Xero, you have hit the classic CSV horror show: Invisible UTF-8 BOM ( \ufeff ) breaking the first column header European Excel exporting ; semicolons instead of commas Windows-1252 garbled accents ( Ã© , â€™ ) Blank separator rows and duplicate email contacts Mismatched headers ( E-mail , Tel , Full Name ) causing import rejection Here is the deterministic Python cleaning pipeline we use to turn any messy vendor CSV into an import-ready schema in milliseconds—no pandas bloat required. 1. Repai…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/mingyang_chen_0896a931a2c/fixing-broken-vendor-csvs-utf-8-bom-semicolons-dupes-for-hubspot-shopify-imports-in-python-1k06

## Related notes
- [[2026-10-29-docling-turn-messy-pdfs-into-clean-heading-aware-chunks-for-rag]]
- [[2026-03-11-5-python-scripts-that-save-me-hours-every-week-all-open-source]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-07-02-excel-and-csv-import-to-database-encoding-column-mapping-and-batch-sql-inserts]]
- [[2026-11-21-how-to-normalize-shopify-stripe-other-ecommerce-order-csvs-into-accounting-json-and-xml-in-python]]
- [[2026-11-09-how-i-built-an-autonomous-b2b-lead-enrichment-pipeline-in-n8n-bypassing-1000mo-api-costs]]
