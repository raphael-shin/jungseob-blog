---
layout: post
title: "슬롭을 피하려고 요즘 즐겨 쓰는 프롬프트"
date: "2026-12-27 08:36:34 +0900"
created: "2026-12-27T08:36:34+09:00"
source: "https://x.com/trq212/status/2136923689232855137"
source_title: "a prompt I've been liking to avoid slop"
author: jungseob
source_author: "Thariq Shihipar (@trq212)"
source_published: "2026-12-26"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "Thariq가 슬롭을 피하려고 요즘 즐겨 쓴다는 프롬프트 하나와 그 출력 예시를 올린 X 게시물이다. 구현을 맡기면서 프롬프트에 없던 취향과 디자인 결정을 계속 적어 두게 하고, 끝날 때 결정마다 검토한 다른 선택지와 함께 내놓게 한다. 답글의 예시는 결정 여섯 개를 고른 것, 검토한 것, 이유로 나눈 표다."
tags:
  - knowledge
  - blog
  - AI
  - x
  - 프롬프트
  - 코딩에이전트
---

## TL;DR

- Thariq는 슬롭을 피하려고 요즘 즐겨 쓰는 프롬프트 하나를 공유했다. 구현을 맡기면서 프롬프트에 없던 취향과 디자인 결정을 모델이 계속 적어 두게 하는 한 문단짜리 지시다.
- 모델은 작업이 끝날 때 그 목록을 내놓고 결정마다 함께 검토한 다른 선택지를 붙인다. 그러면 사람이 정해 주지 않아 모델이 알아서 고른 대목이 한눈에 드러난다.
- 답글에 실린 출력 예시는 결정 여섯 개를 담은 표다. 표는 고른 것과 검토한 다른 선택지와 이유를 한 줄씩 나란히 보여 준다.

## 프롬프트

Thariq는 X 프로필에 지금은 OpenAI에 있고 그전에는 Anthropic에서 Claude Code를 맡았다고 적어 둔 사람이다. 그는 슬롭을 피하려고 요즘 즐겨 쓰는 프롬프트가 있다며 게시물 하나에 그 전문을 올렸다. 슬롭은 AI가 깊이 따져 보지 않고 채워 넣은 밋밋한 결과물을 가리키는 말이다.

```text
while implementing this, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.
```

지시는 두 가지다. 첫째로 모델은 구현하는 동안 프롬프트에 없던 취향과 디자인 결정을 마주칠 때마다 목록에 계속 적어 둔다. 둘째로 모델은 작업이 끝날 때 그 목록을 내놓고 결정마다 함께 검토한 다른 선택지를 붙인다. 프롬프트는 일을 어떻게 하라고 정하지 않는다. 사람이 말하지 않은 대목에서 모델이 무엇을 골랐는지 보고하게 할 뿐이다.

## 출력 예시

Thariq는 바로 아래 답글에 출력 예시라는 한마디와 함께 화면 한 장을 붙였다. 제목이 Design decision log인 표이고 열은 셋이다. 첫 열은 내린 결정, 둘째 열은 검토한 다른 선택지, 셋째 열은 이유다.

![Design decision log라는 제목 아래 Decision, Other options considered, Why 세 열로 결정 여섯 개를 정리한 표가 담긴 화면](/assets/img/thariq-a-prompt-to-avoid-slop/fig-01.jpg)

표에는 결정 여섯 개가 있다. 첫째 결정은 세 줄짜리 인라인 미리보기다. 모델은 마우스를 올리면 뜨는 미리보기와 축소판 편집기와 사이드 패널도 검토했고 입력창을 비좁게 하지 않으면서 바로 쓸모가 있다는 이유로 이것을 골랐다. 둘째 결정은 움직이지 않는 주황색 캐럿이다. 깜빡이는 캐럿과 문단 강조가 다른 선택지였고 모델은 정확하면서 눈에 조용하다는 이유를 댔다. 셋째로 모델은 발췌문의 글꼴 모양을 원고에 맞췄다. 표준 채팅 글꼴을 쓰는 방안도 있었지만 원고에 맞춰야 발췌문이 문서의 일부처럼 느껴진다.

넷째로 빈 줄은 가까운 본문으로 감싼다. 미리보기를 비워 두는 방안과 문서 제목만 보여 주는 방안을 제쳤고 비어 있는 삽입 지점에 의미 있는 맥락을 주려는 선택이다. 다섯째로 채팅마다 기준 위치를 따로 고정한다. 굳힌 스냅샷과 최신 커서를 따라가는 방식이 다른 선택지였다. 이유는 문서를 고친 뒤에도 사용자가 여기라고 가리킨 뜻이 보존된다는 점이다. 여섯째로 발췌문을 누르면 그 위치로 이동한다. 누를 수 없는 발췌문과 따로 둔 이동 단추를 검토했고 익혀야 할 조작이 하나 줄어든다는 이유로 이 방식을 택했다.
