---
title: Grading a site's security headers A to F in Python, and why a CSP is worth
  25 points
date: '2026-12-11'
source: https://dev.to/ochagstudio/grading-a-sites-security-headers-a-to-f-in-python-and-why-a-csp-is-worth-25-points-5bi8
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-18-how-we-grade-hundreds-of-sports-picks-a-day-in-public]]'
- '[[2026-09-24-should-you-pay-rs-50000-to-1-lakh-for-a-sql-course-when-free-is-available]]'
status: unread
---

> **TL;DR:** Checking whether a security header exists is easy. The hard part is deciding what counts as good enough, because a Content-Security-Policy that allows every inline script is "present" and still protects very little. This…

## What’s new and why it matters
Checking whether a security header exists is easy. The hard part is deciding what counts as good enough, because a Content-Security-Policy that allows every inline script is "present" and still protects very little. This post walks through a small grader I wrote: it fetches one page, awards points per header, and turns the total into a grade from A to F. The scale is my own choice for a quick look from outside, not an industry standard, so change the weights if you disagree. The weights Check Points Content-Security-Policy 25 Strict-Transport-Security 20 Framing protection ( X-Frame-Options or…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ochagstudio/grading-a-sites-security-headers-a-to-f-in-python-and-why-a-csp-is-worth-25-points-5bi8

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-18-how-we-grade-hundreds-of-sports-picks-a-day-in-public]]
- [[2026-09-24-should-you-pay-rs-50000-to-1-lakh-for-a-sql-course-when-free-is-available]]
