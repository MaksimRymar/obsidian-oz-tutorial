---
title: List this week's new SEC Form D filings by state in Python
date: '2026-12-05'
source: https://dev.to/dataforge_api/list-this-weeks-new-sec-form-d-filings-by-state-in-python-1mmn
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
related:
- '[[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]'
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-10-12-the-same-sec-filing-has-two-acceptance-times-depending-on-which-edgar-file-you-read]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]'
status: unread
---

> **TL;DR:** When a private company or fund raises money under an exemption such as Rule 506(b), it files a Form D with the SEC within 15 days of the first sale. The filings are public on EDGAR. For sales, recruiting or service-provi…

## What’s new and why it matters
When a private company or fund raises money under an exemption such as Rule 506(b), it files a Form D with the SEC within 15 days of the first sale. The filings are public on EDGAR. For sales, recruiting or service-provider teams, a new Form D is a signal that a company has just started raising capital. The EDGAR full-text search index is open, but you have to query it, filter by form type and state, and drop amendments yourself. Disclosure: I built the Actor used below. It reads the official EDGAR search index and returns one row per filing. It is a research helper, not investment advice. A F…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dataforge_api/list-this-weeks-new-sec-form-d-filings-by-state-in-python-1mmn

## Related notes
- [[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-10-12-the-same-sec-filing-has-two-acceptance-times-depending-on-which-edgar-file-you-read]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]
