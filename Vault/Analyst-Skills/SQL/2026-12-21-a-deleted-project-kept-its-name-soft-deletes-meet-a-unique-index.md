---
title: 'A deleted project kept its name: soft deletes meet a unique index'
date: '2026-12-21'
source: https://dev.to/ericgitangu/a-deleted-project-kept-its-name-soft-deletes-meet-a-unique-index-1oel
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-10-12-your-ai-agent-needs-a-brake-pedal-stopping-loops-and-runaway-cost-at-runtime]]'
status: unread
---

> **TL;DR:** I'm Eric Gitangu. AgentPlane is my issue tracker with an AI planning team inside it, and it runs as a live demo . This is a bug from it that takes one delete to reach, and what I changed. The short version, for everyone…

## What’s new and why it matters
I'm Eric Gitangu. AgentPlane is my issue tracker with an AI planning team inside it, and it runs as a live demo . This is a bug from it that takes one delete to reach, and what I changed. The short version, for everyone Delete a project. Create a new one with the same name. The app answers "The backend service is unavailable". The backend was fine. The deleted project was hidden, not gone, and it still owned its name. A deleted project now gives its name up. The same change fixed two error messages that said less than they knew. What went wrong, for engineers Projects are soft-deleted: a delet…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ericgitangu/a-deleted-project-kept-its-name-soft-deletes-meet-a-unique-index-1oel

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-10-12-your-ai-agent-needs-a-brake-pedal-stopping-loops-and-runaway-cost-at-runtime]]
