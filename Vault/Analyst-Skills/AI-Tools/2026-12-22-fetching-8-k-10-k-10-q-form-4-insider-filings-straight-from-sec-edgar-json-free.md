---
title: Fetching 8-K, 10-K, 10-Q & Form 4 Insider Filings Straight from SEC EDGAR JSON
  (Free)
date: '2026-12-22'
source: https://dev.to/opendataactors/fetching-8-k-10-k-10-q-form-4-insider-filings-straight-from-sec-edgar-json-free-1977
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#tool'
related:
- '[[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]'
- '[[2026-08-20-sec-edgar-api-for-developers-parsed-8-k-filings-and-earnings-call-transcripts-in-2026]]'
- '[[2026-07-18-how-to-scrape-gleif-lei-free-no-code-guide-2026]]'
- '[[2026-10-25-sec-form-d-search-3-ways-to-look-up-and-export-form-d-filings-free-and-automated]]'
- '[[2026-09-08-dynamodb-for-data-engineers-single-table-design-streams-s3-export]]'
- '[[2026-07-13-how-to-scrape-apple-podcasts-free-no-code-guide-2026]]'
status: unread
---

> **TL;DR:** You don't need a $500/mo financial data terminal just to monitor SEC filings for a watchlist of tickers. SEC EDGAR serves ticker-to-CIK mapping at sec.gov/files/company_tickers.json and full filing histories at data.sec.…

## What’s new and why it matters
You don't need a $500/mo financial data terminal just to monitor SEC filings for a watchlist of tickers. SEC EDGAR serves ticker-to-CIK mapping at sec.gov/files/company_tickers.json and full filing histories at data.sec.gov/submissions/CIK{10-digit}.json — as long as you send a compliant User-Agent header and respect the 10 req/sec limit. Ready-to-Run Option I wrapped this into a clean pure-HTTP Apify Actor where you drop in tickers or CIKs, pick your form types ( 8-K , 10-K , 10-Q , 4 ), and get direct document URLs + metadata ready for LLM summarization or webhook alerts: 👉 SEC EDGAR Filings…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/opendataactors/fetching-8-k-10-k-10-q-form-4-insider-filings-straight-from-sec-edgar-json-free-1977

## Related notes
- [[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]
- [[2026-08-20-sec-edgar-api-for-developers-parsed-8-k-filings-and-earnings-call-transcripts-in-2026]]
- [[2026-07-18-how-to-scrape-gleif-lei-free-no-code-guide-2026]]
- [[2026-10-25-sec-form-d-search-3-ways-to-look-up-and-export-form-d-filings-free-and-automated]]
- [[2026-09-08-dynamodb-for-data-engineers-single-table-design-streams-s3-export]]
- [[2026-07-13-how-to-scrape-apple-podcasts-free-no-code-guide-2026]]
