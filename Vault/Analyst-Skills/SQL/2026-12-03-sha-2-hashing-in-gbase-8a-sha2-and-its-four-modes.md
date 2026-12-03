---
title: 'SHA-2 Hashing in GBase 8a: sha2() and Its Four Modes'
date: '2026-12-03'
source: https://dev.to/michaelfv/sha-2-hashing-in-gbase-8a-sha2-and-its-four-modes-1jge
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-26-getting-cluster-lock-and-failover-information-via-sql-in-gbase-8a]]'
- '[[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]'
- '[[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]'
- '[[2026-11-29-using-lastvalue-in-gbase-8a-reading-the-last-value-of-a-window]]'
- '[[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** Recent versions of the China-domestically developed GBase 8a MPP database from GBASE added the SHA2 family of hash functions. This post covers sha2 and its four modes — SHA-224 , SHA-256 , SHA-384 and SHA-512 — with the…

## What’s new and why it matters
Recent versions of the China-domestically developed GBase 8a MPP database from GBASE added the SHA2 family of hash functions. This post covers sha2 and its four modes — SHA-224 , SHA-256 , SHA-384 and SHA-512 — with the actual output from version 9.5.3.28.4_patch.1bcc63ff . Tested version gbase> select version(); +---------------------------+ | version() | +---------------------------+ | 9.5.3.28.4_patch.1bcc63ff | +---------------------------+ 1 row in set (Elapsed: 00:00:00.00) Syntax sha2(str String,mode int) return String str : the input string. It can contain Chinese characters, letters,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/sha-2-hashing-in-gbase-8a-sha2-and-its-four-modes-1jge

## Related notes
- [[2026-11-26-getting-cluster-lock-and-failover-information-via-sql-in-gbase-8a]]
- [[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]
- [[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]
- [[2026-11-29-using-lastvalue-in-gbase-8a-reading-the-last-value-of-a-window]]
- [[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
