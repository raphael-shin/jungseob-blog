---
layout: post
title: 로컬 코딩 모델을 쓸 때 드는 수정 비용
date: 2026-12-09 22:56:33 +0900
created: '2026-12-09T22:56:33+09:00'
source: https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/
source_title: Local LLM Development is here?
author: jungseob
source_author: Mikael
source_published: '2026-12-07'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 응답 속도가 비슷해도 수정이 늘면 작업 시간이 길어진다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://blog.klabbet.com/wp-content/uploads/2021/11/logo-grue.png?w=200
  alt: Klabbet 블로그 로고
---

## TL;DR

- 작업 한 건에서 로컬 Qwen은 수정 10회에 89분, GPT는 수정 4회에 58분이 들었다.
- 요구사항을 빠짐없이 담은 계획을 먼저 만들고 로컬 모델에 구현을 맡기는 방법을 생각해 볼 수 있다.

## 같은 요청에도 구현 시간이 달랐다

프런트엔드와 백엔드를 함께 고치는 업무에서 두 모델에 같은 계획 요청을 보냈다. 로컬 Qwen4 35B A3B는 4분 30초, Copilot이 고른 GPT Terra 6.1은 5분이 걸렸다. Qwen의 계획도 대체로 비슷했지만 일부 보안 검사가 빠졌다. 두 모델에 각각 세운 계획을 구현하게 하자 시간 차이가 커졌다.

응답을 생성하는 속도는 비슷했다. 그러나 결과를 검토하고 수정 요청을 다시 보내는 일이 Qwen에서는 10번, GPT에서는 4번 있었다. 구현에 든 시간은 각각 89분과 58분이었다. 내 요청에 명시하지 않은 요구사항을 GPT가 더 잘 보완한 것으로 보인다. Copilot Review는 Qwen에서 보안 문제 두 건을 찾았다. 리뷰 도구도 GPT를 쓰므로 비교에 편향이 있을 수 있다.

## 계획과 구현을 나눠 맡기기

한 기능에서 얻은 결과지만 내 작업 방식에는 대안이 있다. 요구사항을 더 상세히 적으면 로컬 모델에 구현을 맡길 여지가 생긴다. GPT로 계획을 만들고 Qwen으로 구현하는 조합을 제안한다. 이번 비교는 두 모델이 각자 만든 계획으로 구현했으므로 조합의 시간과 비용은 추정으로 남는다.
