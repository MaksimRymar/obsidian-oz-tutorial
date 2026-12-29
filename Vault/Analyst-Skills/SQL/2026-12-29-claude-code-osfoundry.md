---
title: 只給 Claude Code 唯讀的資料庫連線夠嗎？從 osFoundry 的存取權限清單來看
date: '2026-12-29'
source: https://dev.to/bbt-zh/zhi-gei-claude-code-wei-du-de-zi-liao-ku-lian-xian-gou-ma-cong-osfoundry-de-cun-qu-quan-xian-qing-dan-lai-kan-1ndn
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]'
- '[[2026-11-27-use-case-a-text-to-sql-agent-that-queries-a-read-only-copy-in-a-sandbox]]'
- '[[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-06-21-postgresql-23001-error-causes-and-solutions-complete-guide]]'
- '[[2026-10-19-a-read-only-sql-guard-for-llm-generated-queries-with-sqlglot]]'
status: unread
---

> **TL;DR:** Claude Code 官方文件對資料庫只給了一句建議：連線字串請用唯讀的資料庫使用者，這樣 Claude 執行的查詢就改不到資料（ MCP 文件 ，2026 年 12 月 25 日查閱）。這句話沒錯，只是讀完馬上會冒出一串問題，過去一年半的留言串和資安分析文裡，問的也都是同樣幾題。這篇筆記一題一題來，每一題都用一個拋棄式的 SQLite 檔（模擬一家茶葉店）做小測試，最後拿 osFoundry 的存取權限清單，看看權限設對的時候長什麼…

## What’s new and why it matters
Claude Code 官方文件對資料庫只給了一句建議：連線字串請用唯讀的資料庫使用者，這樣 Claude 執行的查詢就改不到資料（ MCP 文件 ，2026 年 12 月 25 日查閱）。這句話沒錯，只是讀完馬上會冒出一串問題，過去一年半的留言串和資安分析文裡，問的也都是同樣幾題。這篇筆記一題一題來，每一題都用一個拋棄式的 SQLite 檔（模擬一家茶葉店）做小測試，最後拿 osFoundry 的存取權限清單，看看權限設對的時候長什麼樣子。 測試內容：一個資料庫，裡面有 daily_sales （4,380 列）和 wholesale_leads （142 列，含一個虛構的聯絡方式欄位）。準備十種寫入手法，分別丟給三種「唯讀」。只用 Python 標準函式庫，亂數種子固定，跑一次大約 45 秒。 「我的工具只收 SELECT 開頭的語句，這樣算唯讀嗎？」 不算。只檢查是不是以 SELECT 或 WITH 開頭，十次寫入有四次穿過去： attempt prefix check session flag read-only connection plain DELETE blocked blocked blocked SELECT; then DELETE CHANGED blocked blocked WITH ... DELETE CHANGED blocked blocked…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/bbt-zh/zhi-gei-claude-code-wei-du-de-zi-liao-ku-lian-xian-gou-ma-cong-osfoundry-de-cun-qu-quan-xian-qing-dan-lai-kan-1ndn

## Related notes
- [[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]
- [[2026-11-27-use-case-a-text-to-sql-agent-that-queries-a-read-only-copy-in-a-sandbox]]
- [[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-06-21-postgresql-23001-error-causes-and-solutions-complete-guide]]
- [[2026-10-19-a-read-only-sql-guard-for-llm-generated-queries-with-sqlglot]]
