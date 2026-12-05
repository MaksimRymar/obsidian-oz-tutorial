---
title: Running CPython inside an Android app with Chaquopy (and why the APK is 107
  MB)
date: '2026-12-05'
source: https://dev.to/ameen68_ali/running-cpython-inside-an-android-app-with-chaquopy-and-why-the-apk-is-107-mb-3mg2
domain: Python
relevance: 🟡
tags:
- '#python'
- '#tool'
related:
- '[[2026-11-22-i-built-an-ai-companion-app-with-no-backend-at-all]]'
- '[[2026-09-03-sql-basics-a-real-world-guide-to-databases-and-queries]]'
- '[[2026-09-03-how-we-put-16-database-engines-behind-one-result-grid]]'
- '[[2026-11-26-what-cms-is-that-website-using-how-to-check-a-sites-tech-stack-one-site-or-1000]]'
- '[[2026-07-02-an-al-writes-my-trading-code-three-gates-decide-if-it-ever-runs]]'
- '[[2026-11-19-dockerize-a-fastapi-app-dockerfile-to-running-container]]'
status: unread
---

> **TL;DR:** Every "run Python on your phone" option I tried fell into two camps: a thin client streaming code to a remote Jupyter kernel, or a REPL in a terminal emulator. Neither is a notebook. I wanted cells, persistent state, plo…

## What’s new and why it matters
Every "run Python on your phone" option I tried fell into two camps: a thin client streaming code to a remote Jupyter kernel, or a REPL in a terminal emulator. Neither is a notebook. I wanted cells, persistent state, plots, and files — with the phone in airplane mode. The result is EduPy : a Flutter app with CPython 3.10 embedded through Chaquopy . This post is about the parts that were hard, and the trade-offs I would make differently next time.

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ameen68_ali/running-cpython-inside-an-android-app-with-chaquopy-and-why-the-apk-is-107-mb-3mg2

## Related notes
- [[2026-11-22-i-built-an-ai-companion-app-with-no-backend-at-all]]
- [[2026-09-03-sql-basics-a-real-world-guide-to-databases-and-queries]]
- [[2026-09-03-how-we-put-16-database-engines-behind-one-result-grid]]
- [[2026-11-26-what-cms-is-that-website-using-how-to-check-a-sites-tech-stack-one-site-or-1000]]
- [[2026-07-02-an-al-writes-my-trading-code-three-gates-decide-if-it-ever-runs]]
- [[2026-11-19-dockerize-a-fastapi-app-dockerfile-to-running-container]]
