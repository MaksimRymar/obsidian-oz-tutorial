---
title: 'Catch Visual Regressions After Every Deploy: Screenshot Diffs in 70 Lines
  of Python'
date: '2026-12-13'
source: https://dev.to/robert_screenshotrender/catch-visual-regressions-after-every-deploy-screenshot-diffs-in-70-lines-of-python-529k
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]'
status: unread
---

> **TL;DR:** Unit tests tell you the checkout function still returns the right total. They don't tell you that a CSS change pushed the "Pay" button under the footer, that a font failed to load, or that a cookie banner now covers half…

## What’s new and why it matters
Unit tests tell you the checkout function still returns the right total. They don't tell you that a CSS change pushed the "Pay" button under the footer, that a font failed to load, or that a cookie banner now covers half of the pricing page. Those bugs ship because nobody looked. Visual regression testing is the boring fix: take a screenshot of each important page, keep it as a baseline, and after every deploy take a new one and compare. If too many pixels changed, fail the job and show a picture of what moved. Tools like BackstopJS, Percy and Playwright's toHaveScreenshot do this well, but th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/robert_screenshotrender/catch-visual-regressions-after-every-deploy-screenshot-diffs-in-70-lines-of-python-529k

## Related notes
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]
