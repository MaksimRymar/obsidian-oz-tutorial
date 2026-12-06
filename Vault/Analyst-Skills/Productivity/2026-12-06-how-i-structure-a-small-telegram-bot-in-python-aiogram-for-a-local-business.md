---
title: How I structure a small Telegram bot in Python (aiogram) for a local business
date: '2026-12-06'
source: https://dev.to/anaamhamidoslab/how-i-structure-a-small-telegram-bot-in-python-aiogram-for-a-local-business-4k78
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#support-analytics'
related:
- '[[2026-11-09-automating-smm-panel-orders-with-python-a-tiny-wrapper-for-the-apiv2-pattern]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-06-12-build-a-rag-chatbot-from-scratch-in-about-40-lines-of-python]]'
- '[[2026-09-25-marimo-the-reactive-python-notebook-for-reproducible-data-work]]'
- '[[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]'
- '[[2026-05-30-simple-sql-tool]]'
status: unread
---

> **TL;DR:** Small businesses often ask me for the same thing: a Telegram bot that answers common questions, takes simple requests and pings the owner. Here is the structure I use. It stays small and is easy to hand over. Layout bot/…

## What’s new and why it matters
Small businesses often ask me for the same thing: a Telegram bot that answers common questions, takes simple requests and pings the owner. Here is the structure I use. It stays small and is easy to hand over. Layout bot/ main.py # starts the bot handlers.py # commands and message handlers config.py # token and settings from environment variables data.json # FAQ answers the owner can edit A minimal handler (aiogram 3) import asyncio , json , os from aiogram import Bot , Dispatcher , F from aiogram . filters import Command from aiogram . types import Message bot = Bot ( os . environ [ "BOT_TOKEN…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/anaamhamidoslab/how-i-structure-a-small-telegram-bot-in-python-aiogram-for-a-local-business-4k78

## Related notes
- [[2026-11-09-automating-smm-panel-orders-with-python-a-tiny-wrapper-for-the-apiv2-pattern]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-06-12-build-a-rag-chatbot-from-scratch-in-about-40-lines-of-python]]
- [[2026-09-25-marimo-the-reactive-python-notebook-for-reproducible-data-work]]
- [[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]
- [[2026-05-30-simple-sql-tool]]
