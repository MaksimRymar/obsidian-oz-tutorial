---
title: How I Built a Zero-Browser Job Scraper Against Greenhouse, Lever, Ashby, SmartRecruiters,
  and Workable Official APIs
date: '2026-12-09'
source: https://dev.to/bbird923/how-i-built-a-zero-browser-job-scraper-against-greenhouse-lever-ashby-smartrecruiters-and-1plc
domain: Productivity
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-10-26-how-to-pull-job-postings-straight-from-company-career-sites-greenhouse-lever-ashby-workday-as-json]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-10-14-google-jobs-results-as-json-for-1-per-1000-jobs-no-proxies-no-browser]]'
- '[[2026-08-08-merging-job-postings-from-ten-ats-platforms-into-one-schema-and-the-four-fields-that-fight-back]]'
- '[[2026-11-11-i-aggregated-3-ats-job-boards-greenhouse-lever-ashby-into-one-normalized-dataset-heres-what-i-learned]]'
- '[[2026-10-22-how-to-scrape-job-postings-from-workable-personio-smartrecruiters-and-more-one-clean-feed]]'
status: unread
---

> **TL;DR:** Most job scrapers break every few weeks because they try to automate LinkedIn or Indeed with headless Chrome, fight residential proxies, and parse fragile DOM trees. If you only care about direct-from-company tech, AI, a…

## What’s new and why it matters
Most job scrapers break every few weeks because they try to automate LinkedIn or Indeed with headless Chrome, fight residential proxies, and parse fragile DOM trees. If you only care about direct-from-company tech, AI, and SaaS openings, there is a much simpler approach: query the public JSON endpoints exposed by the Applicant Tracking Systems (ATS) themselves. Over the past week I built and live-tested a zero-browser Python job collector covering 106 active tech companies (Stripe, OpenAI, Anthropic, Linear, Cloudflare, Figma, Datadog, Notion, Ramp, Vercel, Supabase, PostHog, and others) acros…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbird923/how-i-built-a-zero-browser-job-scraper-against-greenhouse-lever-ashby-smartrecruiters-and-1plc

## Related notes
- [[2026-10-26-how-to-pull-job-postings-straight-from-company-career-sites-greenhouse-lever-ashby-workday-as-json]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-10-14-google-jobs-results-as-json-for-1-per-1000-jobs-no-proxies-no-browser]]
- [[2026-08-08-merging-job-postings-from-ten-ats-platforms-into-one-schema-and-the-four-fields-that-fight-back]]
- [[2026-11-11-i-aggregated-3-ats-job-boards-greenhouse-lever-ashby-into-one-normalized-dataset-heres-what-i-learned]]
- [[2026-10-22-how-to-scrape-job-postings-from-workable-personio-smartrecruiters-and-more-one-clean-feed]]
