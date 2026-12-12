---
title: The file didn't change, but we parsed it 190 times a second
date: '2026-12-12'
source: https://dev.to/ilya_mozerov_867dbdd91feb/the-file-didnt-change-but-we-parsed-it-190-times-a-second-288a
domain: Productivity
relevance: 🟡
tags:
- '#best-practice'
- '#productivity'
related:
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-09-09-six-tables-out-of-260]]'
- '[[2026-08-09-my-mcp-servers-two-credential-checks-were-flagged-missing-five-days-ago-nobody-fixed-them]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-08-10-you-cannot-predict-what-an-llm-call-will-cost-before-you-make-it]]'
- '[[2026-08-13-3-testing-habits-that-caught-bugs-before-my-users-did]]'
status: unread
---

> **TL;DR:** Every program that shows you live state has a hot read path, and ours is a signal bus: one JSON file, registry.json , that declares for each named signal how long a reading stays fresh and which roles subscribe to it. A…

## What’s new and why it matters
Every program that shows you live state has a hot read path, and ours is a signal bus: one JSON file, registry.json , that declares for each named signal how long a reading stays fresh and which roles subscribe to it. A view frame reads it about 190 times, and 26 panes repaint every five seconds. On a busy host that made the view process the single most expensive unit in the plant, and the reason was smaller than it sounds. The cost was in a file nobody edited Each read called a function that loaded the registry and ran the JSON parser over it. That is about a millisecond a call: not much once…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ilya_mozerov_867dbdd91feb/the-file-didnt-change-but-we-parsed-it-190-times-a-second-288a

## Related notes
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-09-09-six-tables-out-of-260]]
- [[2026-08-09-my-mcp-servers-two-credential-checks-were-flagged-missing-five-days-ago-nobody-fixed-them]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-08-10-you-cannot-predict-what-an-llm-call-will-cost-before-you-make-it]]
- [[2026-08-13-3-testing-habits-that-caught-bugs-before-my-users-did]]
