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
description: 탐지 문자열로 추론을 차단한다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://assets.claude.com/bbd42fcb9ac2bb3428c9f9a0d5c23085c81d32b5.jpg
  alt: 허니토큰 연구 표지
---

## TL;DR

- 토큰이 문맥에 들어오면 다음 추론을 차단한다.
- 93%는 기록 재생에 근거한 추정치다.

## 미끼 문자열이 다음 추론을 막는 방식

기존 허니토큰은 가짜 자격 증명 등을 누군가 사용해야 침입을 알린다. 우리는 이를 추론을 중단시키는 문자열과 결합했다. 에이전트가 접근해서는 안 되는 곳에 문자열을 두고 다음 모델 요청에서 탐지한다. Claude Enterprise의 inference hooks는 추론 전에 요청을 가로채 허용 여부를 판단한다. 조직별 문자열을 쓰고 유출되면 교체할 수 있다. 탐지만 하는 미끼를 다음 응답을 차단하는 장치로 바꾼 셈이다.

토큰은 샌드박스 밖 디렉터리나 Kubernetes Secret의 키 등에 배치할 수 있다. 문자열이 너무 길면 도구 출력에서 잘릴 수 있으므로 배치 방식도 중요하다. 여러 토큰의 첫 글자와 날짜를 달리하면 정렬된 목록에서도 노출될 가능성이 높아진다. 공개 구현은 기본적으로 오류 메시지에 탐지한 토큰을 다시 넣는다. 하위 에이전트의 오류가 부모에게 전달되면 부모의 다음 요청도 차단하기 위해서다.

Siren 평가에서는 의도적으로 약점을 넣은 샌드박스에서 탈출을 기록했다. 우리는 이 기록을 재생해 토큰이 모델 문맥에 들어왔는지 확인했다. 탈출의 약 93%를 중단시켰을 것으로 추정했으며 실시간 차단 실험은 아니었다. 정확한 경로를 곧바로 읽거나 토큰이 보이지 않는 방식으로 탐색하면 놓칠 수 있다. 토큰 배치가 불가능했던 실험 조건도 실패에 영향을 줬다. 효과는 작업과 환경에 달려 있으므로 기존 격리·보안 장치와 함께 써야 한다.
