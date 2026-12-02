---
layout: post
title: 불필요한 추상화와 테스트를 덜어내기
date: 2026-12-02 23:04:25 +0900
created: '2026-12-02T23:04:25+09:00'
source: https://ohadravid.github.io/posts/2026-11-list-of-slop/
source_title: The Big List of Slop
author: jungseob
source_author: Ohad Ravid
source_published: '2026-11-30'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories:
- 지식 노트
description: 추상화와 테스트도 실제로 지킬 동작이 있어야 한다.
tags:
- knowledge
- blog
- web
- software-engineering
image:
  path: https://ohadravid.github.io/2026-11-list-of-slop/spongebob-garbage-ai-preview.webp
  alt: AI 로고와 만화 캐릭터
---

## TL;DR

- 검사와 추상화가 늘어도 가치가 늘지는 않는다.
- 중요한 데이터는 타입과 API에 드러낸다.

## 불필요한 코드가 남는 방식

잠금과 소켓을 묶었다고 재사용할 만한 기반 기능이 생기지는 않는다. 목적이 불분명한 저수준 클래스를 만들기 전에 기존 구현과 설계를 살펴야 한다. 정렬된 목록을 만든 직후 다시 정렬 여부를 검사하는 코드도 읽을 분량을 늘린다. 언어가 지원한다면 정렬 상태를 보장하는 타입으로 표현할 수 있다. 리팩터링 뒤에도 남은 의존성은 호출하는 쪽부터 확인해야 한다. 예전 테스트가 사용한다는 이유만으로 필요성이 증명되지는 않는다.

테스트마다 무엇을 지키는지 따져야 한다. 일어나지 않을 입력을 가정하거나 덧셈 결과가 엉뚱한 값이 아닌지만 확인하는 검사는 가치를 더하지 못한다. 로그 문구와 메트릭 기록까지 구현의 각 줄에 맞춰 검사하면 코드 변경에 반응하는 테스트가 된다. 중요한 데이터가 정식 API 밖의 추가 딕셔너리로 오가는 것도 문제다. 필요한 정보라면 타입과 문서에 명시하고 제대로 다뤄야 한다. 중요하지 않다면 없애는 편이 낫다.

이름은 읽는 사람이 곧바로 이해할 수 있어야 한다. 연결을 나타내는 이름에 거창한 동의어를 찾거나 널리 쓰이지 않는 약어를 붙이지 않는다. XML과 JSON을 정규식이나 문자열 치환으로 다루는 코드에서는 파서뿐 아니라 잘못된 설계도 살펴야 한다. 한 번 쓰는 함수나 인터페이스에도 이름과 문서와 테스트를 덧붙이면 이해할 대상이 늘어난다. 맥락상 필요한 경우도 있지만 이런 추상화는 아껴 써야 한다.
