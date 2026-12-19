---
layout: post
title: LinkedIn이 DB 이전 중 결제 내역을 같은 곳에서 읽는 법
date: "2026-12-19 23:03:50 +0900"
created: "2026-12-19T23:03:50+09:00"
source: https://www.linkedin.com/blog/engineering/infrastructure/the-database-pin-zero-downtime-database-migrations-with-strong-read-after-write-consistency
source_title: "The Database Pin: Zero-Downtime Database Migrations with Strong Read-After-Write Consistency"
author: jungseob
source_author: Krithika Ramaswamy
source_published: '2026-11-26'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: LinkedIn은 결제 데이터를 Oracle에서 MySQL로 옮기는 동안 고객별 핀으로 읽기와 쓰기를 같은 DB에 보냈다.
tags: [knowledge, blog, web, software-engineering]
image:
  path: "https://media.licdn.com/dms/image/v2/D4D08AQH5A2MZKe7ghw/croft-frontend-shrinkToFit1920/B4DaIwGXjAGYAM-/0/1796103306193?e=2147483647&v=beta&t=c-Vlp_Q9YYDi60m_yp-Guk1U9oW5qXhZIDHQA_q4Dy8"
  alt: LinkedIn 데이터베이스 이전 글의 표지
---

## TL;DR

- 고객별 핀이 살아 있는 동안 읽기와 쓰기를 같은 DB에 보낸다. 쓰기가 들어올 때마다 복제 지연을 고려해 만료 시간을 갱신한다.
- 핀 없이 요청을 받으면 최근에 옮긴 고객의 오래된 데이터를 읽을 수 있다.

## 결제 직후 다른 DB를 읽으면

LinkedIn은 결제와 청구를 처리하면서 Oracle 데이터를 MySQL로 옮겼다. 두 DB는 변경 내용을 비동기로 복제했다. Oracle에 기록한 결제가 복제되기 전에 MySQL을 조회하면 예전 내역을 읽는다. 이전 비율 설정에는 고객별 복제 진행 상태가 없다.

Database Pin은 고객의 요청을 당분간 어느 DB로 보낼지 저장하는 기록이다. Oracle에 결제를 기록할 때 핀을 만들거나 갱신한다. MySQL로 넘길 대상이어도 핀이 살아 있으면 다음 조회를 Oracle로 보낸다. 추가 쓰기 없이 만료되면 이전 설정에 따라 MySQL로 보낼 수 있다.

## 핀을 쓰거나 읽을 수 없을 때

엄격 모드에서는 핀을 먼저 저장하고 결제를 기록한다. 핀 저장에 실패하면 쓰기를 거절한다. 완화 모드에서는 쓰기와 함께 또는 직후에 핀을 저장한다. 결제 처리의 가용성을 우선하는 만큼 그 사이 읽기를 같은 곳으로 보낼 보장은 약해진다.

LinkedIn은 핀 조회 자체에 실패하면 이전 설정으로 경로를 정한다. 요청을 계속 처리할 수 있지만 최근에 이전한 고객은 아직 복제가 덜 된 내역을 읽을 수 있다. 운영팀은 복제 지연과 읽기 불일치를 지켜보며 이전 비율을 높였다. Oracle을 가리키는 마지막 핀이 만료된 뒤 이전을 마쳤다.
