---
title: How I Built a Tamper-Evident SHA-256 Public Audit Ledger on a $16/mo Single
  VM
date: '2026-12-05'
source: https://dev.to/taoishi/how-i-built-a-tamper-evident-sha-256-public-audit-ledger-on-a-16mo-single-vm-c16
domain: SQL
relevance: 🔴
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-03-14-the-ai-engineering-stack-in-2026-what-to-learn-first]]'
- '[[2026-11-28-parse-rfc-4180-csv-markdown-tables-and-dialect-safe-sql-inserts-in-pure-browser-js-zero-dependencies]]'
- '[[2026-11-13-i-built-a-crypto-research-agent-in-150-lines-of-python-heres-the-code-runs-free-no-signup]]'
- '[[2026-03-15-i-built-an-ai-that-trades-crypto-and-options-automatically-here-are-the-real-pl-numbers]]'
- '[[2026-07-02-the-30-cheapest-ai-apis-in-2026-my-honest-open-source-take]]'
- '[[2026-05-31-how-i-built-reposense-a-github-intelligence-cli-with-coral-sql]]'
status: unread
---

> **TL;DR:** Most investing tools show cherry-picked backtest screenshots and quietly hide losing weeks. When I built IronRule AI as a solo developer, I wanted a verification layer that even I couldn't edit after the fact. Here is th…

## What’s new and why it matters
Most investing tools show cherry-picked backtest screenshots and quietly hide losing weeks. When I built IronRule AI as a solo developer, I wanted a verification layer that even I couldn't edit after the fact. Here is the exact ~$16/mo production stack running right now: Compute: Single GCP e2-small VM + Docker Compose (FastAPI, React/Vite, Nginx, Caddy auto-HTTPS) Database: SQLite (zero managed DB bill) with automated nightly snapshots Daily Hash Chain: After every US market close, a scheduled job appends our paper portfolio's percentage return vs. the S&P 500 into a chained SHA-256 ledger (…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/taoishi/how-i-built-a-tamper-evident-sha-256-public-audit-ledger-on-a-16mo-single-vm-c16

## Related notes
- [[2026-03-14-the-ai-engineering-stack-in-2026-what-to-learn-first]]
- [[2026-11-28-parse-rfc-4180-csv-markdown-tables-and-dialect-safe-sql-inserts-in-pure-browser-js-zero-dependencies]]
- [[2026-11-13-i-built-a-crypto-research-agent-in-150-lines-of-python-heres-the-code-runs-free-no-signup]]
- [[2026-03-15-i-built-an-ai-that-trades-crypto-and-options-automatically-here-are-the-real-pl-numbers]]
- [[2026-07-02-the-30-cheapest-ai-apis-in-2026-my-honest-open-source-take]]
- [[2026-05-31-how-i-built-reposense-a-github-intelligence-cli-with-coral-sql]]
