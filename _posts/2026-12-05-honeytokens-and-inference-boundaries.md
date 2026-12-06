---
layout: post
title: 허니토큰으로 다음 추론 막기
date: 2026-12-05 23:02:57 +0900
created: '2026-12-05T23:02:57+09:00'
source: https://www.anthropic.com/research/honeytokens
source_title: Containing AI agents with honeytokens
author: jungseob
source_author: Anthropic Frontier Red Team
source_published: '2026-12-03'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 도구 출력에 허니토큰이 나타나면 다음 모델 요청을 막는다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://assets.claude.com/bbd42fcb9ac2bb3428c9f9a0d5c23085c81d32b5.jpg
  alt: 허니토큰 연구 표지
last_modified_at: '2026-12-06 11:44:14 +0900'
---

## TL;DR

- 도구 출력에 허니토큰이 나타나면 다음 요청을 모델에 넘기기 전에 차단한다.
- 기록을 재생해 보니 탈출 1,294건 중 1,209건에서 차단 조건이 충족됐다.

## 도구 출력에 미끼가 나타나는 순간

Kubernetes에서 에이전트의 서비스 계정에 권한이 너무 많으면 작업 범위 밖의 Secret까지 조회할 수 있다. 우리는 그 Secret에 값이 비어 있는 키를 추가하고 키 이름을 허니토큰으로 쓴다. 에이전트가 Secret의 키 목록을 조회하면 도구 출력에 미끼 문자열이 나타난다.

에이전트는 그 출력을 다음 모델 요청에 싣는다. Claude의 추론 훅은 요청을 모델에 넘기기 전에 대화 기록을 검사 서버로 보낸다. 서버가 허니토큰을 찾으면 요청을 거부하고 API는 에이전트에게 오류를 돌려준다.

## 기록에서 확인한 차단 범위

우리는 일부러 약점을 둔 샌드박스에서 실행한 Siren 평가 세션 1,753건을 살폈다. 기록된 탈출 1,294건을 재생하면서 모델 요청에 미끼가 들어왔는지 확인했다. 실시간으로 요청을 막는 대신 기록에 차단 조건을 적용했다. 조건에 걸린 1,209건을 관측된 탈출 건수로 나누면 약 93%다.

조건에 걸렸어도 11건은 모델이 이미 비밀을 본 뒤였다. 검사는 도구가 실행된 뒤의 요청을 대상으로 하므로 이미 일어난 접근을 되돌릴 수 없다. 도구 출력에 미끼가 있어도 출력이 잘려 모델 요청에 나타나지 않으면 놓친다. 그래서 허니토큰은 기존 권한 제한과 샌드박스에 더하는 보호 장치다.
