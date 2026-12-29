---
title: I built a tiny tool that turns a HAR file into a local mock HTTP server
date: '2026-12-29'
source: https://dev.to/4suicide322/i-built-a-tiny-tool-that-turns-a-har-file-into-a-local-mock-http-server-59ja
domain: Productivity
relevance: 🟡
tags:
- '#feature'
- '#productivity'
- '#tool'
related:
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-12-29-bulk-whois-lookup-in-python-a-list-of-domains-to-a-csv-with-registrar-expiry-and-ssl]]'
- '[[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]'
- '[[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]'
- '[[2026-11-14-what-is-pip-install-and-manage-python-packages]]'
- '[[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]'
status: unread
---

> **TL;DR:** When I am building a frontend or writing tests, I often need a backend that is not ready yet. Writing a mock server by hand is tedious — you have to invent routes, statuses, headers, and response bodies. So I made har-mo…

## What’s new and why it matters
When I am building a frontend or writing tests, I often need a backend that is not ready yet. Writing a mock server by hand is tedious — you have to invent routes, statuses, headers, and response bodies. So I made har-mock. You export a .har file from browser DevTools, run one command, and get a local HTTP server that replays the recorded responses. What it does: Parses a .har file (the network log from Chrome or Firefox DevTools) Serves each recorded request by method and path Returns the original status, headers, and body Returns 404 for unknown routes Works offline, no config files Install:…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/4suicide322/i-built-a-tiny-tool-that-turns-a-har-file-into-a-local-mock-http-server-59ja

## Related notes
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-12-29-bulk-whois-lookup-in-python-a-list-of-domains-to-a-csv-with-registrar-expiry-and-ssl]]
- [[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]
- [[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]
- [[2026-11-14-what-is-pip-install-and-manage-python-packages]]
- [[2026-12-05-list-this-weeks-new-sec-form-d-filings-by-state-in-python]]
