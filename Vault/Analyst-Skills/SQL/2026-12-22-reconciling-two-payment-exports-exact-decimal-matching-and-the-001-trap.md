---
title: 'Reconciling Two Payment Exports: Exact Decimal Matching and the 0.01 Trap'
date: '2026-12-22'
source: https://dev.to/jadeitesourcing/reconciling-two-payment-exports-exact-decimal-matching-and-the-001-trap-nip
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-09-20-window-functions-vs-aggregate-functions-in-sql-a-beginner-friendly-guide]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-11-09-reconcile-stripe-payouts-against-your-bank-deposits-with-60-lines-of-python]]'
- '[[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]'
status: unread
---

> **TL;DR:** Two spreadsheets arrive at the end of the month: one from the payment gateway, one from the bank. The totals are off by 0.01, or by three entries that look identical until you notice one has a rounded fee. If you compare…

## What’s new and why it matters
Two spreadsheets arrive at the end of the month: one from the payment gateway, one from the bank. The totals are off by 0.01, or by three entries that look identical until you notice one has a rounded fee. If you compare them with floats, you will spend an afternoon chasing a ghost. We reconcile settlement files for orders at https://www.myanmarjadeite.com this way, and the single rule that keeps it sane is: never let a binary float touch a currency amount. The 0.01 that isn't a rounding error >>> 0.1 + 0.2 0.30000000000000004 >>> round ( 0.1 + 0.2 , 2 ) == 0.30 True Rounding for display hides…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jadeitesourcing/reconciling-two-payment-exports-exact-decimal-matching-and-the-001-trap-nip

## Related notes
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-09-20-window-functions-vs-aggregate-functions-in-sql-a-beginner-friendly-guide]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-11-09-reconcile-stripe-payouts-against-your-bank-deposits-with-60-lines-of-python]]
- [[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]
