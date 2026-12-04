---
title: SQL to get BOM and Pack Details for Print Book Business
date: '2026-12-04'
source: https://dev.to/ebspcharish/sql-to-get-bom-and-pack-details-for-print-book-business-3b6p
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-07-29-tracking-tableau-server-storage-over-time-with-postgresql]]'
- '[[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]'
- '[[2026-08-04-sql-pattern-series-20-the-filtered-aggregate-pattern]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]'
- '[[2026-10-26-i-built-a-bitcoin-grid-bot-and-i-am-paper-trading-it-in-public-before-i-sell-it]]'
status: unread
---

> **TL;DR:** --Pack Headers with Comps holding certain AnsCode Comps --- SELECT mp.organization_code Org, msi.segment1 Parent , nvl(msi2.ATTRIBUTE16,'N') CustomPK , BIC.ITEM_NUM Cmp_Seq, msi1.segment1 Component, msi.ATTRIBUTE1 HdrAns…

## What’s new and why it matters
--Pack Headers with Comps holding certain AnsCode Comps --- SELECT mp.organization_code Org, msi.segment1 Parent , nvl(msi2.ATTRIBUTE16,'N') CustomPK , BIC.ITEM_NUM Cmp_Seq, msi1.segment1 Component, msi.ATTRIBUTE1 HdrAnsCode, msi1.attribute1 CmpAnsCode ,CASE WHEN LENGTH(msi.attribute2) BETWEEN 10 AND 20 THEN TO_CHAR(TO_DATE(msi.attribute2,'YYYY/MM/DD HH24:MI:SS'),'DD-MON-YYYY') ELSE NULL END AS PackPubDt ,CASE WHEN LENGTH(msi1.attribute2) BETWEEN 10 AND 20 THEN TO_CHAR(TO_DATE(msi1.attribute2,'YYYY/MM/DD HH24:MI:SS'),'DD-MON-YYYY') ELSE NULL END AS CompPubDt , msi.STOCK_ENABLED_FLAG StkEnabled…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ebspcharish/sql-to-get-bom-and-pack-details-for-print-book-business-3b6p

## Related notes
- [[2026-07-29-tracking-tableau-server-storage-over-time-with-postgresql]]
- [[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]
- [[2026-08-04-sql-pattern-series-20-the-filtered-aggregate-pattern]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-11-17-get-sec-insider-trades-form-4-for-a-stock-as-json]]
- [[2026-10-26-i-built-a-bitcoin-grid-bot-and-i-am-paper-trading-it-in-public-before-i-sell-it]]
