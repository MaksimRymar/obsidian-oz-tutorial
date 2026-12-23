---
title: All 20 URLs ended in a 200. We had made up ten of them
date: '2026-12-23'
source: https://dev.to/aosa_agency/all-20-urls-ended-in-a-200-we-had-made-up-ten-of-them-39ih
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]'
- '[[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]'
- '[[2026-11-27-how-we-keep-a-230-page-static-site-fast-and-internally-linked-with-one-python-build-script]]'
- '[[2026-08-13-3-testing-habits-that-caught-bugs-before-my-users-did]]'
status: unread
---

> **TL;DR:** I gave our site a URL for a service we had never offered. It took me to the services index. I tried an equally bogus URL one level up. This time I landed on the homepage. Both pages looked fine. Both returned HTTP 200. A…

## What’s new and why it matters
I gave our site a URL for a service we had never offered. It took me to the services index. I tried an equally bogus URL one level up. This time I landed on the homepage. Both pages looked fine. Both returned HTTP 200. A migration check that followed redirects and kept only the final status would have passed both rows. I'm Vladimir from AOSA. This happened on our own site on December 22, 2026. We kept the original requests and ran them again the next evening after changing two rules. Here's the small regression test I wish we'd had before the first run. One path segment changed the result Our…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aosa_agency/all-20-urls-ended-in-a-200-we-had-made-up-ten-of-them-39ih

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]
- [[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]
- [[2026-11-27-how-we-keep-a-230-page-static-site-fast-and-internally-linked-with-one-python-build-script]]
- [[2026-08-13-3-testing-habits-that-caught-bugs-before-my-users-did]]
