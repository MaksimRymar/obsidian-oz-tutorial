---
title: Blocking images in Playwright cost us more proxy traffic, not less
date: '2026-12-09'
source: https://dev.to/alkaznodemaven/blocking-images-in-playwright-cost-us-more-proxy-traffic-not-less-oe3
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#tool'
related:
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-09-08-40-of-pages-are-empty-over-plain-http]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-06-07-get-any-instagram-profile-data-in-10-lines-of-python]]'
- '[[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]'
status: unread
---

> **TL;DR:** Playwright's own docs show how to save bandwidth by aborting image requests in a route handler. We added that to a proxy cost test to see how much it saves on a metered residential proxy. On all three sites it cost more,…

## What’s new and why it matters
Playwright's own docs show how to save bandwidth by aborting image requests in a route handler. We added that to a proxy cost test to see how much it saves on a metered residential proxy. On all three sites it cost more, up to 3.6 times. The test Three sites: Amazon search, public Instagram profiles, public TikTok profiles. Headless Chromium (patchright, a Playwright fork with the same routing code) through a residential proxy, a fresh browser profile and a new sticky proxy session every 10 pages, about 270 page loads per setup per site. Bytes were counted at a local relay between the browser…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/alkaznodemaven/blocking-images-in-playwright-cost-us-more-proxy-traffic-not-less-oe3

## Related notes
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-09-08-40-of-pages-are-empty-over-plain-http]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-06-07-get-any-instagram-profile-data-in-10-lines-of-python]]
- [[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]
