---
title: How to keep a CRM integration from overwriting a valid quote
date: '2026-12-15'
source: https://dev.to/roman_shabliy_639574927a8/how-to-keep-a-crm-integration-from-overwriting-a-valid-quote-3hb3
domain: Productivity
relevance: 🟡
tags:
- '#library'
- '#productivity'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
- '[[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]'
- '[[2026-09-14-test-the-next-effect-not-just-the-first-tool-call]]'
- '[[2026-10-26-building-a-reliable-python-client-for-an-async-api]]'
- '[[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]'
status: unread
---

> **TL;DR:** A sales rep saved a $4,600 estimate yesterday. Today the customer calls and says, “We paid $8,000 last time. I can sign off on $5,000 myself.” What amount should the integration send to the CRM? I’d leave the amount out…

## What’s new and why it matters
A sales rep saved a $4,600 estimate yesterday. Today the customer calls and says, “We paid $8,000 last time. I can sign off on $5,000 myself.” What amount should the integration send to the CRM? I’d leave the amount out of the update. The first number belongs to an earlier order. The second tells us who can approve a purchase. Neither gives the rep a reason to change yesterday’s estimate. Now suppose the transcript parser gets this exactly right. It returns null for the agreed amount. The integration copies that field into the update, the CRM interprets null as a request to clear the field, an…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/roman_shabliy_639574927a8/how-to-keep-a-crm-integration-from-overwriting-a-valid-quote-3hb3

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
- [[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]
- [[2026-09-14-test-the-next-effect-not-just-the-first-tool-call]]
- [[2026-10-26-building-a-reliable-python-client-for-an-async-api]]
- [[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]
