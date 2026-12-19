---
title: Falha no mysqlnd pode permitir injeção SQL em conexões gb18030
date: '2026-12-18'
source: https://dev.to/guiadeti/falha-no-mysqlnd-pode-permitir-injecao-sql-em-conexoes-gb18030-18il
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-16-pgbouncer-1262-corrige-dez-vulnerabilidades-incluindo-falhas-de-autenticao]]'
- '[[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]'
- '[[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]'
- '[[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]'
- '[[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]'
- '[[2026-07-13-sql-data-constraints]]'
status: unread
---

> **TL;DR:** Como a falha no mysqlnd pode abrir caminho para SQL injection A CVE-2026-151070 afeta a rotina de escape do mysqlnd, driver usado pelo PHP em conexões MySQL. Quando a conexão usa o conjunto de caracteres gb18030, alguns…

## What’s new and why it matters
Como a falha no mysqlnd pode abrir caminho para SQL injection A CVE-2026-151070 afeta a rotina de escape do mysqlnd, driver usado pelo PHP em conexões MySQL. Quando a conexão usa o conjunto de caracteres gb18030, alguns bytes iniciais não são escapados corretamente. O servidor pode combinar um desses bytes com a barra invertida inserida pelo PHP, fazendo com que uma aspa encerre a cadeia de texto e abra caminho para injeção SQL. O problema atinge APIs que montam a instrução SQL no cliente: PDO_MySQL com consultas preparadas emuladas, que é o padrão; PDO::quote(); mysqli_real_escape_string(), m…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guiadeti/falha-no-mysqlnd-pode-permitir-injecao-sql-em-conexoes-gb18030-18il

## Related notes
- [[2026-12-16-pgbouncer-1262-corrige-dez-vulnerabilidades-incluindo-falhas-de-autenticao]]
- [[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]
- [[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]
- [[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]
- [[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]
- [[2026-07-13-sql-data-constraints]]
