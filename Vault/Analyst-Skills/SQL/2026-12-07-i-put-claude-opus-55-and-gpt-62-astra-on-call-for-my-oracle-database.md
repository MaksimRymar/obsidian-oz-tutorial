---
title: I Put Claude Opus 5.5 and GPT-6.2 Astra On Call for My Oracle Database
date: '2026-12-07'
source: https://dev.to/the_dba/i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database-3a1j
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]'
- '[[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-06-24-i-am-not-a-developer-i-built-a-database-audit-script-with-deepseek-here-is-where-it-went-wrong]]'
status: unread
---

> **TL;DR:** Hey folks, this time I didn't fix the database myself. I handed the pager to two AI models. Claude Opus 5.5 and GPT-6.2 Astra got the same incident ticket on the same busy Oracle database, one after the other, and I watc…

## What’s new and why it matters
Hey folks, this time I didn't fix the database myself. I handed the pager to two AI models. Claude Opus 5.5 and GPT-6.2 Astra got the same incident ticket on the same busy Oracle database, one after the other, and I watched every single SQL statement they sent. What I really wanted to know was simple: which one would I trust with what at 2 AM, and can a handful of lab runs even answer that? Short version: both did the core job right every time, the differences were small but real, and the noise in my own lab was bigger than I expected. Below are the setup, the commands, the numbers, and the th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/the_dba/i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database-3a1j

## Related notes
- [[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]
- [[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-06-24-i-am-not-a-developer-i-built-a-database-audit-script-with-deepseek-here-is-where-it-went-wrong]]
