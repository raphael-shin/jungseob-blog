---
layout: post
title: rqlite에서 노드마다 같은 난수를 만드는 법
date: "2026-12-14 22:58:50 +0900"
created: "2026-12-14T22:58:50+09:00"
source: https://philipotoole.com/loading-the-dice-in-sqlite/
source_title: Loading the dice in SQLite
author: jungseob
source_author: Philip O’Toole
source_published: '2026-12-10'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: rqlite는 쓰기 요청의 난수 시드를 SQL과 함께 Raft에 기록해 모든 노드가 같은 값을 생성하게 한다.
tags: [knowledge, blog, web, software-engineering]
image:
  path: https://philipotoole.com/wp-content/uploads/2026/12/rqlite-dice.png
  alt: rqlite 난수 생성 글의 주사위 이미지
---

## TL;DR

- rqlite는 쓰기 SQL과 난수 시드를 함께 Raft 로그에 기록한다. 노드는 실행과 재생에서 같은 난수열을 얻는다.
- 테이블 기본값까지 맞춘다. 읽기 요청과 확장 함수의 자체 난수는 제외된다.

## 세션 하나에 토큰이 여러 개 생기는 이유

rqlite의 각 노드는 Raft 로그에 적힌 SQL을 자기 SQLite에서 실행한다. 세션 토큰의 기본값은 `randomblob()`이다. 같은 삽입문을 실행해도 노드마다 다른 토큰을 저장할 수 있다. 예전에는 요청을 받은 노드가 SQL에 적힌 난수 호출을 실제 값으로 바꿨다. 삽입문에서 토큰 열을 생략하면 호출이 테이블 정의 안에만 있어 이 방법으로는 잡을 수 없었다.

SQLite의 난수 공급 함수를 바꿔도 요청별로 난수열을 맞출 수 없다. SQLite는 이 함수를 내부 생성기를 초기화할 때 사용한다. 생성기를 프로세스 안의 모든 연결이 공유하므로 지금 실행하는 쓰기만 지정해 같은 위치에서 시작하기 어렵다.

## SQL과 시드를 함께 복제한다

rqlite 10.10.0은 쓰기 연결의 `random()`과 `randomblob()`을 교체한다. 요청을 받은 노드는 시드를 만들고 SQL과 함께 Raft 로그에 넣는다. 각 노드는 이 시드로 난수열을 시작한 뒤 SQL을 실행한다. 호출 순서가 같으면 세션 토큰도 같다. 나중에 로그를 재생해도 같은 값이 나온다.

요청이 끝나면 시드를 해제한다. 읽기 요청에는 시드를 고정하지 않아 `SELECT random()`을 다시 실행하면 새 난수가 나온다. 자체 난수 생성기를 쓰는 확장 함수에도 시드가 전달되지 않는다. 확장이 만든 값은 쓰기 요청의 인자로 넘겨 복제할 수 있다.
