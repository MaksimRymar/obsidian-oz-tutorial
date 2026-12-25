---
title: Why Naive regex robots.txt Checkers False-Positive on GPTBot (and a Zero-Dep
  RFC 9309 Python CLI)
date: '2026-12-25'
source: https://dev.to/nrizevdjowxp/why-naive-regex-robotstxt-checkers-false-positive-on-gptbot-and-a-zero-dep-rfc-9309-python-cli-3eao
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-20-extract-every-url-from-a-sitemapxml-in-python-indexes-gz-robotstxt-and-spot-competitors-new-pages]]'
- '[[2026-11-07-a-broken-link-and-seo-audit-of-your-whole-site-with-a-ranked-fix-list-for-your-developer]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** A couple of weeks ago, I ran an internal site-audit script across a batch of small-business websites to check whether they were accidentally blocking AI search crawlers ( GPTBot , OAI-SearchBot , ClaudeBot , PerplexityBo…

## What’s new and why it matters
A couple of weeks ago, I ran an internal site-audit script across a batch of small-business websites to check whether they were accidentally blocking AI search crawlers ( GPTBot , OAI-SearchBot , ClaudeBot , PerplexityBot ). The script flagged one of my own static sites as blocking AI bots. The site's /robots.txt looked like this: User-agent: * Allow: / User-agent: GPTBot Allow: / User-agent: ClaudeBot Allow: / User-agent: PerplexityBot Allow: / Nothing was blocked. Every bot was explicitly allowed . Yet my own audit script had this line buried in it: robots_blocks_ai = bool ( re . search ( r…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/nrizevdjowxp/why-naive-regex-robotstxt-checkers-false-positive-on-gptbot-and-a-zero-dep-rfc-9309-python-cli-3eao

## Related notes
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-20-extract-every-url-from-a-sitemapxml-in-python-indexes-gz-robotstxt-and-spot-competitors-new-pages]]
- [[2026-11-07-a-broken-link-and-seo-audit-of-your-whole-site-with-a-ranked-fix-list-for-your-developer]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
