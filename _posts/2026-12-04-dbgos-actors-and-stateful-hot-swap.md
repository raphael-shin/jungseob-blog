---
layout: post
title: DbgOS의 코드 교체
date: 2026-12-04 23:02:17 +0900
created: '2026-12-04T23:02:17+09:00'
source: https://www.timdbg.com/posts/dbgos-actor-model/
source_title: An OS with no threads - The Actor Model
author: jungseob
source_author: Tim Misiak
source_published: '2026-12-03'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 핸들러 완료가 교체 경계다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://www.timdbg.com/dbgos-preswap.png
  alt: DbgOS
---

## TL;DR

- 핸들러가 끝난 경계에서 모듈을 교체한다.
- CPU 작업 분할과 상태 이관은 여전히 필요하다.

## 메시지 처리 사이에서 코드를 교체하기

나는 Rust로 만드는 DbgOS에서 모든 기능을 액터로 구성했다. 각 액터는 상태를 따로 갖고 메시지로 소통한다. 모듈에는 액터와 자료형을 설명하는 메타데이터가 들어간다. 로더는 쓰기 가능한 세그먼트를 금지하고 커널과 SDK는 블로킹 함수를 제공하지 않는다. 한 액터는 한 번에 메시지 하나만 처리한다. 핸들러가 제한 시간을 넘기면 커널이 그 인스턴스를 종료한다.

핸들러는 중간에 멈춰 두지 않고 끝까지 실행한다. 인터럽트도 보통 중단했던 코드로 돌아오며 다른 액터로 전환하지 않는다. unsafe Rust를 쓰지 않는 조건에서 액터들이 같은 쓰기 가능 메모리를 동시에 다루지 못한다. 모듈용 잠금 기능도 없다. 쉬는 액터는 보존할 스택이나 레지스터 문맥이 필요하지 않다. 대신 압축 해제처럼 CPU를 오래 쓰는 작업은 상태를 저장하고 양보할 수 있도록 직접 나눠야 한다.

내가 이 구조를 택한 핵심 이유는 상태를 잃지 않는 코드 교체다. 교체할 모듈의 액터가 새 메시지를 처리하지 못하게 한 뒤 실행 중인 핸들러가 끝나기를 기다린다. 그러면 해당 상태가 고정되어 자료형 메타데이터로 새 구조에 이관할 수 있다. 필드 추가·삭제·이름 변경에는 표기가 필요하며 직접 이관 코드를 써야 할 때도 있다. UI나 드라이버를 재시작 없이 교체할 수 있지만 모든 운영체제에서 스레드를 없애자는 뜻은 아니다.
