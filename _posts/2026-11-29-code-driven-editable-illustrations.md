---
layout: post
title: 코드로 만든 그림은 다시 고칠 수 있다
date: 2026-11-29 23:01:09 +0900
created: '2026-11-29T23:01:09+09:00'
source: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
source_title: Code-driven AI illustrations are more useful than images from dedicated
  image models
author: jungseob
source_author: Simon Willison
source_published: '2026-11-28'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 코드로 만든 그림은 요소별 수정과 재사용이 가능하다.
tags:
- knowledge
- blog
- web
- AI
image:
  path: https://static.simonwillison.net/static/2026/kakapo-design-card.webp
  alt: 카카포 포스터
---

## TL;DR

- 코드로 만든 이미지는 요소별로 수정할 수 있다.
- 사실적인 사진에는 전용 이미지 모델의 쓰임이 남는다.

## 코드를 고쳐 그림을 바꾸기

나는 Gemini 4 Neon에 카카포 보호 SVG 포스터를 요청했다. SVG는 도형과 글자를 코드로 표현하는 이미지 형식이다. AI Studio에서는 SVG를 렌더링하지 않아 모델이 시각적 오류를 스스로 발견하기 어려웠다. 얼굴을 고치고 글자가 도형을 벗어난 부분을 이미지로 보여 주며 수정했다. 완성된 결과는 코드를 직접 고치거나 벡터 편집기에서 요소별로 바꿀 수 있다.

코딩 에이전트의 이미지 제작은 SVG에 한정되지 않는다. HTML과 CSS, Canvas나 Blender 스크립트도 사용할 수 있다. 코드를 다시 쓰면 만든 자산을 수정하고 재사용할 수 있다. 비트맵을 출력하는 이미지 모델도 편집 능력이 좋아졌지만 확대하면 이상한 세부가 드러날 수 있다. 글자 모양을 생성하므로 실제 글꼴 체계와 같은 일관성도 보장하지 않는다. 개별 요소나 레이어를 직접 조작하기 어렵다는 제약도 있다.

다만 Ideogram 4.0은 구조화된 JSON으로 경계 상자의 배치를 제어한다고 주장한다. 사진처럼 사실적인 이미지에는 전용 이미지 모델이 여전히 쓸모 있다. 내가 관심을 두는 설명 그림과 수정 가능한 포스터에는 코드 방식이 더 유망해 보인다. 나는 Anthropic에 전용 이미지 모델이 없다는 점을 제품의 약점으로 여겼다. 이제 텍스트 모델이 코드를 써서 시각 디자인을 처리하면서 그 판단이 달라졌다.
