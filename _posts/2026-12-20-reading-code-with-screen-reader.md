---
layout: post
title: 스크린 리더로 코드를 읽을 때 들여쓰기는 어떻게 들릴까
date: "2026-12-20 23:03:21 +0900"
created: "2026-12-20T23:03:21+09:00"
source: https://quin.fyi/posts/what-code-looks-like.html
source_title: "What code looks like when you're blind"
author: jungseob
source_author: quin.fyi
source_published: '2026-12-18'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: NVDA로 괄호를 듣고 음높이로 들여쓰기 깊이를 구별하는 한 개발자의 작업 방식.
tags: [knowledge, blog, web, software-engineering]
---

## TL;DR

- NVDA는 코드를 읽으면서 들여쓰기 깊이를 음높이로 알려 준다. 중첩 블록에 들어갔다 나오는 흐름을 귀로 따라갈 수 있다.
- 익숙한 구두점은 문맥으로 채운다. 기호 하나를 확인할 때는 커서를 글자 단위로 옮긴다.

## 들여쓰기가 깊어지면 음이 올라간다

Windows에서 NVDA가 코드를 읽을 때 모든 기호의 이름을 듣지는 않는다. `doc.get()`에 붙은 소괄호는 익숙한 호출이라 문맥으로 채울 수 있다. 입력한 문자가 정확히 무엇인지 확인하고 싶으면 커서를 한 글자씩 옮긴다. 코드 블록의 경계를 알 수 있도록 중괄호는 읽게 해 뒀다.

Rust 코드에서 반복문 안에 조건문을 넣고 그 안에서 값을 출력하는 예를 보자. 커서를 아래로 내리면 NVDA가 줄마다 코드를 읽는다. 같은 순간 들여쓰기 깊이에 맞는 음도 낸다. 가장 안쪽의 출력문에서 음이 가장 높다. 블록을 닫는 중괄호가 이어질 때는 앞서 올라간 음높이를 역순으로 듣는다.

## 머릿속에 그리는 코드와 파일을 찾는 법

머릿속에서 `array[i + 1]`을 떠올릴 때는 점자로 그린다. 대괄호는 통합 영어 점자의 형태다. 덧셈 기호와 숫자는 수학을 배울 때 익힌 Nemeth 점자 형태로 떠오른다. 여러 표기 체계가 섞여 있어도 기호를 하나씩 의식적으로 번역하지 않는다.

작업할 때는 ripgrep으로 함수 이름을 검색해 파일과 줄 번호를 찾고 편집기에서 해당 줄로 이동한다. 호출 위치를 찾을 때는 클래스 이름을 빼고 함수 이름만 검색한다. 중괄호를 읽도록 설정해도 수명 판단은 개발자의 몫이다. 이 글의 개발자도 블록이 끝나는 소리를 들었다. 그 경계에서 지역 객체의 수명이 끝난다는 점은 놓쳤다.
