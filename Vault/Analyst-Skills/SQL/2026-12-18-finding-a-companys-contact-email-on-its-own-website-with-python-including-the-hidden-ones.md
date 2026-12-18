---
title: Finding a company's contact email on its own website with Python, including
  the hidden ones
date: '2026-12-18'
source: https://dev.to/dryrunstudio/finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones-10fp
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
status: unread
---

> **TL;DR:** Say you have a list of company websites and you want the email and phone number each company publishes. You could open every site and click around for the contact page. Or you can write a small script that does the same…

## What’s new and why it matters
Say you have a list of company websites and you want the email and phone number each company publishes. You could open every site and click around for the contact page. Or you can write a small script that does the same clicking for you. Most of that script is simple. What takes work is that companies don't write their address on the page in one standard way. Some use a mail link, some put it in hidden structured data, and a lot of them disguise it so that spam robots can't harvest it. This post goes through each of those places with Python code you can run. You need three packages: pip instal…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dryrunstudio/finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones-10fp

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
