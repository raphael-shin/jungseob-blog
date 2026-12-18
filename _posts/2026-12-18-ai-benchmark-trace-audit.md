---
layout: post
title: AI 벤치마크에서 테스트 52개를 통과하고도 0점을 받은 이유
date: "2026-12-18 23:05:25 +0900"
created: "2026-12-18T23:05:25+09:00"
source: https://hamel.dev/blog/posts/benchmarks/
source_title: Lies, Damned Lies, and AI Benchmarks
author: jungseob
source_author: Hamel Husain and Antaripa Saha
source_published: '2026-12-17'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: DeepSWE의 한 실행에서 채점기가 에이전트의 테스트 파일을 덮어썼다. 기능 테스트를 통과했지만 최종 점수는 0점이었다.
tags: [knowledge, blog, web, software-engineering]
image:
  path: https://hamel.dev/blog/posts/benchmarks/images/cover-v2.png
  alt: 동일한 모델을 서로 다른 순서에 놓은 두 순위 그래프
---

## TL;DR

- DeepSWE의 한 실행은 숨은 기능 테스트 52개를 통과했지만 0점을 받았다. 채점기가 테스트 파일 하나를 덮어쓰면서 다른 파일이 참조하던 함수가 사라졌다.
- 모델을 고르기 전에 과제 지시문과 실행 기록, 채점 결과를 함께 읽는다. 실제 업무와 가까운 평가도 따로 만든다.

## 기능은 통과했는데 어디서 실패했나

DeepSWE의 한 과제는 Go 라이브러리에 XML 변경 사항을 비교하고 적용하는 기능을 추가하는 일이었다. 지시문에는 구현할 함수의 이름과 인터페이스가 상세히 적혀 있었다. 에이전트는 기능을 구현하고 자체 테스트를 세 파일에 나눠 썼다. 그중 한 파일에는 다른 두 파일도 불러 쓰는 보조 함수가 있었다.

채점기는 숨은 테스트를 넣으면서 보조 함수가 든 파일을 교체했다. 나머지 파일은 그대로 남았다. 요청한 기능을 검증하는 숨은 테스트 52개는 모두 통과했지만 기존 테스트 모음은 사라진 함수를 찾지 못해 컴파일에 실패했다. 이 실행에 매긴 점수는 0이었다.

## 점수가 가리키는 실패를 확인한다

실행 기록에서 모델이 받은 지시와 실제로 만든 파일을 먼저 본다. 이어서 채점기가 어떤 파일을 바꾸고 어느 단계에서 실패를 기록했는지 확인한다. 두 모델의 점수가 가까울수록 기능을 구현하지 못한 경우와 채점 과정에서 실패한 경우가 섞여 있는지 살펴야 한다.

공개 벤치마크의 과제가 실제 업무의 지시 방식과 비슷한지도 살핀다. 인터페이스를 미리 정한 과제와 설계부터 맡긴 과제는 요구하는 판단이 다르다. 여러 사례를 읽으면 점수를 참고할 수 있는 범위를 판단하기 쉬워진다. 모델을 도입할 때는 팀이 직접 겪는 과제를 준비하고 그 과제에서 기대하는 결과로 평가한다.
