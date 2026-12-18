---
title: 'Testing every tab still missed four bugs: a Playwright experiment'
date: '2026-12-18'
source: https://dev.to/member_daea122a/testing-every-tab-still-missed-four-bugs-a-playwright-experiment-1pk9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]'
- '[[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
status: unread
---

> **TL;DR:** Switch a checklist to English, then choose the second scenario. The tab lights up. The result underneath is blank. Here's the one-line change that produces that bug in a local copy of a working page: .scen-p2 > .lang-en…

## What’s new and why it matters
Switch a checklist to English, then choose the second scenario. The tab lights up. The result underneath is blank. Here's the one-line change that produces that bug in a local copy of a working page: .scen-p2 > .lang-en { display : none ! important ; } A test can click every language and every scenario and still miss this line. It only has to switch languages while scenario 1 is active, then run through the scenarios in the default language. To measure what slips through, this experiment uses a three-language GPSR/EPR checklist as the fixture. Its controls are labels for two groups of radio bu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/member_daea122a/testing-every-tab-still-missed-four-bugs-a-playwright-experiment-1pk9

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]
- [[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
