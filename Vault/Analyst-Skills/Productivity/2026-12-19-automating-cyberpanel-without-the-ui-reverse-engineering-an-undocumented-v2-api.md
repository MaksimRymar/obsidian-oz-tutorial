---
title: 'Automating CyberPanel Without the UI: Reverse-Engineering an Undocumented
  v2 API'
date: '2026-12-19'
source: https://dev.to/hoelee/automating-cyberpanel-without-the-ui-reverse-engineering-an-undocumented-v2-api-16m3
domain: Productivity
relevance: 🟡
tags:
- '#best-practice'
- '#productivity'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
- '[[2026-12-03-the-token-saver-i-vetted-and-never-installed]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** Originally published on my blog — read it there with the full context, code and updates . I run CyberPanel 2.4.4.1 inside an Ubuntu VM on my self-managed infrastructure to host a handful of small sites. It sits at https:…

## What’s new and why it matters
Originally published on my blog — read it there with the full context, code and updates . I run CyberPanel 2.4.4.1 inside an Ubuntu VM on my self-managed infrastructure to host a handful of small sites. It sits at https://panel.hoelee.com , reverse-proxied to an internal box. Recently I wanted to script two things against it — list my sites and delete one — without opening the browser. This is the story of finding that the "official" API doesn't exist anymore, and reverse-engineering the real one from what the Angular UI quietly calls under the hood. The problem: the documented API is gone Eve…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/hoelee/automating-cyberpanel-without-the-ui-reverse-engineering-an-undocumented-v2-api-16m3

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]
- [[2026-12-03-the-token-saver-i-vetted-and-never-installed]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
