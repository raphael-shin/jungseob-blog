---
layout: post
title: Glass가 CI를 6분에서 1분 50초로 줄인 과정
date: "2026-12-16 23:01:11 +0900"
created: "2026-12-16T23:01:11+09:00"
source: https://glass.ramp.com/news/how-we-made-our-ci-3x-faster
source_title: How we made our CI 3x faster
author: jungseob
source_author: Pontus Abrahamsson
source_published: '2026-12-07'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: Glass는 느린 테스트와 직렬 실행을 찾아 고치고 병합 전 전체 검사를 유지했다.
tags: [knowledge, blog, web, software-engineering]
image:
  path: https://glass.ramp.com/news/og/how-we-made-our-ci-3x-faster.jpg?v=f1235bf1
  alt: Glass의 CI 개선 사례 표지
---

## TL;DR

- Glass의 전체 CI 빌드는 6분에서 1분 50초로 줄었다.
- PR에서는 변경 관련 테스트를 먼저 돌린다. 병합 대기열에서는 합쳐진 코드로 전체 테스트를 실행한다.

## 실행 시간이 긴 작업부터 나눴다

한 달간의 CI 기록을 보니 백엔드 테스트 작업 하나에 5분 넘게 걸렸다. 프런트엔드에서는 파일 하나가 121초를 썼다. 장비를 늘려도 이 파일은 더 빨리 끝나지 않는다. 백엔드 테스트를 여러 장비로 나누고 긴 파일은 기능별로 쪼갰다. 독립적인 작업도 병렬로 돌리자 빌드가 약 3분으로 줄었다.

17코어 장비 한 대에서 프런트엔드 테스트 약 4,600개를 돌렸다. Vitest에서 Bun 시험판으로 바꾸자 4분 48초가 3분 17초로 줄었다. 남은 시간의 절반가량은 jsdom이 CSS를 계산하는 데 쓰였다. 요소와 조상에 필요한 속성이 없어 매칭할 수 없는 규칙을 건너뛰도록 고치자 같은 테스트가 2분 37초에 끝났다.

## PR에서는 빠르게, 병합 직전에는 전체 검사

테스트 파일 수가 같아도 장비마다 걸리는 시간은 다르다. 파일별 실행 기록을 바탕으로 오래 걸리는 파일부터 가장 가벼운 묶음에 배정했다. 장비들은 같은 버전의 기록을 읽는다. 그래야 장비마다 배정이 달라져 파일을 빼먹거나 두 번 돌리는 일을 막을 수 있다.

PR에서는 테스트의 import 경로를 따라 변경된 파일에 닿는 테스트를 고른다. 설정이나 잠금 파일이 바뀌면 전체를 실행한다. import 경로만으로는 영향을 파악하기 어렵기 때문이다. 병합 대기열에서도 전체를 돌린다. 각 변경은 실제 CI 기록의 전후 시간을 재서 효과를 판단한다.
