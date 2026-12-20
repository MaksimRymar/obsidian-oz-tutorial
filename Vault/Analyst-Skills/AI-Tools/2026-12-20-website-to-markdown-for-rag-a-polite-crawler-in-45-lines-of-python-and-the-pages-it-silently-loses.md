---
title: 'Website to Markdown for RAG: a polite crawler in 45 lines of Python, and the
  pages it silently loses'
date: '2026-12-20'
source: https://dev.to/extascorp/website-to-markdown-for-rag-a-polite-crawler-in-45-lines-of-python-and-the-pages-it-silently-loses-5ekb
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]'
- '[[2026-11-16-how-to-get-cited-by-chatgpt-test-your-page-the-way-its-search-crawler-reads-it]]'
- '[[2026-11-20-your-llm-wiki-remembers-facts-teach-it-how-you-work-too]]'
status: unread
---

> **TL;DR:** Feeding a documentation site to an LLM sounds like a download job: fetch the pages, strip the HTML, embed. In practice three things go wrong, and none of them raises an error. The menu and footer get embedded with every…

## What’s new and why it matters
Feeding a documentation site to an LLM sounds like a download job: fetch the pages, strip the HTML, embed. In practice three things go wrong, and none of them raises an error. The menu and footer get embedded with every page. Some pages come back with no content at all. And a careless crawler either ignores robots.txt or, worse, misreads it and skips a whole site it was allowed to read. Here is a small crawler that handles the three, what it printed on real sites on 2026-12-20, and where it stops being enough. Three checks before you embed anything 1. Is the text the article, or the page? A do…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/extascorp/website-to-markdown-for-rag-a-polite-crawler-in-45-lines-of-python-and-the-pages-it-silently-loses-5ekb

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]
- [[2026-11-16-how-to-get-cited-by-chatgpt-test-your-page-the-way-its-search-crawler-reads-it]]
- [[2026-11-20-your-llm-wiki-remembers-facts-teach-it-how-you-work-too]]
