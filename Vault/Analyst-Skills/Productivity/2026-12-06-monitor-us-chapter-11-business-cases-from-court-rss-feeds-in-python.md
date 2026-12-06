---
title: Monitor US Chapter 11 business cases from court RSS feeds in Python
date: '2026-12-06'
source: https://dev.to/dataforge_api/monitor-us-chapter-11-business-cases-from-court-rss-feeds-in-python-4e8f
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]'
- '[[2026-11-05-get-the-full-google-trends-trending-now-list-in-python-and-alert-on-new-trends]]'
- '[[2026-11-03-building-german-b2b-lead-lists-from-gelbe-seiten-with-python]]'
- '[[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]'
status: unread
---

> **TL;DR:** If you extend credit, ship on open terms or sell to distressed companies, you want to know when a customer or supplier shows up in a bankruptcy case. PACER charges per page, but each US bankruptcy court also publishes it…

## What’s new and why it matters
If you extend credit, ship on open terms or sell to distressed companies, you want to know when a customer or supplier shows up in a bankruptcy case. PACER charges per page, but each US bankruptcy court also publishes its own public RSS feed of recent docket activity. It is free and needs no account. The catch is that there are dozens of courts, each with its own feed, and the entries are raw docket lines. Disclosure: I built the Actor used below. It reads those public feeds, keeps the Chapter 11 cases with company-like debtor names, and returns one row per case. It is a monitoring helper, not…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dataforge_api/monitor-us-chapter-11-business-cases-from-court-rss-feeds-in-python-4e8f

## Related notes
- [[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]
- [[2026-11-05-get-the-full-google-trends-trending-now-list-in-python-and-alert-on-new-trends]]
- [[2026-11-03-building-german-b2b-lead-lists-from-gelbe-seiten-with-python]]
- [[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]
