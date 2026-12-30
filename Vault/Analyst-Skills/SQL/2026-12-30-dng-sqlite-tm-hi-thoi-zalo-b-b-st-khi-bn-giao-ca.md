---
title: Dùng SQLite tìm hội thoại Zalo bị bỏ sót khi bàn giao ca
date: '2026-12-30'
source: https://dev.to/zalodesk/dung-sqlite-tim-hoi-thoai-zalo-bi-bo-sot-khi-ban-giao-ca-14hl
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-05-09-master-window-function-trong-sql-b-kp-ti-u-phn-tch-d-liu]]'
- '[[2026-10-09-cheap-models-first-building-an-llm-cascade-router-that-cuts-your-ai-bill-without-hurting-quality]]'
- '[[2026-12-24-t-ng-xoay-proxy-dn-c-vit-nam-trong-python-nodejs-trnh-http-429-li-407-v-r-r-dns]]'
- '[[2026-12-30-kien-truc-chatbot-rag-phan-tich-bao-cao-tai-chinh-chong-ao-giac-voi-python]]'
- '[[2026-10-28-your-tests-pass-but-do-they-actually-test-anything-a-practical-guide-to-mutation-testing-with-mutmut-and-strykerjs]]'
- '[[2026-05-09-hiu-chun-acid-transaction-ng-database-ca-bn-toang-v-li-c-bn]]'
status: unread
---

> **TL;DR:** Ca sáng có 3 hội thoại đang mở. Ca chiều nhận đúng 3 dòng. Vậy mà khách C vẫn chờ báo giá đến tối. Lý do là cả Lan và Minh đều nhận khách B, còn C chưa có ai nhận. Để phát hiện lỗi này trước khi chốt ca, hãy đếm số người…

## What’s new and why it matters
Ca sáng có 3 hội thoại đang mở. Ca chiều nhận đúng 3 dòng. Vậy mà khách C vẫn chờ báo giá đến tối. Lý do là cả Lan và Minh đều nhận khách B, còn C chưa có ai nhận. Để phát hiện lỗi này trước khi chốt ca, hãy đếm số người nhận trên từng hội thoại . Dưới đây là ví dụ với dữ liệu giả lập. Mỗi dòng trong danh sách nhận việc ghi lại một lần xác nhận. Chạy thử trong SQLite WITH pending ( account_id , chat_id ) AS ( VALUES ( 1 , 'A' ) , ( 1 , 'B' ) , ( 1 , 'C' ) ) , accepted ( account_id , chat_id , staff_id ) AS ( VALUES ( 1 , 'A' , 'Lan' ) , ( 1 , 'B' , 'Lan' ) , ( 1 , 'B' , 'Minh' ) ) SELECT p . a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/zalodesk/dung-sqlite-tim-hoi-thoai-zalo-bi-bo-sot-khi-ban-giao-ca-14hl

## Related notes
- [[2026-05-09-master-window-function-trong-sql-b-kp-ti-u-phn-tch-d-liu]]
- [[2026-10-09-cheap-models-first-building-an-llm-cascade-router-that-cuts-your-ai-bill-without-hurting-quality]]
- [[2026-12-24-t-ng-xoay-proxy-dn-c-vit-nam-trong-python-nodejs-trnh-http-429-li-407-v-r-r-dns]]
- [[2026-12-30-kien-truc-chatbot-rag-phan-tich-bao-cao-tai-chinh-chong-ao-giac-voi-python]]
- [[2026-10-28-your-tests-pass-but-do-they-actually-test-anything-a-practical-guide-to-mutation-testing-with-mutmut-and-strykerjs]]
- [[2026-05-09-hiu-chun-acid-transaction-ng-database-ca-bn-toang-v-li-c-bn]]
