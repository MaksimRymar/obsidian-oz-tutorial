---
title: 'My Python Logger Wrote to a Full Disk, Printed Success and Exited 0: close()
  Got the Error and a Finalizer Dropped It'
date: '2026-12-16'
source: https://dev.to/superfunicular/my-python-logger-wrote-to-a-full-disk-printed-success-and-exited-0-close-got-the-error-and-a-1mpo
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-10-17-why-did-ls-sort-clip10-before-clip1-three-orders-for-one-folder-of-numbered-clips]]'
- '[[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]'
status: unread
---

> **TL;DR:** My clip logger printed logged clip_0412.mp4 and exited 0. The file it was logging to accepted nothing. stderr was empty: zero bytes. Python had seen the error, then dropped it, because the error showed up at a moment whe…

## What’s new and why it matters
My clip logger printed logged clip_0412.mp4 and exited 0. The file it was logging to accepted nothing. stderr was empty: zero bytes. Python had seen the error, then dropped it, because the error showed up at a moment when nothing was listening. The moment is close() . A Python file opened in text or buffered mode keeps what you write in memory and hands it to the operating system later. write() reports how many characters went into that buffer, not whether they reached the disk. When the disk is full, the failure arrives when the buffer is flushed: on flush() , on close() , or when the file ob…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/superfunicular/my-python-logger-wrote-to-a-full-disk-printed-success-and-exited-0-close-got-the-error-and-a-1mpo

## Related notes
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-10-17-why-did-ls-sort-clip10-before-clip1-three-orders-for-one-folder-of-numbered-clips]]
- [[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]
