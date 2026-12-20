---
title: 100,000 Unique IDs, Zero Duplicates, and Every Single ID Was Wrong
date: '2026-12-20'
source: https://dev.to/snapkitlab/100000-unique-ids-zero-duplicates-and-every-single-id-was-wrong-4fp5
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]'
- '[[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
status: unread
---

> **TL;DR:** Run this in Node.js or any browser console: const n = Number ( '1869745231982731265' ) ; console . log ( n . toString ( ) ) ; // 1869745231982731300 console . log ( n . toFixed ( 0 ) ) ; // 1869745231982731264 console .…

## What’s new and why it matters
Run this in Node.js or any browser console: const n = Number ( '1869745231982731265' ) ; console . log ( n . toString ( ) ) ; // 1869745231982731300 console . log ( n . toFixed ( 0 ) ) ; // 1869745231982731264 console . log ( BigInt ( n ) ) ; // 1869745231982731264n Two subtle things just happened at once: 1869745231982731265 was silently rounded to 1869745231982731264 in IEEE-754 double precision ( BigInt(n) ). console.log(n) printed 1869745231982731300 (JavaScript's shortest round-trip decimal representation), which does not even match the exact integer stored in memory. Most developers alre…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/snapkitlab/100000-unique-ids-zero-duplicates-and-every-single-id-was-wrong-4fp5

## Related notes
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]
- [[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
