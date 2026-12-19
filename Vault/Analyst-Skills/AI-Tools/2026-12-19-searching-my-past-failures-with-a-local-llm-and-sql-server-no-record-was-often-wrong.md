---
title: 'Searching My Past Failures with a Local LLM and SQL Server: "No Record" Was
  Often Wrong'
date: '2026-12-19'
source: https://dev.to/maruhana/searching-my-past-failures-with-a-local-llm-and-sql-server-no-record-was-often-wrong-400j
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-17-asking-sql-server-work-questions-with-a-local-llm-totals-were-mostly-right-company-names-needed-candidate-values]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
- '[[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]'
status: unread
---

> **TL;DR:** I asked a local LLM to look up my past failures by writing SQL. It said there was no record for 14 of 20 questions, and 11 of those had one. A wider list, semantic search, and one extra sentence per record all helped. He…

## What’s new and why it matters
I asked a local LLM to look up my past failures by writing SQL. It said there was no record for 14 of 20 questions, and 11 of those had one. A wider list, semantic search, and one extra sentence per record all helped. Here is how much, on questions nobody had tuned for. This is an English adaptation of an article I originally published in Japanese on Zenn: 過去の失敗の記録をローカル LLM と SQL Server で引く。SQL で絞ると「無い」と言い、広く出すと拾える分が増えた . The measurements and conclusions are mine; I used an AI tool to help translate and restructure the text. The records and questions are in Japanese, and I translated the examp…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/maruhana/searching-my-past-failures-with-a-local-llm-and-sql-server-no-record-was-often-wrong-400j

## Related notes
- [[2026-12-17-asking-sql-server-work-questions-with-a-local-llm-totals-were-mostly-right-company-names-needed-candidate-values]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]
- [[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]
