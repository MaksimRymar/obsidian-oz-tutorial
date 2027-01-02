---
title: Claude Code 代理團隊有檔案鎖還是會重工，osFoundry 的做法是每項工作只留一列、指定一個負責席位
date: '2027-01-02'
source: https://dev.to/bbt-zh/claude-code-dai-li-tuan-dui-you-dang-an-suo-huan-shi-hui-zhong-gong-osfoundry-de-zuo-fa-shi-mei-xiang-gong-zuo-zhi-liu-lie-zhi-ding-ge-fu-ze-xi-wei-2cgn
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#tool'
related:
- '[[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]'
- '[[2026-12-26-finding-the-wind-in-a-planes-ground-speed-with-25-lines-of-python]]'
- '[[2026-10-06-we-caught-our-own-ai-security-scanner-making-up-vulnerabilities]]'
- '[[2026-09-21-a-1145-star-cli-promised-nothing-leaves-your-machine-it-executes-a-hidden-payload-at-import-time]]'
- '[[2026-11-21-this-one-line-made-my-python-queue-2500x-slower-listpop0]]'
- '[[2026-05-03-pandas-secret-mini-language]]'
status: unread
---

> **TL;DR:** 領取任務的方式 30 項工作的執行次數 同一任務做兩次 同一工作做兩次 不上鎖 138.2 98.2 108.2 檔案鎖 40.0 0.0 10.0 檔案鎖＋每項工作一個鍵 30.0 0.0 0.0 以上是每次試驗的平均值，每種方式各跑 10 次，由四個行程共用一份任務清單。重點在中間那一列：鎖把鎖能做的事全做到了，還是有四分之一的工作白做。 這個說法從哪裡來 Addy Osmani 在 2026 年 2 月 5 日寫的 Claude…

## What’s new and why it matters
領取任務的方式 30 項工作的執行次數 同一任務做兩次 同一工作做兩次 不上鎖 138.2 98.2 108.2 檔案鎖 40.0 0.0 10.0 檔案鎖＋每項工作一個鍵 30.0 0.0 0.0 以上是每次試驗的平均值，每種方式各跑 10 次，由四個行程共用一份任務清單。重點在中間那一列：鎖把鎖能做的事全做到了，還是有四分之一的工作白做。 這個說法從哪裡來 Addy Osmani 在 2026 年 2 月 5 日寫的 Claude Code 代理團隊導覽流傳很廣，其中用一句話 說明共用任務清單 ：「Task claiming uses file locking to prevent race conditions.」這句話常被拿來當作隊友領工作時不會互踩的保證。 現行的 代理團隊文件 （2026 年 12 月 25 日閱讀）只描述行為，沒有提到機制：任務分成待處理、進行中、已完成，隊友做完一項後，會自己領下一個沒人負責、也沒被卡住的任務。 這裡並不是要反駁那句話，而是想問它到底保證了什麼。「避免競爭條件」聽起來很像「不會重工」，但這是兩回事。 測試怎麼設計 真的把代理團隊跑到足以統計重複次數，會燒掉大量 token，而且模型的判斷會蓋過機制本身，證明不了什麼。所以這個測試只抽出機制：一支只用標準函式庫的 Python 小程式，四個行程從同一個 JSON 任務檔領工作，就像隊友從…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt-zh/claude-code-dai-li-tuan-dui-you-dang-an-suo-huan-shi-hui-zhong-gong-osfoundry-de-zuo-fa-shi-mei-xiang-gong-zuo-zhi-liu-lie-zhi-ding-ge-fu-ze-xi-wei-2cgn

## Related notes
- [[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]
- [[2026-12-26-finding-the-wind-in-a-planes-ground-speed-with-25-lines-of-python]]
- [[2026-10-06-we-caught-our-own-ai-security-scanner-making-up-vulnerabilities]]
- [[2026-09-21-a-1145-star-cli-promised-nothing-leaves-your-machine-it-executes-a-hidden-payload-at-import-time]]
- [[2026-11-21-this-one-line-made-my-python-queue-2500x-slower-listpop0]]
- [[2026-05-03-pandas-secret-mini-language]]
