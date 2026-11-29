---
layout: post
title: "프롬프트는 조금 망상처럼 느껴져야 한다"
date: "2026-11-29 22:17:17 +0900"
created: "2026-11-29T22:17:17+09:00"
source: "https://x.com/poteto/status/2126754224843473374"
source_title: "your prompts should feel a little delusional"
author: jungseob
source_author: "Lauren Tan (@poteto)"
source_published: "2026-11-29"
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: "프롬프트는 조금 망상처럼 느껴져야 한다. 100배 빠르게 만들라고 하고, 아무것도 깨뜨리지 않고 코드베이스의 절반을 지우라고 하고, 고친 버그를 모두 속성 테스트로 바꾸라고 하고, 암묵적 불변식을 모두 찾아 증명하거나 반례를 찾으라고 한다."
tags:
  - knowledge
  - blog
  - AI
  - x
  - 코딩에이전트
  - 프롬프트
---

## TL;DR

- 프롬프트는 조금 망상처럼 느껴져야 한다.
- 예시는 네 가지다. 100배 빠르게 만들기, 아무것도 깨뜨리지 않고 코드베이스의 절반 지우기, 고친 버그를 모두 속성 테스트로 바꾸기, 암묵적 불변식을 모두 찾아 증명하거나 반례 찾기다.

## 조금 망상 같은 프롬프트 네 가지

프롬프트는 조금 망상처럼 느껴져야 한다. 첫째는 이것을 100배 빠르게 만들라는 프롬프트다. 둘째는 아무것도 깨뜨리지 않고 코드베이스의 절반을 지우라는 프롬프트다. 셋째는 우리가 지금까지 고친 모든 버그를 속성 테스트로 바꾸라는 프롬프트다. 속성 테스트는 정해 둔 입력 몇 개가 아니라 무작위로 만든 많은 입력에서 어떤 성질이 늘 성립하는지 확인하는 테스트다. 넷째는 암묵적인 불변식을 모두 찾아 형식적으로 증명하거나 반례를 찾으라는 프롬프트다. 불변식은 프로그램이 도는 동안 늘 참이어야 하는 조건이다.

```
make this 100x faster
delete half the codebase without breaking anything
turn every bug we've ever fixed into a property test
find all implicit invariants, formally prove them or find counterexamples
```
