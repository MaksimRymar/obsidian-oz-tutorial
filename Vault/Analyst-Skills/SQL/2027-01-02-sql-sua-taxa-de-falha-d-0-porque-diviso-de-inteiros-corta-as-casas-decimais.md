---
title: 'SQL: sua taxa de falha dá 0 porque divisão de inteiros corta as casas decimais'
date: '2027-01-02'
source: https://dev.to/guih/sql-sua-taxa-de-falha-da-0-porque-divisao-de-inteiros-corta-as-casas-decimais-4bgn
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-30-seu-left-join-virou-inner-join-sem-avisar-a-armadilha-do-where]]'
- '[[2026-12-27-between-com-datas-no-sql-perde-o-ltimo-dia-sem-avisar]]'
- '[[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]'
- '[[2026-07-22-sql-views]]'
- '[[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]'
- '[[2026-07-12-data-manipulation-language-dml]]'
status: unread
---

> **TL;DR:** TL;DR Em muitos bancos, inteiro / inteiro dá inteiro, então SUM(...) / COUNT(*) joga fora tudo depois da vírgula sem avisar. 2 falhas em 7 pedidos dão taxa 0 , e com * 100 dão 28 em vez de 28,57. Transforme um dos lados…

## What’s new and why it matters
TL;DR Em muitos bancos, inteiro / inteiro dá inteiro, então SUM(...) / COUNT(*) joga fora tudo depois da vírgula sem avisar. 2 falhas em 7 pedidos dão taxa 0 , e com * 100 dão 28 em vez de 28,57. Transforme um dos lados em decimal antes de dividir: 100.0 * ... ou CAST(... AS REAL) . Multiplicar por 1.0 depois da divisão é tarde demais. O sintoma Uma consulta de taxa de falha numa tabela de pedidos: CREATE TABLE orders ( id INTEGER PRIMARY KEY , status TEXT NOT NULL ) ; INSERT INTO orders ( status ) VALUES ( 'done' ) , ( 'done' ) , ( 'done' ) , ( 'failed' ) , ( 'done' ) , ( 'failed' ) , ( 'done…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guih/sql-sua-taxa-de-falha-da-0-porque-divisao-de-inteiros-corta-as-casas-decimais-4bgn

## Related notes
- [[2026-12-30-seu-left-join-virou-inner-join-sem-avisar-a-armadilha-do-where]]
- [[2026-12-27-between-com-datas-no-sql-perde-o-ltimo-dia-sem-avisar]]
- [[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]
- [[2026-07-22-sql-views]]
- [[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]
- [[2026-07-12-data-manipulation-language-dml]]
