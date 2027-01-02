---
title: 'PostgreSQL 19: REPACK CONCURRENTLY, lz4 เป็นค่าเริ่มต้น และ planner ที่เขียน
  query ให้ใหม่เอง'
date: '2027-01-02'
source: https://dev.to/sarantoon/postgresql-19-repack-concurrently-lz4-epnkhaaerimtn-aela-planner-thiiekhiiyn-query-aihaihmeng-3o6k
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
related:
- '[[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]'
- '[[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]'
- '[[2026-04-15-example-of-e-commice-sql-in-that-specilises-in-the-food-industry]]'
- '[[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]'
- '[[2026-03-26-simple-mysql-example-for-e-commice]]'
- '[[2026-12-14-postgres-migration-locks-create-index-concurrently-not-valid-and-locktimeout]]'
status: unread
---

> **TL;DR:** PostgreSQL 19 ออกอย่างเป็นทางการวันที่ 19 พ.ย. 2026 [1][6] บทความนี้สรุปจาก release notes ของโครงการ แล้วเทียบกับโพสต์สรุปภาษาไทยของ Somkiat Puisungnoen วันที่ 30 ธ.ค. 2026 [2] REPACK กลายเป็นคำสั่งในตัว ก่อนหน้านี้การเอ…

## What’s new and why it matters
PostgreSQL 19 ออกอย่างเป็นทางการวันที่ 19 พ.ย. 2026 [1][6] บทความนี้สรุปจาก release notes ของโครงการ แล้วเทียบกับโพสต์สรุปภาษาไทยของ Somkiat Puisungnoen วันที่ 30 ธ.ค. 2026 [2] REPACK กลายเป็นคำสั่งในตัว ก่อนหน้านี้การเอา dead tuple ออกจากตารางต้องใช้ VACUUM FULL ซึ่งล็อกตารางทั้งตาราง ทางเลือกเดิมคือ extension ชื่อ pg_repack [2] PostgreSQL 19 เพิ่มคำสั่ง REPACK เข้ามาในตัว [1][3] ตามเอกสาร REPACK เขียนเนื้อหาทั้งตารางลงไฟล์ใหม่ที่มีพื้นที่ส่วนเกินเหลือน้อยที่สุด (เหลือตาม fillfactor) แล้วคืนพื้นที่ให้ระบบปฏิบัติการ ซึ่งต่างจาก VACUUM ที่ไม่ได้คืนพื้นที่ให้ OS [3] รูปประโยคมีสองแบบคือ REPACK […

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/sarantoon/postgresql-19-repack-concurrently-lz4-epnkhaaerimtn-aela-planner-thiiekhiiyn-query-aihaihmeng-3o6k

## Related notes
- [[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]
- [[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]
- [[2026-04-15-example-of-e-commice-sql-in-that-specilises-in-the-food-industry]]
- [[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]
- [[2026-03-26-simple-mysql-example-for-e-commice]]
- [[2026-12-14-postgres-migration-locks-create-index-concurrently-not-valid-and-locktimeout]]
