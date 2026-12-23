---
title: My Agent Passed the Tests Before It Got My Correction
date: '2026-12-23'
source: https://dev.to/han_vigo_7aecf96f08a23b63/my-agent-passed-the-tests-before-it-got-my-correction-20a6
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]'
status: unread
---

> **TL;DR:** This is a submission for the Sentry Agent Tracing Challenge What I Built I asked my coding agent to turn a_b into a-b . Then I changed my mind. Keep the underscore. Pytest passed anyway. My correction was still sitting i…

## What’s new and why it matters
This is a submission for the Sentry Agent Tracing Challenge What I Built I asked my coding agent to turn a_b into a-b . Then I changed my mind. Keep the underscore. Pytest passed anyway. My correction was still sitting in the inbox. In that warm-up run, Sentry showed a 55.5-second wait before my client put the correction into a model request. The agent later told me the function now "Keeps underscores intact". Its regex, [^a-z0-9]+ , still removed them. The only visible test used Hello World! , which passes either way. So I wanted to know two things. How much of that wait could I cut, and how…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/han_vigo_7aecf96f08a23b63/my-agent-passed-the-tests-before-it-got-my-correction-20a6

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]
