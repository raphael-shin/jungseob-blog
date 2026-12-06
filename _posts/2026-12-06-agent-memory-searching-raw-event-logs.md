---
layout: post
title: 원본 로그를 검색하는 에이전트
date: 2026-12-06 23:03:37 +0900
created: '2026-12-06T23:03:37+09:00'
source: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
source_title: The bitter lesson for agent memory
author: jungseob
source_author: Arjun Kumar
source_published: '2026-12-02'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 원본 로그를 검색해 사전 요약에서 빠진 단서를 찾는다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory/opengraph-image
  alt: 강처럼 굽은 선
---

## TL;DR

- 원본 로그에서 새 질문에 필요한 단서를 찾는다.
- SQL 평가에서 위키의 효과는 모델마다 달랐다.

## 바뀐 가격 열을 어디서 찾을까

과제는 재고 데이터베이스에서 전자제품 가격의 평균 절대편차를 구하는 일이었다. 스키마 변경으로 가격 후보 열이 세 개였다. Sonnet 5.5가 참고한 위키에는 변경 뒤 어떤 열을 써야 하는지 없었다. 네 번 조회했지만 결국 열을 추측해 오답을 냈다.

Opus 5.5는 원본 이벤트 로그에서 전자제품 가격을 검색했다. 검색 결과에서 새 테이블 `items_g2`와 가격 열 `prc_v2`를 찾고 주변 기록에서 변경 내역을 확인했다. 새 가격 열로 데이터베이스를 한 번 조회해 정답을 냈다. 질문에 맞춰 검색하면 사전 요약에서 빠진 단서도 되찾는다.

## 위키가 도움이 되는 조건

우리는 중간에 스키마를 변경하는 SQL 과제 40개를 비교에 사용했다. Opus 5.5의 평균 보상은 과거 기록 없이 0.422였고 로그 검색을 붙이면 0.768이었다. 로그에 위키까지 더했을 때 Sonnet 5.5는 개선됐지만 Opus 5.5는 추가로 개선되지 않았다. 이 결과는 중간 추론 강도로 실행한 해당 SQL 과제의 관측치다.

로그를 매번 검색하면 응답이 늦어질 수 있다. 자주 쓰는 답은 캐시에 두고 요약은 원본 기록을 가리키는 색인으로 쓴다. 새 질문에는 원본 로그의 세부 기록을 다시 읽는다. 이 계층 구조의 성능은 향후 검증 과제다.
