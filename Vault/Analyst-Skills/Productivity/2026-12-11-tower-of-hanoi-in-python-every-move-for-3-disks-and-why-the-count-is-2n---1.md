---
title: 'Tower of Hanoi in Python: every move for 3 disks, and why the count is 2^n
  - 1'
date: '2026-12-11'
source: https://dev.to/gtuhero/tower-of-hanoi-in-python-every-move-for-3-disks-and-why-the-count-is-2n-1-9ip
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
related:
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-09-25-marimo-the-reactive-python-notebook-for-reproducible-data-work]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]'
- '[[2026-09-28-practice-pandas-and-numpy-without-installing-anything-free-browser-compiler]]'
- '[[2026-07-20-building-a-right-click-query-this-file-workflow-in-vs-code-with-duckdb]]'
status: unread
---

> **TL;DR:** Tower of Hanoi is the recursion example that shows up in programming and data structures papers. Writing the recursive function is short. The marks usually depend on tracing the moves in the right order and stating the n…

## What’s new and why it matters
Tower of Hanoi is the recursion example that shows up in programming and data structures papers. Writing the recursive function is short. The marks usually depend on tracing the moves in the right order and stating the number of moves. Rules in one breath Move n disks from A to C using B as the spare. Move one disk at a time, and never put a larger disk on a smaller one. The code moves = 0 def hanoi ( n , src , aux , dst ) : global moves if n == 0 : return hanoi ( n - 1 , src , dst , aux ) moves += 1 print ( f "Move {moves}: disk {n} from {src} to {dst}" ) hanoi ( n - 1 , aux , src , dst ) han…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gtuhero/tower-of-hanoi-in-python-every-move-for-3-disks-and-why-the-count-is-2n-1-9ip

## Related notes
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-09-25-marimo-the-reactive-python-notebook-for-reproducible-data-work]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]
- [[2026-09-28-practice-pandas-and-numpy-without-installing-anything-free-browser-compiler]]
- [[2026-07-20-building-a-right-click-query-this-file-workflow-in-vs-code-with-duckdb]]
