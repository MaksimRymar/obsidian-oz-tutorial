---
title: 'Hexagonal Architecture, Revisited: Four Layers and Two Arrows'
date: '2026-12-29'
source: https://dev.to/seanxlchen/hexagonal-architecture-revisited-four-layers-and-two-arrows-5d1h
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
- '[[2026-06-25-what-actually-happens-when-you-type-what-is-python-into-chatgpt]]'
- '[[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]'
status: unread
---

> **TL;DR:** I've been studying hexagonal architecture (ports and adapters) from both ends: reading a service at work that was already built that way, and building a minimal version from scratch in an empty repo. What follows is orde…

## What’s new and why it matters
I've been studying hexagonal architecture (ports and adapters) from both ends: reading a service at work that was already built that way, and building a minimal version from scratch in an empty repo. What follows is ordered by what matters, not by the order I figured it out. The first two sections are the foundation; everything else follows from them. 1. Four layers, and the question each one answers Here is the whole mental model up front. Most introductions skip the application layer, and that is precisely the one people get wrong in practice. api/ inbound adapter how the outside gets in app…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/seanxlchen/hexagonal-architecture-revisited-four-layers-and-two-arrows-5d1h

## Related notes
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]
- [[2026-06-25-what-actually-happens-when-you-type-what-is-python-into-chatgpt]]
- [[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]
