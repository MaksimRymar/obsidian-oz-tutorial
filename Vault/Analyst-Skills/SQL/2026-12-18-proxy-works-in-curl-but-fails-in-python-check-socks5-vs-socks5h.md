---
title: Proxy Works in curl but Fails in Python? Check socks5 vs. socks5h
date: '2026-12-18'
source: https://dev.to/veronique_yy/proxy-works-in-curl-but-fails-in-python-check-socks5-vs-socks5h-4jpi
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-12-a-python-tls-probe-that-keeps-certificate-verification-enabled]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
- '[[2026-07-19-python-quickstart-nutrition-data-in-10-lines]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-11-16-test-a-linux-health-warning-without-filling-your-disk]]'
status: unread
---

> **TL;DR:** You test a SOCKS5 proxy with curl. It works. You use the same host, port, and credentials in Python Requests—and the request fails. Before changing libraries or buying another proxy, compare the proxy URLs: curl: socks5h…

## What’s new and why it matters
You test a SOCKS5 proxy with curl. It works. You use the same host, port, and credentials in Python Requests—and the request fails. Before changing libraries or buying another proxy, compare the proxy URLs: curl: socks5h://PROXY_HOST:PROXY_PORT Python: socks5://PROXY_HOST:PROXY_PORT ^ missing h That extra h changes who resolves the destination hostname. If curl and Python use different resolvers, identical proxy credentials can still produce different results. Here is the quick change to try, followed by a script that compares both modes and a decision table for choosing your next step. Try th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/veronique_yy/proxy-works-in-curl-but-fails-in-python-check-socks5-vs-socks5h-4jpi

## Related notes
- [[2026-11-12-a-python-tls-probe-that-keeps-certificate-verification-enabled]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]
- [[2026-07-19-python-quickstart-nutrition-data-in-10-lines]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-11-16-test-a-linux-health-warning-without-filling-your-disk]]
