---
title: Why your RAG chatbot gives wrong answers (and 4 fixes that actually work)
date: '2026-11-29'
source: https://dev.to/sofi_technies/why-your-rag-chatbot-gives-wrong-answers-and-4-fixes-that-actually-work-4cp9
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]'
- '[[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today-by-yourself]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
- '[[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today]]'
- '[[2026-10-07-build-a-rag-evaluation-set-before-you-ship-your-ai-feature]]'
status: unread
---

> **TL;DR:** Someone asks your support bot: "How much is shipping on a $40 order?" Your shipping page says: $9.95, free over $50. Your bot says: "Shipping costs vary depending on the product. Please contact us for details." Nobody to…

## What’s new and why it matters
Someone asks your support bot: "How much is shipping on a $40 order?" Your shipping page says: $9.95, free over $50. Your bot says: "Shipping costs vary depending on the product. Please contact us for details." Nobody touched the model. The page is in the knowledge base. So why is the bot wrong? From building and testing these bots, I've found that almost every wrong answer comes from one of four places . And swapping to a bigger model fixes none of them. 1. Chunking: the bot only sees half a fact RAG systems split your documents into chunks before searching them. A common default is "every 50…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sofi_technies/why-your-rag-chatbot-gives-wrong-answers-and-4-fixes-that-actually-work-4cp9

## Related notes
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]
- [[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today-by-yourself]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]
- [[2026-11-12-ai-brand-tracking-a-practical-check-you-can-run-today]]
- [[2026-10-07-build-a-rag-evaluation-set-before-you-ship-your-ai-feature]]
