---
title: Build a vendor (KYB) check for Indian companies in 60 lines of Python
date: '2026-12-25'
source: https://dev.to/infynersocial/build-a-vendor-kyb-check-for-indian-companies-in-60-lines-of-python-24bi
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-12-06-filtering-57-million-uk-companies-by-postcode-and-why-m1-is-not-m11]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
status: unread
---

> **TL;DR:** Before a business signs a new vendor or onboards a B2B customer in India, someone usually has to answer three questions: Which legal entity is this, exactly? Is it still active with the Ministry of Corporate Affairs (MCA…

## What’s new and why it matters
Before a business signs a new vendor or onboards a B2B customer in India, someone usually has to answer three questions: Which legal entity is this, exactly? Is it still active with the Ministry of Corporate Affairs (MCA)? Who runs it, and what else are those people connected to? Doing this by hand means copying a name into the MCA portal, reading the master data, then checking each director one by one. In this post we'll automate it with a small Python script. We built Infyner , so the examples use the Infyner Developer API, but the flow (name → CIN → status → directors → their other companie…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/infynersocial/build-a-vendor-kyb-check-for-indian-companies-in-60-lines-of-python-24bi

## Related notes
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-12-06-filtering-57-million-uk-companies-by-postcode-and-why-m1-is-not-m11]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
