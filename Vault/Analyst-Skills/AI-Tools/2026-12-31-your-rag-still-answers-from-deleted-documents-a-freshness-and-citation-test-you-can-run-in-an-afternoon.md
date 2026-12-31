---
title: 'Your RAG Still Answers from Deleted Documents: A Freshness and Citation Test
  You Can Run in an Afternoon'
date: '2026-12-31'
source: https://dev.to/wangguode/your-rag-still-answers-from-deleted-documents-a-freshness-and-citation-test-you-can-run-in-an-51km
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-11-14-sync-a-website-into-pinecone-or-qdrant-and-re-embed-only-the-chunks-that-changed]]'
- '[[2026-02-24-rag-from-scratch-build-a-system-that-answers-questions-from-your-docs]]'
status: unread
---

> **TL;DR:** A document assistant can pass a retrieval test today and fail the same question after someone edits or deletes a document. The user still gets a fluent answer, often with a citation, and nothing in the response says the…

## What’s new and why it matters
A document assistant can pass a retrieval test today and fail the same question after someone edits or deletes a document. The user still gets a fluent answer, often with a citation, and nothing in the response says the source is gone. One way to catch this is to run the same questions before and after changing a small set of documents. Below are the results from my evaluation harness on synthetic data, followed by a Python test you can adapt to your own RAG system. My earlier posts cover why incremental sync misses hard deletes and a general RAG evaluation checklist . This article turns the t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/wangguode/your-rag-still-answers-from-deleted-documents-a-freshness-and-citation-test-you-can-run-in-an-51km

## Related notes
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-11-14-sync-a-website-into-pinecone-or-qdrant-and-re-embed-only-the-chunks-that-changed]]
- [[2026-02-24-rag-from-scratch-build-a-system-that-answers-questions-from-your-docs]]
