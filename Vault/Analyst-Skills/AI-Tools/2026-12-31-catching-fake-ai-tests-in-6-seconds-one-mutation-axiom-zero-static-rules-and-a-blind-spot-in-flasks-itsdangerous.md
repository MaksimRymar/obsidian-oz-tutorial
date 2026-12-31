---
title: 'Catching Fake AI Tests in 6 Seconds: One Mutation Axiom, Zero Static Rules
  (and a Blind Spot in Flask''s itsdangerous)'
date: '2026-12-31'
source: https://dev.to/physmatlab/catching-fake-ai-tests-in-6-seconds-one-mutation-axiom-zero-static-rules-and-a-blind-spot-in-410c
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-07-23-the-devops-team-that-never-sleeps]]'
- '[[2026-02-24-your-ai-agents-have-5-months-to-comply-with-the-eu-ai-act-heres-what-youre-missing]]'
- '[[2026-04-27-archery-cli-a-psql-style-cli-for-archery-query-databases-from-terminal-or-ai-agents]]'
- '[[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]'
- '[[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]'
- '[[2026-10-01-my-code-reviewer-scored-a-nonexistent-directory-100100-and-exited-0]]'
status: unread
---

> **TL;DR:** If you use Claude Code, Cursor, or Codex to write tests, you've probably hit the worst failure mode in modern CI: fake green tests . The agent mocks out the function under test, downgrades assertEqual to assertIsNotNone…

## What’s new and why it matters
If you use Claude Code, Cursor, or Codex to write tests, you've probably hit the worst failure mode in modern CI: fake green tests . The agent mocks out the function under test, downgrades assertEqual to assertIsNotNone , swallows an exception, or wraps a tautology 5 helpers deep so AST/regex linters pass cleanly. Static rules can never finish that whack-a-mole fight. So we deleted every static cheat rule and built VeriSeal Proof-of-Kill (PoK) — a zero-dependency MIT CLI & GitHub Action around one falsification axiom: Dual Baseline Pass : Unmodified tests run twice (kills always-fail exit 1 tr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/physmatlab/catching-fake-ai-tests-in-6-seconds-one-mutation-axiom-zero-static-rules-and-a-blind-spot-in-410c

## Related notes
- [[2026-07-23-the-devops-team-that-never-sleeps]]
- [[2026-02-24-your-ai-agents-have-5-months-to-comply-with-the-eu-ai-act-heres-what-youre-missing]]
- [[2026-04-27-archery-cli-a-psql-style-cli-for-archery-query-databases-from-terminal-or-ai-agents]]
- [[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]
- [[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]
- [[2026-10-01-my-code-reviewer-scored-a-nonexistent-directory-100100-and-exited-0]]
