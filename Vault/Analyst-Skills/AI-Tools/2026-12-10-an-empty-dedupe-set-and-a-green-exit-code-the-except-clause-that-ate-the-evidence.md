---
title: 'An Empty Dedupe Set and a Green Exit Code: The except Clause That Ate the
  Evidence'
date: '2026-12-10'
source: https://dev.to/dafili/an-empty-dedupe-set-and-a-green-exit-code-the-except-clause-that-ate-the-evidence-155g
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-09-18-rabbitmq-vs-kafka-for-data-engineering-queues-vs-logs-when-each-wins]]'
- '[[2026-09-24-our-two-state-ucc-run-returned-200-rows-127-filings-and-zero-from-colorado]]'
- '[[2026-09-25-if-a-list-endpoint-returns-exactly-as-many-rows-as-you-asked-for-you-have-a-bug]]'
status: unread
---

> **TL;DR:** 2026-11-10, mid-morning, my batch runner printed sent 0, skipped 0 and exited 0. I had read that line before and always read it as "nothing new in the queue". Except the same three addresses were sitting in the ledger fr…

## What’s new and why it matters
2026-11-10, mid-morning, my batch runner printed sent 0, skipped 0 and exited 0. I had read that line before and always read it as "nothing new in the queue". Except the same three addresses were sitting in the ledger from the previous run, and the report was telling me there was nothing to skip. The exit code was zero. So was the skip count. I assumed the ledger path was wrong. A wrong volume, a wrong cwd, a container that could not see the file — that is the boring answer, and usually the right one. This was not it. The file was there, stat returned a sane size, and the loader still handed m…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dafili/an-empty-dedupe-set-and-a-green-exit-code-the-except-clause-that-ate-the-evidence-155g

## Related notes
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-09-18-rabbitmq-vs-kafka-for-data-engineering-queues-vs-logs-when-each-wins]]
- [[2026-09-24-our-two-state-ucc-run-returned-200-rows-127-filings-and-zero-from-colorado]]
- [[2026-09-25-if-a-list-endpoint-returns-exactly-as-many-rows-as-you-asked-for-you-have-a-bug]]
