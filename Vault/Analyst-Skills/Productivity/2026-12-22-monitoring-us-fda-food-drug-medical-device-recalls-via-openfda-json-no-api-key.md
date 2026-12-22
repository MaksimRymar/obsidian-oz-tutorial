---
title: Monitoring US FDA Food, Drug & Medical Device Recalls via openFDA JSON (No
  API Key)
date: '2026-12-22'
source: https://dev.to/opendataactors/monitoring-us-fda-food-drug-medical-device-recalls-via-openfda-json-no-api-key-4fgi
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#sql'
related:
- '[[2026-03-01-how-i-unified-3-fragmented-medical-apis-into-a-single-python-sdk]]'
- '[[2026-11-30-how-to-download-all-eu-legislation-as-json-regulations-directives-decisions]]'
- '[[2026-10-20-how-to-get-a-list-of-uk-companies-by-sic-code-and-postcode-no-api-key]]'
- '[[2026-04-06-i-built-an-api-that-replaces-hours-of-fda-drug-safety-analysis-with-one-call]]'
- '[[2026-11-14-look-up-a-trucking-carrier-by-usdot-or-mc-number-with-fmcsas-free-open-data-python-no-api-key]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
status: unread
---

> **TL;DR:** Tracking FDA Class I and Class II recalls across food, pharmaceuticals, and medical devices usually means polling three separate portals or paying for compliance feeds. The FDA publishes official no-auth JSON enforcement…

## What’s new and why it matters
Tracking FDA Class I and Class II recalls across food, pharmaceuticals, and medical devices usually means polling three separate portals or paying for compliance feeds. The FDA publishes official no-auth JSON enforcement feeds on openFDA: api.fda.gov/food/enforcement.json api.fda.gov/drug/enforcement.json api.fda.gov/device/enforcement.json Ready-to-Run Option I normalized all three feeds into one pure-HTTP Apify Actor filterable by hazard class, status, keywords, recalling firm, state, and rolling date window: 👉 FDA Recalls & Enforcement Extractor

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/opendataactors/monitoring-us-fda-food-drug-medical-device-recalls-via-openfda-json-no-api-key-4fgi

## Related notes
- [[2026-03-01-how-i-unified-3-fragmented-medical-apis-into-a-single-python-sdk]]
- [[2026-11-30-how-to-download-all-eu-legislation-as-json-regulations-directives-decisions]]
- [[2026-10-20-how-to-get-a-list-of-uk-companies-by-sic-code-and-postcode-no-api-key]]
- [[2026-04-06-i-built-an-api-that-replaces-hours-of-fda-drug-safety-analysis-with-one-call]]
- [[2026-11-14-look-up-a-trucking-carrier-by-usdot-or-mc-number-with-fmcsas-free-open-data-python-no-api-key]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
