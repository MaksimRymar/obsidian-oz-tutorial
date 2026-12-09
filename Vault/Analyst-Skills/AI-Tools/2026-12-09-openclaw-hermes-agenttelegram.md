---
title: 從 OpenClaw 換到 Hermes Agent：Telegram 入口搬家，角色後端留下
date: '2026-12-09'
source: https://dev.to/jimmy_3c703d/cong-openclaw-huan-dao-hermes-agenttelegram-ru-kou-ban-jia-jiao-se-hou-duan-liu-xia-2bhl
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#tool'
- '#tutorial'
related:
- '[[2026-03-20-youtube-has-a-hidden-api-that-needs-no-api-key-heres-how-to-use-it]]'
- '[[2026-05-10-from-pydantic-model-to-ai-agent-in-10-lines-of-python]]'
- '[[2026-05-10-i-built-a-10month-claude-api-heres-the-curl-command]]'
- '[[2026-10-23-calling-open-models-inside-a-tee-with-the-openai-python-sdk]]'
- '[[2026-10-12-one-api-key-for-claude-gpt-gemini-grok-deepseek-flux-and-veo]]'
- '[[2026-06-19-use-gpt-claude-and-gemini-with-the-openai-sdk---one-baseurl-any-language]]'
status: unread
---

> **TL;DR:** 一句話結論：聊天入口換框架時，先把「收訊息、管理對話」與「角色怎麼工作」分開，才不用連後端一起重寫。 這篇怎麼讀 這篇分成五關，一關只講一個觀念。每關最後有一題確認題，不確定的話，點開解說會再用另一個例子講一次。 第一關：這篇想解決什麼問題 第二關：先切邊界，決定什麼要搬、什麼留下 第三關：接上模型後端，把角色包成 Skill 第四關：建主題，再切換正式 bot 第五關：角色不記得上一棒 時間不夠的話，讀完第一、二關和第五關就能掌握重點…

## What’s new and why it matters
一句話結論：聊天入口換框架時，先把「收訊息、管理對話」與「角色怎麼工作」分開，才不用連後端一起重寫。 這篇怎麼讀 這篇分成五關，一關只講一個觀念。每關最後有一題確認題，不確定的話，點開解說會再用另一個例子講一次。 第一關：這篇想解決什麼問題 第二關：先切邊界，決定什麼要搬、什麼留下 第三關：接上模型後端，把角色包成 Skill 第四關：建主題，再切換正式 bot 第五關：角色不記得上一棒 時間不夠的話，讀完第一、二關和第五關就能掌握重點，第三、四關是實作。 第一關：這篇想解決什麼問題 原本用 OpenClaw 接 Telegram，讓一個負責分派的 PM 角色接住訊息，再依問題交給 SRE、Analyst 或 QA。查狀態、找資料、跑檢查，各有自己的角色設定與工具。 用久了，需求開始偏向對話本身，出現兩個問題： 問題一： 日常問題和技術討論擠在同一段對話裡，想分開放。 問題二： 跨次對話記不住偏好，做過的流程也沒辦法累積成 Skill。 Hermes Agent 把持續記憶、可建立與重用的 Skill，以及聊天平台入口放在同一個 agent 裡，剛好對上當時想補的能力。Telegram 的多主題尤其有用：同一個 bot 私訊裡可以分開談不同事情，各主題有自己的對話 session。 官方 Telegram 文件 有建立方式。 項目 原本 換成 Hermes 後 對話分類 全部在同一…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jimmy_3c703d/cong-openclaw-huan-dao-hermes-agenttelegram-ru-kou-ban-jia-jiao-se-hou-duan-liu-xia-2bhl

## Related notes
- [[2026-03-20-youtube-has-a-hidden-api-that-needs-no-api-key-heres-how-to-use-it]]
- [[2026-05-10-from-pydantic-model-to-ai-agent-in-10-lines-of-python]]
- [[2026-05-10-i-built-a-10month-claude-api-heres-the-curl-command]]
- [[2026-10-23-calling-open-models-inside-a-tee-with-the-openai-python-sdk]]
- [[2026-10-12-one-api-key-for-claude-gpt-gemini-grok-deepseek-flux-and-veo]]
- [[2026-06-19-use-gpt-claude-and-gemini-with-the-openai-sdk---one-baseurl-any-language]]
