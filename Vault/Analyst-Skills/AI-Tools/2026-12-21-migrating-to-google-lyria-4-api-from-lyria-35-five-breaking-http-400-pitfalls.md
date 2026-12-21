---
title: 'Migrating to Google Lyria 4 API from lyria-3.5: Five Breaking HTTP 400 Pitfalls'
date: '2026-12-21'
source: https://dev.to/slivenred/migrating-to-google-lyria-4-api-from-lyria-35-five-breaking-http-400-pitfalls-5296
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#python'
related:
- '[[2026-11-07-gemini-omni-12-flash-generates-and-edits-15-second-videos-in-the-gemini-api-for-007-a-second]]'
- '[[2026-07-17-getting-started-with-kimi-k3-api-setup-code-examples-and-first-impressions]]'
- '[[2026-03-28-veo3-api-tutorial-generate-ai-videos-in-3-lines-of-code-python-js]]'
- '[[2026-11-13-adding-oauth-to-a-remote-mcp-server-and-five-checks-that-catch-the-usual-bugs]]'
- '[[2026-11-14-openai-timeout60-never-fired-on-a-stream-with-keep-alives]]'
- '[[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]'
status: unread
---

> **TL;DR:** 2026 年 12 月 15 日 Google DeepMind 同步做了兩件牽動所有音訊開發團隊的大事：發布支援 48 kHz 歌曲藍圖與多輪局部編輯的新模型 lyria-4 ，同時正式關閉實驗期即時串流模型 lyria-realtime-exp 與 BidiGenerateMusic WebSocket 端點。 許多工程師的第一反應，是在既有的 google-genai 程式碼裡直接把 model="lyria-3.5" 字串取代成…

## What’s new and why it matters
2026 年 12 月 15 日 Google DeepMind 同步做了兩件牽動所有音訊開發團隊的大事：發布支援 48 kHz 歌曲藍圖與多輪局部編輯的新模型 lyria-4 ，同時正式關閉實驗期即時串流模型 lyria-realtime-exp 與 BidiGenerateMusic WebSocket 端點。 許多工程師的第一反應，是在既有的 google-genai 程式碼裡直接把 model="lyria-3.5" 字串取代成 model="lyria-4" ，或者把舊的即時端點導向新模型。但在 Whoops SEO 於 2026 年 12 月 16 日逐條核對 Gemini API 官方音樂生成文件、模型卡與棄用公告後，確認直接字串取代會立刻踩進五個會直接噴 400 或 404 的破壞性變動。 踩坑 1：沒鎖定 v1beta 直接回 404 新版 google-genai SDK 預設連線 v1 ，而 lyria-4 的 Interactions API 端點目前掛在 v1beta 。初始化 genai.Client 時若沒有明確寫進 http_options=types.HttpOptions(api_version="v1beta", timeout=300_000) ，第一次送出請求就會收到 404 。順手把 timeout 拉到 300 秒也很必要，避免長曲運算…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/slivenred/migrating-to-google-lyria-4-api-from-lyria-35-five-breaking-http-400-pitfalls-5296

## Related notes
- [[2026-11-07-gemini-omni-12-flash-generates-and-edits-15-second-videos-in-the-gemini-api-for-007-a-second]]
- [[2026-07-17-getting-started-with-kimi-k3-api-setup-code-examples-and-first-impressions]]
- [[2026-03-28-veo3-api-tutorial-generate-ai-videos-in-3-lines-of-code-python-js]]
- [[2026-11-13-adding-oauth-to-a-remote-mcp-server-and-five-checks-that-catch-the-usual-bugs]]
- [[2026-11-14-openai-timeout60-never-fired-on-a-stream-with-keep-alives]]
- [[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]
