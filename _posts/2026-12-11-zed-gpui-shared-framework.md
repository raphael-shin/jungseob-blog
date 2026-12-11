---
layout: post
title: Zed에서 분리된 UI 프레임워크 GPUI
date: 2026-12-11 22:59:55 +0900
created: '2026-12-11T22:59:55+09:00'
source: https://zed.dev/blog/gpui-own-repository
source_title: GPUI Has Its Own Repository
author: jungseob
source_author: Nathan Sobo
source_published: '2026-12-09'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: GPUI를 독립 저장소로 옮겨 여러 앱에서 함께 쓴다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://images.zed.dev/blog/gpui-repo/thumbnail-check.webp
  alt: GPUI 독립 저장소 발표 이미지
---

## TL;DR

- Zed를 그리던 Rust UI 프레임워크 GPUI를 독립 저장소로 옮겼다.
- Delta는 같은 Rust 렌더링 코드를 데스크톱에서 쓰고 브라우저용 WebAssembly로도 컴파일한다.

## 편집기에서 두 번째 앱으로

Zed를 만들 때 키 입력에 한 프레임 안에 반응하는 편집기를 목표로 삼았다. 안토니오와 만든 GPUI는 게임 엔진처럼 화면을 그릴 데이터를 GPU의 셰이더에 넘긴다. 처음부터 Zed의 화면은 이 프레임워크가 그렸다. 개발과 릴리스도 Zed 저장소와 일정에 맞춰 진행했다.

두 번째 앱 Delta에는 링크를 열면 설치 없이 대화 스레드를 볼 수 있는 웹 화면이 필요했다. 그래서 GPUI를 웹으로 이식했다. Delta의 데스크톱 화면을 그리는 Rust 코드를 WebAssembly로 컴파일하면 브라우저 탭에서도 화면을 그릴 수 있다.

## 배포와 운영을 분리하다

외부 팀이 GPUI로 앱을 내놓기 시작하면서 독립 저장소를 요청했다. 이제 Zed와 Delta도 다른 앱처럼 같은 저장소의 GPUI를 가져다 쓴다. Apache 2.0 라이선스로 공개하고 새 저장소에서 빌드한 버전을 crates.io에 배포했다.

Zed 팀은 두 앱에서 회귀 문제를 가장 먼저 겪으므로 코어를 관리하고 병합 권한을 유지한다. 버그 수정과 문서 기여는 언제든 받는다. 큰 기능은 작업에 들어가기 전에 코어에 들어갈지 논의한다. 차트나 컴포넌트 같은 라이브러리는 별도 저장소에서 배포할 수 있다. GPUI에 의존하는 다른 회사들과 운영 책임을 나누는 방안도 논의하고 있다.
