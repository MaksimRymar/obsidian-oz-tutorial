---
title: Four form submissions, four CRM rows, one missing lead. Can you spot the SQL
  bug?
date: '2027-01-02'
source: https://dev.to/pdfops/four-form-submissions-four-crm-rows-one-missing-lead-can-you-spot-the-sql-bug-gkf
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-12-17-how-a-valid-sql-join-turned-90-into-210]]'
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
status: unread
---

> **TL;DR:** Suppose a client spends $125 . Their form records four submissions. Their CRM export has four rows. You put $31.25 per lead in Friday’s PDF. The client opens the CRM and finds three. Here are the IDs for account A in a d…

## What’s new and why it matters
Suppose a client spends $125 . Their form records four submissions. Their CRM export has four rows. You put $31.25 per lead in Friday’s PDF. The client opens the CRM and finds three. Here are the IDs for account A in a deliberately small test case. Form submission CRM log entry 1 1 committed 2 2 committed 3 3 accepted 4 3 committed The columns are independent lists. The last row on the right belongs to submission 3 . It’s the second message about the same write. There's also a committed submission 4 in another client’s account. I made this example after reading a Zapier Community question abou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pdfops/four-form-submissions-four-crm-rows-one-missing-lead-can-you-spot-the-sql-bug-gkf

## Related notes
- [[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-12-17-how-a-valid-sql-join-turned-90-into-210]]
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
