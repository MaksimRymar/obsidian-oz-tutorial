---
title: 'Python Functions: Why Mutable Default Arguments Can Break Your Code'
date: '2026-12-31'
source: https://dev.to/coding_hub_fc1c033d7e3e33/python-functions-why-mutable-default-arguments-can-break-your-code-lf
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-20-pythons-mutable-default-argument-bug-run-one-call-at-a-time]]'
- '[[2026-09-02-the-impact-radius-refactor-around-every-caller-you-cant-see]]'
- '[[2026-10-02-a-pythonic-guide-to-functions]]'
- '[[2026-09-29-subqueries-ctes-two-ways-to-query-inside-a-query]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
status: unread
---

> **TL;DR:** A function can pass its first test and still fail on its next call. One surprisingly common example is a mutable default argument. 1. Reproduce the problem def add_task ( task , tasks = [ ] ) : tasks . append ( task ) re…

## What’s new and why it matters
A function can pass its first test and still fail on its next call. One surprisingly common example is a mutable default argument. 1. Reproduce the problem def add_task ( task , tasks = [ ] ) : tasks . append ( task ) return tasks print ( add_task ( "Read docs" ) ) # ['Read docs'] print ( add_task ( "Write tests" ) ) # ['Read docs', 'Write tests'] The second call might look like it should produce a fresh list. Instead, Python reuses the original default list. Default argument expressions are evaluated when the function is defined, not every time it runs. Lists and dictionaries can be changed i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/coding_hub_fc1c033d7e3e33/python-functions-why-mutable-default-arguments-can-break-your-code-lf

## Related notes
- [[2026-10-20-pythons-mutable-default-argument-bug-run-one-call-at-a-time]]
- [[2026-09-02-the-impact-radius-refactor-around-every-caller-you-cant-see]]
- [[2026-10-02-a-pythonic-guide-to-functions]]
- [[2026-09-29-subqueries-ctes-two-ways-to-query-inside-a-query]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
