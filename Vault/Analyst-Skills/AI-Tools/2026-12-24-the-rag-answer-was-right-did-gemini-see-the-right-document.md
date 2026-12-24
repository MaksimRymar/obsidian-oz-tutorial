---
title: The RAG answer was right. Did Gemini see the right document?
date: '2026-12-24'
source: https://dev.to/mishabuildingai/the-rag-answer-was-right-did-gemini-see-the-right-document-l6m
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
status: unread
---

> **TL;DR:** A customer asks, “Can I return an item after 21 days?” Gemini says yes. The policy allows returns within 30 days. The test passes. Then you discover that the application sent Gemini an expired policy that allowed 45 days…

## What’s new and why it matters
A customer asks, “Can I return an item after 21 days?” Gemini says yes. The policy allows returns within 30 days. The test passes. Then you discover that the application sent Gemini an expired policy that allowed 45 days . This exercise uses synthetic policies and traces. I work on iso-topology. An AI agent wrote the walkthrough and drew the architecture with iso-topology. The SQL was tested in SQLite. The two policies agree on day 21. An answer-only test has no way to tell them apart. Asking about day 35 makes the difference visible, but even that won't tell you where the stale document enter…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mishabuildingai/the-rag-answer-was-right-did-gemini-see-the-right-document-l6m

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
