---
layout: post
title: PostgreSQL 운영 빌드에서 잠금 호출 추적하기
date: "2026-12-13 23:05:30 +0900"
created: "2026-12-13T23:05:30+09:00"
source: https://jnidzwetzki.github.io/2026/12/12/tracing-postgresql-production-builds-ebpf-dwarf.html
source_title: Tracing PostgreSQL Production Builds with eBPF and DWARF
author: jungseob
source_author: Jan Nidzwetzki
source_published: '2026-12-12'
type: blog-knowledge-note
published: true
render_with_liquid: false
categories: [지식 노트]
description: PostgreSQL이 잠금을 부여하는 코드를 인라인하면 함수 이름으로 설치한 추적 지점이 일부 호출을 놓친다.
tags:
  - knowledge
  - blog
  - postgresql
  - software-engineering
image:
  path: https://jnidzwetzki.github.io/assets/img/ebpf-dwarf/header_thumbnail.png
  alt: PostgreSQL 잠금 추적 글의 표지
---

## TL;DR

- Debian의 PostgreSQL 17에서 함수 이름으로 잠금을 추적하면 호출 지점 7곳 중 2곳만 잡힌다.
- DWARF 디버그 정보로 각 복사본의 주소와 인자 위치를 찾으면 운영 빌드에서도 잠금 이벤트를 기록할 수 있다.

## 함수 하나에 추적 지점을 달았을 때

잠금 부여를 기록하려면 코드 주소에 유프로브를 단다. 그 명령을 실행하면 커널의 eBPF 코드가 이벤트를 수집한다. 이름으로 추적할 때는 도구가 함수 심볼에서 주소를 찾는다. Debian 패키지에서 잠금 부여 함수 `GrantLock`을 추적해 보았다.

PostgreSQL 17.12 소스에는 `GrantLock`을 호출하는 곳이 7곳 있다. 패키지의 기계어에는 함수의 시작 주소로 가는 호출이 2곳만 남았다. 컴파일러가 나머지 5곳에 함수 본문을 직접 펼쳐 넣었다. 이 복사본에는 별도 심볼이 없다. 잠금은 여전히 부여되지만 기존 추적 지점을 지나지 않아 이벤트가 빠진다.

## 복사본마다 주소와 인자 위치 찾기

배포 패키지와 짝이 맞는 DWARF 디버그 정보에는 복사본의 시작 주소와 인자가 놓인 위치가 있다. `pg-lock-tracer`는 각 주소에 추적 지점을 달고 복사본마다 잠금 모드를 읽는 방법을 정한다. 한 복사본에서는 레지스터에서 읽는다. 고정된 잠금 모드로 컴파일한 복사본에서는 디버그 정보의 상숫값을 가져온다. 어느 복사본이 실행돼도 같은 종류의 잠금 부여 이벤트를 남긴다.

이 방식은 `pg-lock-tracer`에서 운영 빌드를 실험적으로 지원한다. 서버를 디버그용으로 다시 빌드할 필요는 없다. 다만 주소를 공유하도록 합쳐진 두 함수는 추적 지점에서 구별할 수 없다. 호출 스택까지 기록하려면 프레임 포인터가 필요하다.
