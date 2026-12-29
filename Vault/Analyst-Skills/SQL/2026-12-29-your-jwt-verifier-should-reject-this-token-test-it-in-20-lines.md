---
title: Your JWT verifier should reject this token. Test it in 20 lines.
date: '2026-12-29'
source: https://dev.to/developer_tech/your-jwt-verifier-should-reject-this-token-test-it-in-20-lines-5bc7
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-12-03-the-token-saver-i-vetted-and-never-installed]]'
- '[[2026-12-20-point-your-fal-client-at-cld-seedance-2526-kling-40-and-minimax-h3-with-no-code-changes]]'
status: unread
---

> **TL;DR:** A JWT header can say "alg": "none" . That means: no signature, trust me anyway. If your server believes that header, anyone can edit the payload, set "role": "admin" , delete the signature, and walk in. No password. No k…

## What’s new and why it matters
A JWT header can say "alg": "none" . That means: no signature, trust me anyway. If your server believes that header, anyone can edit the payload, set "role": "admin" , delete the signature, and walk in. No password. No key. Just base64. Here is the test, and the fix, in plain Python. No libraries to install. Why this works A JWT has three parts: header, payload, signature. The header names the signing algorithm. That is the trap. The token itself tells your server how to check it. An attacker controls the token, so an attacker can pick the weakest option your verifier accepts. none is the weak…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/developer_tech/your-jwt-verifier-should-reject-this-token-test-it-in-20-lines-5bc7

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-12-03-the-token-saver-i-vetted-and-never-installed]]
- [[2026-12-20-point-your-fal-client-at-cld-seedance-2526-kling-40-and-minimax-h3-with-no-code-changes]]
