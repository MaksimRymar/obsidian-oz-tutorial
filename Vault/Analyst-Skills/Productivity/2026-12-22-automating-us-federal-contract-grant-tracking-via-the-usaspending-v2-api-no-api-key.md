---
title: Automating US Federal Contract & Grant Tracking via the USASpending v2 API
  (No API Key)
date: '2026-12-22'
source: https://dev.to/opendataactors/automating-us-federal-contract-grant-tracking-via-the-usaspending-v2-api-no-api-key-jgn
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#tool'
related:
- '[[2026-12-22-monitoring-us-fda-food-drug-medical-device-recalls-via-openfda-json-no-api-key]]'
- '[[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]'
- '[[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]'
- '[[2026-12-22-fetching-8-k-10-k-10-q-form-4-insider-filings-straight-from-sec-edgar-json-free]]'
- '[[2026-10-20-how-to-get-a-list-of-uk-companies-by-sic-code-and-postcode-no-api-key]]'
- '[[2026-10-03-getting-google-trends-data-in-python-without-fighting-429-errors]]'
status: unread
---

> **TL;DR:** Tracking newly awarded US federal contracts and grants by NAICS code, agency, or recipient usually means fighting slow web portals or paying for expensive GovCon intelligence tools. USASpending.gov offers a free, no-auth…

## What’s new and why it matters
Tracking newly awarded US federal contracts and grants by NAICS code, agency, or recipient usually means fighting slow web portals or paying for expensive GovCon intelligence tools. USASpending.gov offers a free, no-auth POST /api/v2/search/spending_by_award/ endpoint that lets you filter by award type (Contracts, Grants, IDVs), NAICS codes, awarding agency, minimum dollar value, and date range. The catch is pagination quirks and deeply nested JSON payloads that don't play nicely with Google Sheets or n8n. Ready-to-Run Option I wrapped the official v2 API into a lightweight pure-HTTP Apify Act…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/opendataactors/automating-us-federal-contract-grant-tracking-via-the-usaspending-v2-api-no-api-key-jgn

## Related notes
- [[2026-12-22-monitoring-us-fda-food-drug-medical-device-recalls-via-openfda-json-no-api-key]]
- [[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]
- [[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]
- [[2026-12-22-fetching-8-k-10-k-10-q-form-4-insider-filings-straight-from-sec-edgar-json-free]]
- [[2026-10-20-how-to-get-a-list-of-uk-companies-by-sic-code-and-postcode-no-api-key]]
- [[2026-10-03-getting-google-trends-data-in-python-without-fighting-429-errors]]
