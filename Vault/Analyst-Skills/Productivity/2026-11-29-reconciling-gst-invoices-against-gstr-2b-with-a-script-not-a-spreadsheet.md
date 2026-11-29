---
title: Reconciling GST invoices against GSTR-2B with a script, not a spreadsheet
date: '2026-11-29'
source: https://dev.to/vikram1318/reconciling-gst-invoices-against-gstr-2b-with-a-script-not-a-spreadsheet-4olk
domain: Productivity
relevance: 🟡
tags:
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]'
- '[[2026-08-10-build-a-gst-invoice-data-extractor-in-45-lines-of-python]]'
- '[[2026-09-25-i-got-tired-of-cleaning-messy-csvs-by-hand-so-i-wrote-5-tiny-python-tools]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-24-i-built-pyrift-a-python-tool-that-catches-runtime-bugs-linters-cant-see]]'
- '[[2026-10-29-a-cheap-ai-agent-fixed-7-bugs-for-001-and-did-9-more-dev-tasks-total-200]]'
status: unread
---

> **TL;DR:** Every month, Indian SMEs compare two lists that should agree: the invoices in their books and the ones suppliers reported in GSTR-2B. They rarely agree, and the gap is where input tax credit quietly leaks. I got tired of…

## What’s new and why it matters
Every month, Indian SMEs compare two lists that should agree: the invoices in their books and the ones suppliers reported in GSTR-2B. They rarely agree, and the gap is where input tax credit quietly leaks. I got tired of doing this by hand, so I built a small script-first skill that does the reconciliation and produces a report I can actually show someone. The problem The usual leaks are unglamorous: ITC claimed on invoices the supplier never reported, amounts that don't match, CGST/SGST booked where IGST should be, purchases never recorded, and the same invoice entered twice. Found by hand, s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/vikram1318/reconciling-gst-invoices-against-gstr-2b-with-a-script-not-a-spreadsheet-4olk

## Related notes
- [[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]
- [[2026-08-10-build-a-gst-invoice-data-extractor-in-45-lines-of-python]]
- [[2026-09-25-i-got-tired-of-cleaning-messy-csvs-by-hand-so-i-wrote-5-tiny-python-tools]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-24-i-built-pyrift-a-python-tool-that-catches-runtime-bugs-linters-cant-see]]
- [[2026-10-29-a-cheap-ai-agent-fixed-7-bugs-for-001-and-did-9-more-dev-tasks-total-200]]
