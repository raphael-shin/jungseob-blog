---
layout: post
title: 작업의 제약으로 고르는 C·Rust·Go·Zig
date: 2026-12-10 23:01:31 +0900
created: '2026-12-10T23:01:31+09:00'
source: https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/
source_title: 'Zig, C, Rust and Go: Which One for Which Job'
author: jungseob
source_author: Mihalis Tsoukalos
source_published: '2026-12-05'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 입력의 신뢰도와 유지보수 기간이 언어 선택을 바꾼다.
tags:
- knowledge
- blog
- web
- software-engineering
---

## TL;DR

- 기존 코드와 대상 장비부터 확인한다. 메모리 오류가 위험하면 Rust를 고려한다.
- 장기 운영 서비스에는 Go, 메모리를 직접 관리할 도구에는 Zig를 쓴다.

## 기존 코드와 다루는 입력

기존 C 라이브러리에 함수 하나를 추가할 때는 C로 쓴다. 파일 하나 때문에 빌드에 언어와 컴파일러를 더할 이유가 적다. 제조사가 C 컴파일러만 제공하는 마이크로컨트롤러도 선택이 같다. 오랫동안 손대지 않을 프로그램이라면 언어 변화가 느린 C를 고려한다.

외부 사용자가 보낸 파일을 읽는 파서는 조건이 다르다. 해제한 메모리를 다시 참조하는 오류가 보안 문제로 이어질 수 있다. 안전한 Rust는 컴파일 단계에서 이런 참조를 막는다. 소유권 규칙을 맞추는 수고를 들일 만하다.

## 서비스의 운영과 도구의 수명

데이터베이스나 HTTP API에 연결하는 서비스에는 Go를 쓴다. 표준 라이브러리가 필요한 기능을 갖췄고 고루틴으로 동시 작업을 구성하기 쉽다. 여러 사람이 오래 유지할 서비스에는 Go의 호환성 약속도 도움이 된다. 하위 명령과 옵션이 많은 CLI에도 Go를 고른다.

작은 유닉스 도구에서 메모리 할당을 직접 정하거나 C 라이브러리를 붙일 때는 Zig를 쓴다. C 코드와 함께 빌드할 수 있어 기존 프로젝트에도 조금씩 도입할 수 있다. 신뢰하는 바이너리 데이터를 다룰 때도 Zig를 고른다. 아직 1.0 전이라 릴리스마다 내 코드 일부에 수정이 필요했다. 평소 도구와 서비스를 만들어 Go와 Zig를 자주 쓴다.
