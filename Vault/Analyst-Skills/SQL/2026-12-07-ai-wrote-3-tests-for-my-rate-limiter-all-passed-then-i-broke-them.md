---
title: AI Wrote 3 Tests for My Rate Limiter. All Passed. Then I Broke Them.
date: '2026-12-07'
source: https://dev.to/shipstackai/ai-wrote-3-tests-for-my-rate-limiter-all-passed-then-i-broke-them-3dj4
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-18-how-to-check-your-rust-port-against-the-python-original-with-five-real-bugs-it-caught]]'
- '[[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]'
- '[[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]'
- '[[2026-04-22-your-pytest-retries-are-lying-to-you-the-hidden-cost-of---reruns-and-the-plugin-i-wrote-so-i-could-actually-see-what-my-]]'
- '[[2026-09-09-six-tables-out-of-260]]'
- '[[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]'
status: unread
---

> **TL;DR:** An AI wrote three tests for my rate limiter. All three passed on the first try. So I tried to break them, and found something the suite cannot see at all, plus one real bug it happily waved through. The setup The limiter…

## What’s new and why it matters
An AI wrote three tests for my rate limiter. All three passed on the first try. So I tried to break them, and found something the suite cannot see at all, plus one real bug it happily waved through. The setup The limiter is a fixed-window counter: at most N requests per window, tracked with a lock. The three tests check the obvious properties: A burst gets through, then requests are blocked. After the window passes, capacity comes back. Under 8 threads, the total allowed never exceeds capacity. Run against the real limiter in Python, all three pass: test_burst_then_block . . . ok test_never_ex…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/shipstackai/ai-wrote-3-tests-for-my-rate-limiter-all-passed-then-i-broke-them-3dj4

## Related notes
- [[2026-11-18-how-to-check-your-rust-port-against-the-python-original-with-five-real-bugs-it-caught]]
- [[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]
- [[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]
- [[2026-04-22-your-pytest-retries-are-lying-to-you-the-hidden-cost-of---reruns-and-the-plugin-i-wrote-so-i-could-actually-see-what-my-]]
- [[2026-09-09-six-tables-out-of-260]]
- [[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]
