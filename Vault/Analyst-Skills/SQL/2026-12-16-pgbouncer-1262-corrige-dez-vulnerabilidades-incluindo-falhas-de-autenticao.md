---
title: PgBouncer 1.26.2 corrige dez vulnerabilidades, incluindo falhas de autenticação
date: '2026-12-16'
source: https://dev.to/guiadeti/pgbouncer-1262-corrige-dez-vulnerabilidades-incluindo-falhas-de-autenticacao-5gid
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]'
- '[[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]'
- '[[2026-12-09-fortinet-falhas-em-fortianalyzer-e-fortimanager-podem-permitir-execuo-remota]]'
- '[[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]'
- '[[2026-11-24-whmcs-corrige-trs-falhas-incluindo-injeo-de-sql-e-execuo-remota-de-cdigo]]'
- '[[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]'
status: unread
---

> **TL;DR:** Dez falhas corrigidas O projeto PgBouncer lançou a versão 1.26.2 em 15 de dezembro de 2026 para corrigir dez vulnerabilidades identificadas de CVE-2026-145678 a CVE-2026-145687. Algumas permitem desvios de autenticação e…

## What’s new and why it matters
Dez falhas corrigidas O projeto PgBouncer lançou a versão 1.26.2 em 15 de dezembro de 2026 para corrigir dez vulnerabilidades identificadas de CVE-2026-145678 a CVE-2026-145687. Algumas permitem desvios de autenticação em configurações comuns; outra pode permitir que um usuário válido execute SQL na conexão de servidor de outro usuário. O risco de SQL entre usuários depende do modo de pool transacional ou por instrução e de condições específicas na comunicação com a conexão de servidor. O modo de sessão não é afetado por essa falha. A atualização também corrige problemas de segurança de memóri…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guiadeti/pgbouncer-1262-corrige-dez-vulnerabilidades-incluindo-falhas-de-autenticacao-5gid

## Related notes
- [[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]
- [[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]
- [[2026-12-09-fortinet-falhas-em-fortianalyzer-e-fortimanager-podem-permitir-execuo-remota]]
- [[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]
- [[2026-11-24-whmcs-corrige-trs-falhas-incluindo-injeo-de-sql-e-execuo-remota-de-cdigo]]
- [[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]
