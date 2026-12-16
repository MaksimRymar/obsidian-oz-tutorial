---
title: How to find YouTube outlier videos with Python (no API key, no quota)
date: '2026-12-16'
source: https://dev.to/mohammed_samaan_b256ef3f5/how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota-585b
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-11-05-how-to-monitor-reddit-for-brand-mentions-automatically-with-slack-and-email-alerts]]'
- '[[2026-12-13-track-new-job-postings-at-companies]]'
- '[[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]'
status: unread
---

> **TL;DR:** An "outlier" is a video that got far more views than its channel usually gets. Creators study them because they show a topic or title people clearly want, before everyone copies it. Paid tools charge a monthly fee for th…

## What’s new and why it matters
An "outlier" is a video that got far more views than its channel usually gets. Creators study them because they show a topic or title people clearly want, before everyone copies it. Paid tools charge a monthly fee for this. The math is simple enough to understand in five minutes, so here it is, plus a way to run it without fighting the YouTube Data API quota. The math For each video: outlier score = video views / median views of the channel's recent uploads Three details matter: Use the median, not the average. One old viral hit pushes the average up and hides new outliers. The median ignores…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mohammed_samaan_b256ef3f5/how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota-585b

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-11-05-how-to-monitor-reddit-for-brand-mentions-automatically-with-slack-and-email-alerts]]
- [[2026-12-13-track-new-job-postings-at-companies]]
- [[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]
