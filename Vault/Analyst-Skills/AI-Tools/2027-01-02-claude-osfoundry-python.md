---
title: Claude가 변경 표시 없이 고친 계약서 문구, osFoundry와 Python으로 찾는 법
date: '2027-01-02'
source: https://dev.to/bbt-ko/claudega-byeongyeong-pyosi-eobsi-gocin-gyeyagseo-mungu-osfoundrywa-pythoneuro-cajneun-beob-f2m
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-07-29-python-part-2]]'
- '[[2026-08-29-leetcode-first-30-hard-problems-with-solutions]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-29-keywords-and-data-types-in-python]]'
- '[[2026-07-28-why-schema-drift-goes-undetected]]'
status: unread
---

> **TL;DR:** 변경 내용 추적은 "바뀐 곳 목록"이 아니라 "기록된 곳 목록"이다. 사람이 워드로 고칠 때는 둘이 거의 같다. 에이전트가 .docx를 고치면 어긋날 수 있다. 아래는 가상의 미용실 인테리어 제안서를 osFoundry 의 Word Editor로 연 화면이다. 2번과 4번 조항에는 변경 표시가 있다. 3번에는 없다. 그런데 3번도 바뀌었다. 예시 문서. 3번의 ", up to the statu…

## What’s new and why it matters
변경 내용 추적은 "바뀐 곳 목록"이 아니라 "기록된 곳 목록"이다. 사람이 워드로 고칠 때는 둘이 거의 같다. 에이전트가 .docx를 고치면 어긋날 수 있다. 아래는 가상의 미용실 인테리어 제안서를 osFoundry 의 Word Editor로 연 화면이다. 2번과 4번 조항에는 변경 표시가 있다. 3번에는 없다. 그런데 3번도 바뀌었다. 예시 문서. 3번의 ", up to the statutory maximum"은 이 글을 위해 일부러 넣은 것이다. 표시는 누가 붙이나 .docx는 XML을 묶은 zip이다. 추가된 글자는 <w:ins> 로, 지워진 글자는 <w:del> 로 감싼다. 이 태그가 없으면 원래 있던 문장과 구분할 방법이 없다. <w:ins w:id = "104" w:author = "Claude" w:date = "2026-12-21T09:30:00Z" > <w:r><w:t> 30% </w:t></w:r> </w:ins> <w:r><w:t> , up to the statutory maximum </w:t></w:r> 워드에서 변경 내용 추적을 켜 두면 태그는 워드가 붙인다. Claude Code가 Anthropic의 docx 스킬 로 고칠 때는…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt-ko/claudega-byeongyeong-pyosi-eobsi-gocin-gyeyagseo-mungu-osfoundrywa-pythoneuro-cajneun-beob-f2m

## Related notes
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-07-29-python-part-2]]
- [[2026-08-29-leetcode-first-30-hard-problems-with-solutions]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-29-keywords-and-data-types-in-python]]
- [[2026-07-28-why-schema-drift-goes-undetected]]
