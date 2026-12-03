---
layout: post
title: 추론 모델의 수요와 성능
date: 2026-12-03 23:02:34 +0900
created: '2026-12-03T23:02:34+09:00'
source: https://openai.com/index/the-demand-for-frontier-intelligence/
source_title: The demand for frontier intelligence
author: jungseob
source_author: Elliott Mokski, Suproteem Sarkar
source_published: '2026-12-02'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 성능과 수요는 연관된다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://images.ctfassets.net/kftzwdyauwt9/6OmckQSE6VeSswlbPSOkbg/755013556a6364910570cbdf1f3ea5fd/the-demand-for-frontier-intelligence-cover.png?w=1600&h=900&fit=fill
  alt: 연구 표지
---

## TL;DR

- 활성 사용자당 추론 모델 요청이 3.5배로 늘었다.
- 벤치마크 개선과 사용 증가의 상관계수는 0.34였다.

## 추론 모델 사용량과 부서별 차이

우리는 ChatGPT Business와 Enterprise 사용자가 더 강력한 모델을 업무에 어떻게 쓰는지 조사했다. 여기서 프런티어 모델은 대형 추론 모델을 뜻한다. 2026년 4월 20일부터 11월 22일까지 활성 업무 사용자 한 명당 주간 프런티어 모델 요청은 3.5배로 늘었다. 같은 기간 전체 모델 요청은 1.4배로 늘었다. 전체 사용 증가보다 대형 추론 모델에 보내는 요청의 증가가 더 빨랐다.

사용 양상은 직무와 부서에 따라 달랐다. 엔지니어링과 IT처럼 기술 분야의 사용자는 행정이나 영업 분야보다 대형 추론 모델을 더 자주 썼다. 비교에는 산업이나 부서를 식별한 기업과 사용자 집단을 사용했다. 연구 부서 사용자의 프런티어 모델 메시지 비중은 평균 업무 사용자의 1.18배였다. 이 값은 전체 메시지 중 프런티어 모델에 보내는 비중을 평균과 비교한 수치다.

벤치마크 개선과 사용 변화도 함께 살폈다. 전문 업무 과제를 평가하는 GDPval을 부서별로 묶고 GPT-5.5에서 GPT-5.6으로의 성능 개선을 비교했다. 개선이 큰 부서일수록 프런티어 모델 요청 비중의 상대적 증가도 빠른 경향이 있었다. 조사한 19개 부서에서 두 증가율의 상관계수는 0.34였다. 벤치마크는 수요 예측에 도움이 될 수 있지만 사용을 좌우하는 모든 요인을 설명하지는 못한다. 실제 지식 노동은 GDPval의 완결된 과제보다 범위가 열려 있다.
