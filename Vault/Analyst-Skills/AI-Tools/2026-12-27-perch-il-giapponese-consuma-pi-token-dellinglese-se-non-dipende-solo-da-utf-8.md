---
title: Perché il giapponese consuma più token dell'inglese, se non dipende solo da
  UTF-8?
date: '2026-12-27'
source: https://dev.to/bestaitools-it/perche-il-giapponese-consuma-piu-token-dellinglese-se-non-dipende-solo-da-utf-8-5d28
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-24-perch-un-secondo-server-di-sviluppo-parte-sulla-porta-3000-senza-errore-eaddrinuse]]'
- '[[2026-06-02-claude-api-from-scratch-your-first-working-call-in-30-minutes-2026]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
status: unread
---

> **TL;DR:** La risposta classica è che ogni carattere giapponese occupa tre byte in UTF-8. È vero, e nel test qui sotto questo spiega un rapporto di 1,33 tra giapponese e inglese. Le stesse sei frasi, però, sono passate da 3,07 a 0,…

## What’s new and why it matters
La risposta classica è che ogni carattere giapponese occupa tre byte in UTF-8. È vero, e nel test qui sotto questo spiega un rapporto di 1,33 tra giapponese e inglese. Le stesse sei frasi, però, sono passate da 3,07 a 0,48 cambiando una cosa sola: la quota di giapponese nel testo con cui è stato addestrato il tokenizer. Quanto costano i byte da soli UTF-8 usa tre byte per tutto ciò che va da U+0800 a U+FFFF, compresi i kana e i kanji di uso quotidiano. Le lettere inglesi ne occupano uno. Il giapponese dovrebbe quindi costare il triplo. Non è così, perché il giapponese dice la stessa cosa con m…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bestaitools-it/perche-il-giapponese-consuma-piu-token-dellinglese-se-non-dipende-solo-da-utf-8-5d28

## Related notes
- [[2026-12-24-perch-un-secondo-server-di-sviluppo-parte-sulla-porta-3000-senza-errore-eaddrinuse]]
- [[2026-06-02-claude-api-from-scratch-your-first-working-call-in-30-minutes-2026]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
