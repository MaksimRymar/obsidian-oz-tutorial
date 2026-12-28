---
title: 'Approval Classes for Service Desk Agents: From Read-Only to Policy Exception'
date: '2026-12-28'
source: https://dev.to/startupcafe/approval-classes-for-service-desk-agents-from-read-only-to-policy-exception-9pg
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-12-28-do-your-own-pages-disagree-with-each-other-a-25-line-check]]'
- '[[2026-12-26-where-do-your-tickets-wait-find-service-desk-bottlenecks-with-python-and-sqlite]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
status: unread
---

> **TL;DR:** Nina asks your service desk agent to add her to a group. The group is design-files , the job takes two seconds, and nobody minds. An hour later, Sam sends the same message, but his group is payroll-admins . If your rule…

## What’s new and why it matters
Nina asks your service desk agent to add her to a group. The group is design-files , the job takes two seconds, and nobody minds. An hour later, Sam sends the same message, but his group is payroll-admins . If your rule says the agent may add people to groups, Sam can now open everyone's pay. Agentic ITSM runs into this early, because most permission lists stop at the name of the tool. The agent used the same tool both times. What changed was the thing Sam wanted to reach. So let's sort the requests themselves. You'll get five approval classes, a short piece of Python that picks one for each r…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/startupcafe/approval-classes-for-service-desk-agents-from-read-only-to-policy-exception-9pg

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-12-28-do-your-own-pages-disagree-with-each-other-a-25-line-check]]
- [[2026-12-26-where-do-your-tickets-wait-find-service-desk-bottlenecks-with-python-and-sqlite]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
