---
title: Five bank CSV quirks that broke my Python parser
date: '2026-12-27'
source: https://dev.to/thefivebuckshop/five-bank-csv-quirks-that-broke-my-python-parser-1k3g
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-09-reconcile-stripe-payouts-against-your-bank-deposits-with-60-lines-of-python]]'
- '[[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]'
- '[[2026-10-19-parse-invoice-emails-into-a-csv-with-80-lines-of-python-and-no-libraries]]'
- '[[2026-11-02-cleaning-a-product-csv-before-import-encoding-image-urls-variant-rows-and-finding-the-line-that-broke]]'
- '[[2026-12-06-we-have-no-purchases-table-so-asking-who-is-a-customer-is-a-four-way-or-over-columns-that-a-webhook-sets]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
status: unread
---

> **TL;DR:** I maintain a small open-source script that sorts bank CSV exports into Schedule C lines. Its sample file always worked. Then I ran it on made-up files in several other layouts that banks, cards, and payment apps use, and…

## What’s new and why it matters
I maintain a small open-source script that sorts bank CSV exports into Schedule C lines. Its sample file always worked. Then I ran it on made-up files in several other layouts that banks, cards, and payment apps use, and it either stopped or gave wrong totals on five of them. These are the five, with the fixes. 1. The header is not on the first line Some exports open with a balance summary, so csv.DictReader takes "Beginning balance" lines as the header. Scan the first rows until one has both a description and an amount column. 2. "SHELL" matches "SHELLY'S BAKERY" A plain keyword in descriptio…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/thefivebuckshop/five-bank-csv-quirks-that-broke-my-python-parser-1k3g

## Related notes
- [[2026-11-09-reconcile-stripe-payouts-against-your-bank-deposits-with-60-lines-of-python]]
- [[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]
- [[2026-10-19-parse-invoice-emails-into-a-csv-with-80-lines-of-python-and-no-libraries]]
- [[2026-11-02-cleaning-a-product-csv-before-import-encoding-image-urls-variant-rows-and-finding-the-line-that-broke]]
- [[2026-12-06-we-have-no-purchases-table-so-asking-who-is-a-customer-is-a-four-way-or-over-columns-that-a-webhook-sets]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
